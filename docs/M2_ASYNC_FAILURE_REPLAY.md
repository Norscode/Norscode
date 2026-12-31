# Async-feilbevis og avgrensa replay

`tools/nc_test.no` bevarer no eit fjerde resultatfelt også frå async-køyring. Det inneheld kvitelista rå status, exitkode, PID, tid og minnetopp når ABI-en leverer desse. Ved timeout blir resultat etter venting og close lagra separat, slik at den opphavlege timeouten ikkje blir overskriven av oppryddingsstatus. Miljø, request og handle blir filtrerte bort.

Etter spawn blir innsamling gjort i éin funksjon. Eit kasta unntak under wait/read fører til eit close-forsøk og feilresultat, aldri ny synkron køyring. Close i den native ABI-en drep og reapar eit barn som framleis køyrer. Ein feil også i close blir uttrykkeleg registrert; verktøyet garanterer ikkje opprydding når sjølve backend-operasjonen feilar. Fallback til sync finst framleis når async-spawn ikkje gir eit starta barn.

`tools/m2_pure_failure_replay.no` krev absolutte `NC_PURE_FAILURE_MANIFEST` og `NC_CLI_CANDIDATE`. Det godtek berre bevarte run-inputar med korrekt SHA-256, kopierer input til ei ny eksklusiv mappe og køyrer eksplisitt kandidat med `run-ncb-pure`. Kvar køyring har fast grense 30 sekund, 8 GiB og 128 filhandtak; ingen retry eller automatisk grenseauke. Resultatet inneheld stdout/stderr, prosessmetadata, input-/kandidathash og før/etter-kontroll av desse to filene. Stderr, ikkje-null exit eller hashdrift avviser løpet.

Begge forespurte VM-modusar blir undersøkte. Testar som krev VM-bokføring følgjer testløparen sin policy og bruker effektiv modus 0; begge verdiar står i resultatet. Dette er ein samanlikning med direkte embedded VM, ikkje ein replay av den nøsta source-lana. Verktøyet importerer ikkje heile det gamle miljøet eller policyen og er ikkje ein generell kvalifiseringsport for alle typer testar.

[Bevis og resultat](attestations/m2-async-failure-replay-2026-10-31/README.md).
