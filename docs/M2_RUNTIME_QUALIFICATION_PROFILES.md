# M2 – eksplisitte profiler og skilte VM-kjøreveier

`tools/m2_runtime_gate.no` bruker no førehandsvalde grenser som samsvarer med tidlegare godkjende M2-kjøringar:

| Forespurt profil | Per test | Per område |
| --- | --- | --- |
| `NC_TEST_VM_FAST=1` | 300 s | 900000 ms |
| `NC_TEST_VM_FAST=0` | 900 s | 1800000 ms |

`NORSCODE_M2_TEST_TIMEOUT_SECONDS` og `NORSCODE_M2_TIMEOUT_MS` overstyrer grensene eksplisitt. Gyldige verdiar er kanoniske positive heiltal, høvesvis 1–3600 og 1–7200000. Feilformat blir avvist før kjøring. Porten aukar ikkje grenser automatisk etter feil og godtek ikkje retries som grønt sluttbevis.

Dei gamle standardane 120 s per test / 300000 ms per område var lågare enn kjende, godkjende kjøretider. Ny TLS-kjøring brukte 334597 ms raskt og 626464 ms grundig, med 50/50 bestått i begge. Rask stakkport brukte 161067 ms og bestod 7/7. Dette avklarer dei tidlegare tidsgrensene, men ikkje det separate SIGBUS-avviket under grundig source-stakk-kjøring.

## Områdeval og resultatkrav

`NORSCODE_M2_AREA` er hovudvalet. `NORSCODE_M2_RUNTIME_AREA` er no eit eksplisitt alias, slik at det tidlegare brukte namnet ikkje stille startar heile matrisen. Ukjende eller motstridande områdeval gir exit 2 før teststart. Opphav til områdeval og grenser blir registrert i v2-manifestet.

Grøn oppsummering med uventet stderr blir no avvist. Før/etter-hashar blir tekne av erklærte testfiler, område-eigarar, gate/testløpar/prosesshjelpar, sentrale VM-/JSON-/CLI-kilder og installert seed. Manglande eller endra filer ved endesjekken gjer området raudt. Dette er før/etter-kontroll av den erklærte lista, ikkje kontinuerleg overvaking eller ein påstand om alle transitive importfiler. Midlertidige endringar som blir reverserte mellom målepunkta kan ikkje utleiast frå desse hashane.

Kvar områdekjøring bevarer `*.hashes-before.tsv`, `*.hashes-after.tsv`, stdout/stderr og `source_stable` i resultatet. Testlista og kvalifiseringskrava blir ikkje reduserte.

## Innebygd VM er ei eiga kjørevei

Ny `tools/m2_embedded_stack_gate.no` krev ein eksplisitt absolutt `NC_CLI_CANDIDATE`. Han kompilerer tre eksisterande stakkprøver til bevarte NCB-JSON-input og køyrer dei med kandidatens `run-ncb-pure`, utan å importere ein ny VM-tolk inn i gjesten. CLI-hash, inputhash, effektiv VM-modus, status/exit, veggtid og minnetopp blir registrerte. Både kandidat og erklærte kilder har før/etter-kontroll.

Prøvene dekker stakk/type/unntak, continuation-unwind og callstack/rekursjonsvern. Kvar test har 30 s kjøretidsgrense og 8 GiB prosessgrense; faktisk minnetopp blir rapportert separat. VM-/GC-/profileringsprøver held etter eksisterande policy bokføringsmodus på, også når generell fast-profil er forespurt. Det er den effektive per-test-modusen, ikkje berre profilen, som står i resultatet.

Den installerte source-testvegen bruker ein ekstra VM-executor. Ei ny grundig source-kjøring fekk SIGBUS i installert stage-0; det er ikkje ein timeout og er ikkje lukka av grøn TLS eller direkte embedded-kjøring. Same callstack-kontrakt består direkte i dagens kandidat på 50–65 ms. Ein ekstra nøsta kandidatprobe med byteidentisk test-NCB vart avbroten etter lang kjøring, etter at direkteporten var kvalifisert. Han er korkje godkjent eller ført som timeout/produksjonsfeil. Desse ulike kjøreveiene skal ikkje blandast til eitt hastigheits- eller rotårsaksbevis.

[Attestasjonen](attestations/m2-runtime-profiles-2026-10-31/README.md) bevarer også den raude source-kjøringa og eit sanert SIGBUS-utdrag. Stage-0 er ikkje endra eller promotert. M2 er framleis open.
