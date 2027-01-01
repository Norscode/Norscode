# M2 – levende Norscode-driver for OS-arbeidere

Oppfølging 2026-10-30: [full kø ved worker-shutdown](M2_WORKER_SHUTDOWN.md) har et eget ferskt bevis for 24 plasser, drenering før venting og cancel-pending. Historiske tall nedenfor gjelder tidligere kildeversjoner.

Dato: 2026-10-29. Lokal macOS ARM64-kvalifisering. Dette kobler Norscode-koordinatoren til ekte pthread-arbeidere gjennom en eksplisitt AOT-binding. `builtin.thread_pool` og den generelle `std.tråd`-backenden er fortsatt uendret; M2 er åpen.

## Den levende kjeden

`std/runtime/worker_pool_driver.no` kjører som kompilert Norscode på eiertråden og bruker `worker_pool_state.no` til submit, claim, cancel, wait, release og shutdown. `worker_pool_os.no` har tolv lukkede funksjoner som kaster «transport not bound» uten eksplisitt binding. Ingen VM-green eller gammel seed-builtin brukes som fallback.

`arm64_pool_transport.no` erstatter bare de tolv navngitte transportfragmentene etter kontroll av aritet og fullstendig binding. Funksjonene kaller OS-grensen `pthread_create`, `pthread_self`, `pthread_join` og `clock_gettime_nsec_np`, reserverer transporten, leser det bundne callback-registeret eller flytter bytes/status mellom meldingsområder. Deres NcVal-argumenter og returverdier hører til koordinatorens heap. Hele 64-bit-verdien bevares også for worker-ID-er, klokkeverdier og den interne transportadressen.

`arm64_worker_mailbox.no` beholder samme OS-tråd mellom oppgaver. Hver arbeider venter på sin neste 64-bit-generasjon med acquire. Oppgaven bruker den eksisterende kompilerte catch-grensen, sin egen allocator/GC, cache, globals og unwind/cleanup-stakk. Resultatet kopieres, heapen tømmes og unmap-es, og først etter retur publiseres generasjonen som ferdig med release. Koordinatoren kontrollerer denne kvitteringen før den leser eller overskriver meldingen.

To arbeiderheaper og en egen koordinatorheap har forskjellige baser. Bare NCWV v2-bytes, heltallsstatus og OS-ID-er deles. Ingen NcVal-peker sendes mellom heapene. Driveren beholder task-handle, worker og lease, og lar koordinatoren validere svarpakken før task-slot eller arbeider kan gjenbrukes.

## Livssyklus under test

Den positive kandidaten kjører tre pool-livssykluser i samme prosess. To første livssykluser kontrollerer callback-registeret, ulike OS-ID-er, binære/int64-argumenter, normale svar, liste-/strengunntak, kølagt cancel, cancel før validert fullføring, ventetimeout, gamle task-handles, release og drenerende shutdown. Den tredje kontrollerer deadline før validert fullføring og shutdown med seks ventende oppgaver. Totalt blir 27 oppgaver tatt imot: 19 kjøres av OS-arbeiderne og åtte kanselleres i kø. Alle seks opprettede pthreads må joines, og transportens startflagg skal være null ved slutt.

En egen kandidat injiserer feil før oppretting av andre arbeider. Første arbeider skal stoppes og faktisk joines før konstruktørfeilen returneres. Join-telleren skal være én og begge startflagg null. Dette kvalifiserer én konkret oppstartsfeil, ikke alle OS-feilkoder eller join-feil.

Den levende kandidaten avviser nå også overlappende pool-oppretting, release mens arbeidere lever, og en gammel lease etter at neste pool har overtatt området. Gjentatt shutdown/pump på den gamle lukkede driveren skal ikke påvirke den nye. Oppstartsfeilkandidaten kontrollerer at reservasjonen er ledig etter opprydding. En separat `owner-retirement`-kandidat begynner ved nest siste transportgenerasjon, prøver gyldig/ugyldig/dobbel release og krever at videre acquire avvises etter siste generasjon. Den oppretter ingen OS-tråder; maksimalgrensen injiseres bare i denne lukkede testkandidaten.

Begge kandidater må gi exit 42, nøyaktig forventet stdout og tom stderr. En test av ubundet VM-driver avviser oppstart; ingen pool kan tilsynelatende bli klar uten OS-binding.

## Begrensninger

Driveren har to arbeidere, inntil 24 beholdte oppgaver, 1–7 int64-argumenter pluss selector og inntil åtte int64-resultater. Den er pump-drevet: submit kølegger; pump, wait og shutdown driver dispatch/fullføring. Venting bruker aktiv polling. Ingen autonom bakgrunnskoordinator eller parkering/vekking er implementert.

