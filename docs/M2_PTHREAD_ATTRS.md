# M2 – pthread-attributter og stakkgrense

2026-10-30: Den avgrensede Mach-O-importlisten støtter nå `pthread_attr_init`, `pthread_attr_setstacksize`, `pthread_attr_destroy` og `nanosleep` fra libSystem. Grensen på åtte importplasser, duplikatavvisning og avvisning av andre symboler er beholdt.

Den Norscode-emitterte ARM64-prøven bruker en 64-byte `pthread_attr_t`, etter Darwin ARM64-ABI-en. Den kontrollerer init, OS-avvisning av én byte stakk, godkjenning av 65536 byte, faktisk create med attributtet, join med callback-returverdi 42, destroy og nanosleep med null timespec. Callbacken bruker ingen NcVal eller GC. Hvert feilpunkt gir egen exitkode 10–17. Feilrutene avslutter prøveprosessen; de kvalifiserer ikke opprydding i en gjenbrukbar backend.

[Attestasjonen](attestations/m2-pthread-attrs-2026-10-30/README.md) viser 2/2 tester uten hopp og faktisk native exit 42 med tom stderr. Strict- og feature-check består. Prøven gjelder import-/ABI-grensen og etablerer ikke tidsnøyaktighet eller cancellation.

`thread_spawn`/`thread_join` i ordinær CLI er fortsatt åpne. Neste steg er rå descriptor-callback med atomics/cancel/condition, feilopprydding og kobling til fragmentbasert codegen. Ingen ny full CLI-kandidat eller seed er bygd eller promotert her.
