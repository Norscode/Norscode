# Linux ARM64: rå OS-tråder som grunnlag

`tools/m2_linux_arm64_thread_probe.no` bygger et statisk ELF64/AArch64-program med Norscodes egne instruksjons- og ELF-emittere. Programmet bruker direkte Linux-systemkall. Det bruker ikke libc, assembler, ekstern linker, NcVal-objekter eller delt GC-heap.

Hvert av åtte livsløp starter to kernel-tråder med ulike TID-er. Begge må publisere readiness før hovedtråden åpner en felles release/acquire-sperre. Hver arbeider utfører 100000 atomiske 64-bits inkrementer. Hovedtråden kontrollerer 200000 per livsløp, fullføringsmarkører og kernelens clear-child-tid før stackene gjenbrukes eller frigjøres. Hele prøven gir 1,6 millioner inkrementer.

Flaggmasken `0x350F00` kombinerer VM/FS/files/sighand/thread/sysvsem med parent-settid og child-cleartid. Verdiene følger [Linux UAPI sched.h](https://github.com/torvalds/linux/blob/master/include/uapi/linux/sched.h). Clear-child-tid og futex-vekkingen ved exit er dokumentert i [Linux clone(2)](https://man7.org/linux/man-pages/man2/clone.2.html). Barnet har en separat 16-byte-justert stack og utfører bare rå register-/minneoperasjoner og systemkall; det kaller ingen kode som trenger libc-TLS.

Prøven er faktisk kjørt på Linux ARM64 i lokal Docker Desktop-VM med et eksisterende Ubuntu ARM64-image. Positivt løp avslutter normalt med exit 0 og eksakt markør etter 2005 ms. Et separat løp med PID-grense 2 avslutter kontrollert med exit 1 og tom stdout/stderr. Kontrolleren har 30 s ytre grense, 128 MiB og isolert nettverk/filsystem; en tilfeldig navngitt container ryddes ved timeout. OS-/image-proveniens og rå prosessmetadata er arkivert.

Dette er ikke en integrert `builtin.thread_spawn`-/pool-backend. Den kryssbygde full-CLI-prototypen starter og består closure-signaturprøven, men emitterrapporten har fortsatt to stubber: `thread_spawn/1` og `thread_join/1`. Den er derfor ikke kvalifisert og er ikke promotert. Neste integrasjon må eie descriptor/stack, validering, tidsfrister, cancellation og sikker håndtakskonsumering. Generelle NcVal-callbacks krever dessuten privat runtime-/GC-kontekst som på macOS; rå clone alene gir ingen slik garanti.

[Råbevis](attestations/m2-autonomous-completion-2026-11-05/linux-arm64/).

## Gjenbrukbar primitiv-emitter

`selfhost/native_execution/arm64_linux_threads.no` emitterer nå en separat rå spawn-rutine med descriptor for noop, atomisk inkrement og forsinket condition-signal. Arbeideren leser cancellation med acquire, publiserer fullføring med release og avslutter med kernelens clear-child-tid. Feil opcode, negativt antall eller manglende råadresse gir EINVAL i descriptoren. Språkobjekter og GC berøres ikke.

`tools/m2_linux_arm64_primitive_probe.no` bruker denne faktiske rutinen til å kontrollere 16 arbeiderstarter med 1,6 millioner inkrementer, samt forsinket signal, noop, forhåndssatt cancellation og ugyldig opcode/antall. Ekte Linux ARM64-kjøring besto med eksakt markør og exit 0 etter 1518 ms. PID-grense 2 ga kontrollert exit 1 etter 212 ms. Kontrollerne har fortsatt 30 s grense, 128 MiB og opprydding. Se `linux-arm64/primitives/` i råbeviset. Dette kvalifiserer den rå rutinen innen prøvens kontrakt; CLI-kobling, eide håndtak og tidsavgrenset source-adapter gjenstår.

Den utvidede prøven publiserer også readiness før arbeidet og setter cancellation fra eieren etter observert worker-start. En forsinket signaloppgave med 60000 ms ventetid avslutter da uten å endre telleren; eieren venter på kernelens clear-child-tid før frigjøring. Nulladresse gir kontrollert EINVAL. Hele prøven består på ekte Linux ARM64 med eksakt markør, exit 0, tom stderr og 231 ms ytre veggtid; bevis ligger separat i `linux-arm64/primitives-live-cancel/`.