Fullføring lineariseres når koordinatoren validerer en publisert svarpakke. Deadline gjelder denne kvitteringen, ikke arbeidernes fysiske CPU-sluttid. `driver.now` bruker nå OS-bindingens `monotonic_ms`: Darwin `clock_gettime_nsec_np(CLOCK_MONOTONIC_RAW=4)` delt med 1 000 000 med usignert 64-bit-divisjon. Klokken har en vilkårlig epoke, inkluderer systemdvale og er uavhengig av justert Unix-/veggklokke. Absolutte oppgavefrister må derfor beregnes som `driver.now(d)+intervall`, aldri fra `builtin.tid_ms()`. Apple beskriver klokken i [tids-API-dokumentasjonen](https://developer.apple.com/documentation/kernel/1646199-mach_continuous_time); konstanten og signaturen er også kontrollert i det lokale macOS SDK-et. Native testen måler faktisk framgang og sammenligner driverens prøve med OS-prøver på hver side. En separat kandidat erstatter bare klokkeimporten med fem kjente nanosekundverdier og kontrollerer avrunding, verdier over 32 bit og hele uint64-området; den starter ingen arbeidere. Reelle systemklokkehopp og systemdvale er ikke injisert under testen.

Cancel er en koordinatorbeslutning: en kjørende callback får fullføre fysisk før ressursene frigjøres. Shutdown kan derfor vente på en callback som ikke returnerer; det finnes ingen sikker tvangsavbrytelse her.

Callback-listen ved konstruksjon må ha samme navn og rekkefølge som det bundne AOT-registeret. `worker_pool_registry.no` koder versjon, antall, navnelengder og tegnkoder uten hashing. Dispatch-binderen lager registeret fra den samme listen som brukes til å binde callback-kallene; byggeren legger ordene i privat DATA. Driveren sammenligner hvert ord gjennom `registry_word` før tilstandsoppretting eller OS-start. Feil antall, rekkefølge eller navn avvises med `callback registry mismatch`. Registeret er avgrenset til åtte unike navn med høyst 128 tegn og 1034 ord totalt. Native kandidatene prøver alle tre avvik før gyldig oppstart; sluttkontrollen krever fortsatt nøyaktig seks eller én faktiske joins og ingen aktive startflagg. Dette beskytter mot feil kobling i den lukkede byggeren, og attesterer ikke manipulerte programbilder. Samme transportområde kan bare eies av én pool om gangen og gjenbrukes etter fullført join.

Transportkonfigurasjonen er en privat adresse til det genererte programmets OS-/meldingsområde. Bindingen kontrollerer typer, grenser, magic, generasjoner og ledig eierskap, men er ikke et API for ubetrodd kode. En generell builtin-adapter må skjule denne adressen, håndheve scopes/capabilities og binde riktig callback-register. Bredere verdier, closures, delte atomiske brukerressurser, plattformmatrise og resten av M2 gjenstår.

Transporten reserveres nå med `acquire` etter validert register og pool-konfigurasjon, før første OS-start. Den returnerer en positiv generasjonsbundet lease; opptatt eller pensjonert transport returnerer null og konstruktøren kaster en vanlig feil. `release` krever nøyaktig aktiv lease og at begge startflagg er null etter faktisk join. Gamle, null- og allerede frigitte leases avvises. Oppstartsopprydding og normal shutdown frigir reservasjonen etter join. Generasjoner øker til 2147483647 og gjenbrukes aldri; deretter er transporten pensjonert. Lukket drivers gjentatte shutdown/pump rører ikke reservasjonen til en nyere driver. Dette håndhever livssyklusen innen den eksisterende kontrakten med én koordinator-eier; reservasjonen er ikke en atomisk lås mellom flere koordinatortråder eller en sikkerhetsgrense mot rå OS-hook-kall.

## Bygg og verifisering

Det samlede bildet er over 1 MiB. Probe-emitteren bruker nå ADRP for sidejustert DATA utenfor ADR-rekkevidden. Mindre kandidater beholder sin tidligere kodesti; den opprinnelige pthread-proben skal fortsatt ha samme binærhash. Koordinatoren, callbackene, Mach-O-header, dyld-importer og signatur bygges i Norscode uten C, Python, assembler eller ekstern linker. libSystem pthread er en eksplisitt OS-grense.

```text
NORSCODE_GC_ALLOC=1 NORSCODE_VM_FAST=1 ./bin/nc run tools/m2_pool_live_probe.no
NC_TEST_ALL=1 NC_TEST_QUALIFY=1 NC_SLOW_TESTS=1 SLOW_TEST_TIMEOUT=1200 ./bin/nc test tests/test_worker_pool_driver.no
```

VM-fast gjelder emitterverktøyet; den levende koordinatoren og arbeiderne kjører native med GC aktiv. Se [attestasjonen](attestations/m2-pool-live-2026-10-29/README.md). Ingen seed er promotert.
