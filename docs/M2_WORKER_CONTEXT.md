# M2: private worker-heaper på macOS ARM64

Arbeidet 2026-10-28 bygger videre på [pthread-grunnlaget](M2_PTHREAD_OS.md). En separat kandidat bruker eksisterende ARM64-allokator og konservativ mark/sweep-GC med egen heapadresse, kontrollfelt, stack-base og statiske røtter per OS-arbeider. Dette er ikke en flyttende GC.

`arm64_gc.no` eksponerer eksplisitte heapbase-parametre uten muterbar emitterinnstilling. Normal allocator og collector gir nøyaktig samme maskinkode som før refaktoreringen, kontrollert med SHA-256 for både macOS og Linux.

`arm64_worker_context.no` emitterer en avgrenset worker med privat mmap-arena og utilgjengelig guard-region. Mmap-adressen kontrolleres uten MAP_FIXED; feil gir prosessfeil. To samtidige arbeidere får ulike baser og verdier og venter bak en release/acquire-sperre. Arenaene avmappes før pthread-retur, og alle åtte livsløp joines.

Hver worker gjennomfører 1 024 runder med allokeringsstøy og collect. En heltallsboks og to sykliske NcVal-lister må beholde innholdet. Deretter fjernes direkte røtter og listesyklusen; bare en simulert pending-exception-rot skal overleve. Denne roten flyttes til en stack-slot, registerrøttene tømmes, og boksen må fortsatt overleve. Etter at stack-roten fjernes, må antall levende allokeringer være null. Totalt kontrolleres 1 027 GC-kjøringer per worker. En separat kandidat krever exit 199 og «GC-heap full» ved for stor allokering.

```text
./bin/nc run tools/m2_worker_context_probe.no
NC_TEST_ALL=1 NC_TEST_QUALIFY=1 ./bin/nc test tests/test_arm64_worker_context.no
```

Driveren lagrer kilde-/kandidathasher, manifest, stdout, stderr og exitkoder under `build/m2/worker-context-*`. [Attestasjonen](attestations/m2-worker-context-2026-10-28/README.md) bevarer kjøringsbevisene.

Kandidaten bruker reell NcVal-layout og produksjons-GC, men emittert testarbeid. Pending-/cleanup-feltene beviser rotlivsløpet; de kjører ikke språkets generelle catch/finally/defer-unwind. Ingen NcVal-referanser deles mellom heapene. Generelle AOT-callbacks, globale verdier/cacher, argumentoverføring, exceptions mellom worker og innsender, cancellation og pool-shutdown gjenstår. Native `std.tråd`-pool er fortsatt utilgjengelig. M2 er åpen; Linux-/Windows-worker-runtime og generell trådsikkerhet hevdes ikke.

Alle nye emittere og drivere er Norscode. libSystem/pthread og Darwin-minnesyscallene er eksplisitte OS-grenser. Stage-0-binæren er ikke erstattet eller promotert.
