# M1 – korrekthet og pålitelige porter

Dato: 2026-10-28. Kildeendringene i M1 er gjennomført. M2–M6 og full plattformkvalifisering gjenstår; dette er ikke en godkjenning av prosjektet som 100 % Norscode.

JSON har én streng kildeparser i `selfhost/json.no`. Den krever full konsumering, korrekt tallgrammatikk, skilletegn og avslutninger, validerer UTF-8 og Unicode-surrogater, og bevarer kontrolltegn ved skriving. Nesting over 256 avvises. Native-gap og kilde-VM bruker denne parseren uten tolerant fallback ved rå JSON-parsing. ARM64- og x86-kodegeneratorene ruter rå JSON-kall til kildeparseren når den inngår i programmet. Det eksisterende kompatibilitetsgrensesnittet `std.json` er bevart.

Interne feil i streng typesjekker gir diagnostikk og stopper kontrollen. En atferdstest injiserer en feil i den faktiske typesjekkerfunksjonens NCB og kontrollerer at den ikke svelges. `feature-check` krever nå `check --strict` for oppgitte filer. Uriktige teksttyper i VM-ens heterogene verdier er korrigert slik at streng kontroll av hele VM-en består.

Tidsavbrudd gir feil i testløperen. Kvalifisering og CI setter `NC_TEST_QUALIFY=1`; uventede hopp avvises. Tillatte unntak må navngi både fil og grunn. Lane-filter rapporteres som delutvalg med grunntall. Miljøinnstillingene videresendes gjennom parallelløper og CI-adapter. Seed-portens `continue-on-error` er fjernet.

Differensialkontrollen er blokkerende som standard og sammenligner prosessstatus, exitkode, stdout, stderr og stier/innholdshasher for vanlige filer under separate arbeidsmapper. Bare CLI-ens kjente avsluttende VM-markør fjernes fra referansens stdout. Absolutte filstier utenfor arbeidsmappen og andre globale OS-effekter er ikke dekket. Diagnostisk `NORSCODE_DIFF_STRICT=0` er ikke kvalifisering.

## Verifikasjon

- Åtte målrettede testfiler: JSON-kontrakt, injisert typesjekkerfeil, kvalifiseringsporter og fem eksisterende regresjonstester. Null tillatte hopp.
- Felles corpus med 37 ugyldige JSON-inputs brukes gjennom kildeparser, native-gap, kilde-VM og VM-ens builtin-ruting. Positive Unicode- og typekontroller hindrer at manglende funksjoner gir falsk godkjenning.
- Separat macOS ARM64-kandidat bygges fra aktuell kodegeneratorkilde og kjører samme negative corpus gjennom native `builtin.json_parse_raw`, med positive Unicode-kontroller.
- VM/AOT-differensial for smoke og observerbar JSON/Unicode-utskrift med faktisk filskriving: lik exitkode 42, stdout, stderr og filhash.
- `feature-check` for endrede kildefiler, `active-surface` og `phase0-verify` består.
- `test_vm_network_scope` består utenfor agentens sandkasse. Sandkassen nekter lokal bind og rapporterer `bind failed`; wildcard-policy og loopback kontrolleres hver for seg. Testen hopper ikke over loopback-feil.

Rålogger og filbevis ligger i [attestations/m1-2026-10-28/](attestations/m1-2026-10-28/README.md). Dette er et målrettet regresjonsbevis, ikke en fullsuite-kjøring. Linux- og Windows-kandidater er ikke kjørt i denne lokale macOS-kvalifiseringen.

## Arkivering og generasjonsgrense

Usporede historiske mapper `arkiv/` og `Claude outputs/` er flyttet til `archive/local-history-2026-10-28/`. To ubrukte C-fixtures er flyttet fra testflaten til `archive/legacy_test_fixtures/windows/`. Innholdet er bevart; flyttemanifest og fixturehashar følger bevisene. Eierskapskontrollen har ikke fått en bredere unntaksliste.

Lokal `dist/norscode_native` er uendret, SHA-256 `21f16a2d679552d610aa3179b92e67bbae5c15886a26feec11279640117930db`. Ingen seed er promotert eller publisert. Den eksisterende innebygde VM-en og native parseren i gamle binærer er derfor ikke omskrevet av kildeendringene. JSON-testen tvinger `NORSCODE_VM_HOSTED=0` og cache-identiteten inkluderer denne innstillingen. Ny native kandidat er separat testet. M3 skal bygge og attestere neste seedgenerasjon; alle mål må kvalifiseres der før kildefiksene kan regnes som levert i deres binærer.
