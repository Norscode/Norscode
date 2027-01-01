# M2 – avgrenset replay av adaptiv GC-prøve

`tools/m2_gc_adaptive_replay.no` kompilerer et Norscode-program som kjører dagens `test_runtime_gc_adaptive.start` 64 ganger. Porten starter 16 separate programmer gjennom ordinær `run-ncb-pure`, med eksplisitt shadow-modus og hosted av. Den gjør ingen automatiske retries. Hvert forsøk må gi exit 0, tom stderr og korrekt positiv markør; ellers feiler porten.

Hver portkjøring reserverer en eksklusiv bevismappe. NCB JSON, compile-logg, stdout/stderr fra hvert forsøk, exit/status, tidsbruk og RSS-topp beholdes. Manifestet registrerer stage-0-/input-/kildehash og tidsstempler; forsøksintervallene gjør samtidige kjøringer etterprøvbare. Prosessgrensene er 60000 ms, 1 GiB og 64 filbeskrivelser per program.

To samtidige løp gir 32 programmer og 2048 utførelser av GC-prøven. Dette er en avgrenset kilde-/VM-kvalifisering av heapmodellens terskel, røtter og collection-teller. Det er ikke native ARM64-GC-kvalifisering, langtidslast eller bevis for at det eldre sporadiske adaptive avviket er rettet. Programmet bygger på dagens prøve og kilder; den opprinnelige mislykkede inngangen blir ikke erstattet eller omklassifisert.

`test_runtime_gc_adaptive_replay` inngår også i minneporten, nå 10 tester. Testløperen tvinger runtime-GC-testene til bokføringsmodus selv når det generelle fast-flagget er satt. Se [testbevis](attestations/m2-gc-adaptive-replay-2026-10-31/README.md). M2 og det gamle uavklarte avviket er fortsatt åpne.
