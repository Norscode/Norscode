# M2 – pool-koordinator i Norscode

Dato: 2026-10-29. `std/runtime/worker_pool_state.no` er en intern koordinator med én eier. Den håndterer oppgaver og transportkvitteringer; den oppretter ikke OS-tråder, evaluerer ikke callbacks og er ennå ikke koblet til `builtin.thread_pool`. M2 er fortsatt åpen.

## Livssyklus og eierskap

- `create` reserverer en pool i `starting`. Bare ulike, positive arbeider-ID-er kan registreres, og submit åpnes først når alle arbeidere er registrert.
- `submit` kopierer 1–7 int64-argumenter og binder et eksplisitt registrert navn til selector 1–8. `claim` leverer en egen argumentkopi, task-handle, worker-slot og monoton lease. Én arbeider kan bare eie én oppgave om gangen. Køen er FIFO også etter frigjøring og gjenbruk av lavere slots.
- Pool- og task-handles er bundet til runtime-scope og generasjoner. Duplikat/foreldet fullføring, feil pool, feil arbeider og feil lease avvises. Generasjoner går ikke rundt; uttømte slots pensjoneres.
- Ferdige oppgaver opptar kapasitet til `release`. En release av en kjørende oppgave avvises også når den er kansellert eller tidsfristen er passert. Arbeideren må først returnere en gyldig kvittering. Resultatvektorer kopieres både ved innlevering og uthenting.
- Kansellering av kølagt arbeid er terminal uten callback. Ved kjørende arbeid registreres stoppgrunn, mens eierskapet beholdes. Første observerte stoppgrunn vinner; fristutløp overskrives ikke av senere cancel. Ingen OS-tråd avbrytes av modellen.
- `shutdown(false)` avviser submit og lar eksisterende kø dreneres. `shutdown(true)` kansellerer bare kølagt arbeid. Poolen kan ikke destrueres før alle registrerte arbeidere er kvittert stoppet og alle task-handles er frigitt. Delvis oppstart kan ryddes uten kvittering fra arbeidere som aldri ble registrert.

Koordinatoren tar eksplisitt monoton tid. Den gjør ikke skjulte klokke- eller OS-kall. Ugyldig tid og tilbakespoling avvises. Deadlines og ventefrister er forskjellige: `begin_wait`/`poll_wait` er en ikke-blokkerende ventekontrakt, ikke parkering av tråden. En ventetimeout kansellerer eller frigjør ikke oppgaven. Fullføringstid avgjør om en oppgave ble ferdig innen ventefristen, også når polling skjer senere. Første ferdige venteutfall bevares, og resultatkopien kan ikke endre en senere uthenting.

## Transportgrense

Dette er ikke en sikkerhetsgrense mot kode som har direkte tilgang til den interne runtime-ordboken. Runtime-eieren må velge et unikt scope for hver inkarnasjon, holde koordinatoren privat, verifisere at registrerte callbacks finnes i AOT-registeret og sørge for at meldinger/handles går gjennom riktig scope-policy.

Transporten må registrere arbeidere som faktisk er opprettet, kjøre callbacks i private heaper, levere korrekt task/worker/lease, parkere/vekke arbeidere og først kalle `worker_stopped` etter faktisk OS-join. Ressurser opprettet før registrering er fortsatt transportens ansvar. De nåværende testene bruker syntetiske OS-ID-er for tilstandsmodellen. De utgir seg ikke for å bevise levende pthread-cancellation eller OS-join.

Datakontrakten matcher den eksisterende int64-meldingskandidaten: 1–7 argumenter pluss en selector i innmeldingen; 1–8 resultatverdier. Bredere verdier og closures gjenstår. `error` er begrenset til 4096 tegn. Maksgrenser er åtte pooler, åtte arbeidere og 24 beholdte oppgaver per pool.

## Kobling til NCWV v2

`request_packet` lager en ny 128-byte innmelding fra koordinatorens private argumentkopi og selector. Driveren må beholde task-handle, worker og lease separat. En endret claim-ordbok kan dermed ikke endre koordinatorens senere pakke. Kansellert arbeid kan ikke pakkes på nytt.

`complete_packet` leser det eksisterende little-endian NCWV v2-formatet etter at transporten har observert release-publisering med acquire eller faktisk join. Magic, versjon, ferdigstatus, antall, feilkode og hver byte valideres før fullføring. Suksess krever 1–8 int64-resultater; callback-unntak kan ha 0–8 detaljer. Serialiserings-/requestfeil skal ikke ha detaljpayload, og delvis payload i et tomt feilsvar avvises. Ubrukte/reserverte felt er ikke klientresultat. Ugyldige pakker og gamle leases frigjør ikke eierskap. Callback-feilkode og detaljvektor bevares som kopier; sene resultater etter stoppgrunn eksponeres ikke som suksess.

Dette er en kildeimplementert meldingskobling, ikke OS-driveren. Testene bruker gullbytes for signerte 64-bit-verdier og kontrollerer samme wire-versjon som native arbeiderkandidaten. De hevder ikke at denne koordinatoren allerede driver levende pthreads.

En separat [levende driver](M2_POOL_LIVE.md) bruker nå disse pakkene og denne koordinatoren sammen med ekte OS-arbeidere. Tilstandsmodellens enhetstester beholder syntetiske ID-er; den levende driveren har sin egen attestasjon og endrer ikke den generelle builtin-backenden.

## Verifisering

`test_worker_pool_state.no`, `test_worker_pool_state_limits.no` og `test_worker_pool_wire.no` dekker eierskap, kopier, FIFO, generasjoner, kapasitet, deadline/cancel, timeout med sen polling, feil/duplikatkvitteringer, delvis oppstart og shutdown/release. `tools/fixtures/m2_pool_state.no` kjører de samme testene som ordinær nybygd native Norscode med GC aktiv.

Kildeportens scheduler-utvalg er utvidet til sju tester; det samlede kildeutvalget omfatter nå 38 filer. Native-porten har en separat `pool-state`-kontrakt og omfatter nå sju kontrakter. Den opprinnelige `native-pool`-kontrakten beholdes og skal fortsatt feile til den generelle OS-backenden er implementert. `pool-state` krever både exit 0, nøyaktig fire suksesslinjer og tom stderr.

```text
./bin/nc test tests/test_worker_pool_state.no tests/test_worker_pool_state_limits.no tests/test_worker_pool_wire.no
NORSCODE_M2_AREA=scheduler ./bin/nc run tools/m2_runtime_gate.no
NORSCODE_M2_NATIVE_AREA=pool-state ./bin/nc run tools/m2_native_gate.no
```

Se [attestasjonen](attestations/m2-pool-state-2026-10-29/README.md). Ingen C/Python, ny seed eller ekstern runtime er lagt til.
