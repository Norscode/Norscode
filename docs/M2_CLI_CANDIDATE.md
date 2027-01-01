# M2 – fersk native CLI-kandidat

`tools/m2_cli_candidate.no` etablerer en ny kandidatmappe under `build/m2/` hver gang. Den bruker normal `./bin/nc compile selfhost/nc_main.no -o ...` med `NORSCODE_VM_HOSTED=0` og `NORSCODE_NCB_BINARY=0`. Dermed kommer input fra gjeldende kilder i NCB JSON; gamle L5-/fullhost-bundler og kandidatbinærer gjenbrukes ikke.

Før emitteren starter, kontrollerer orkestratoren tekstlig at forventet entry og fullhost-VM-/pool-discovery-symboler finnes. Dette er kun en forhåndssjekk; emitterens parser og plan skal validere den faktiske NCB-strukturen. Store NCB-objekter materialiseres ikke også i orkestratoren. Inputfingeravtrykket beregnes fra eksplisitte bytes.

Mach-O-emitteren kjøres fra `selfhost/native_execution/macho_arm64_codegen.no` med GC, `NC_BUILTIN_REPORT=1` og tom unntaksliste. Gammel prebuilt-codegen og dens avviste depshash omgås ikke ved å bruke binæren direkte: denne ruten kjører selve Norscode-kilden. Bootstrap-jobben har eksplisitt 12 GiB prosessgrense og 90 minutters frist. Grensene er ikke en måling av faktisk ressursbruk.

Orkestratoren skriver forberedelses-/emitterlogger, inputhash og stage-status. En eventuell binær er bare en bygd kandidat. Den skal fortsatt gjennom smoke-, run/compile/check-, pool- og øvrige seedporter før den kan godkjennes. Verktøyet promoterer aldri `dist/norscode_native`, `bin/nc` eller bootstrap-filer.

Under utviklingen ble hashing av den store NCB-en som tekst isolert som et stage-0-krasj (exit 139); filinnlesing og tekstkontroll passerte. Byte-hashing passerer og stemmer med separat SHA-256-kontroll. Dette forklarer kontrollfeilen i kandidatverktøyet; det er ikke bevis for at alle store JSON-/tekstoperasjoner i stage-0 er kvalifisert.

`tools/m2_cli_candidate_check.no` er en separat smoke-front for en eksplisitt kandidatsti. Den kontrollerer versjon, streng sjekk, kompilering, run-ncb-pure og aktiveringsprøven med lambda/closure/ingenting. Den krever exit 0 og tom stderr for hver kontroll og stopper ved første feil. Kildesjekk av denne fronten er ikke en bestått kjøring mot en kandidat. Poolbygg og øvrige seedporter må fortsatt kvalifiseres separat.

Kandidaten er nå bygd og kjørt: [attestasjonen 2026-10-30](attestations/m2-cli-candidate-2026-10-30/README.md) viser 5/5 smoker og bestått ordinært poolbygg/kjøring gjennom selve kandidatbinæren. Rapporten har 0 uløste kall, men fire stubber. `native_report_gate.inspect` krever nøyaktig én ren ARM64-rapport med både uløyste=0 og stubba=0; manglende, doble og motstridende rapporter avvises. Kandidatbyggeren bruker nå denne porten etter emisjon og returnerer exit 3 ved avvisning. Den faktiske kandidatrapporten er kontrollert separat og avvist. Ingen promotering er utført.

En [senere kandidat med kompilator-/Argon2id-rutene](M2_CLI_BUILTIN_ROUTES.md) har to gjenværende stubber og består seks native CLI-kontroller. Smoke-fronten inkluderer nå også builtin-ruteprøven. Kandidatporten er fortsatt rød; de historiske fire-stubb-resultatene over gjelder den første kandidaten.
