# M2 – gjenbrukbare OS-arbeidere med postkasser

Dato: 2026-10-29. Lokal kandidat for macOS ARM64, implementert og emittert i Norscode. M2 og den generelle native-pool-porten er fortsatt åpne.

`selfhost/native_execution/arm64_worker_reuse.no` beholder samme OS-tråd gjennom åtte oppgaver. Hver oppgave bruker eksisterende kompilerte Norscode-callback og NCWV v2-feilgrense, oppretter en privat heap, kontrollerer balanse i unntaks-/cleanup-stakk, samler til null levende objekter og frigir heapen før fullføring. OS-tråden gjenbrukes; heapen gjenbrukes ikke.

Innsenderen eier én postkasse per arbeider. Begge postkassene fylles før innsenderen publiserer en generasjon med release. Arbeiderne leser generasjonen med acquire. Etter oppgaven publiserer wrapperen et eget fullføringsmerke med release; innsenderen bruker acquire før validering og overskriving av meldingen. Merket er forskjellig fra den underliggende enkeltoppgavens merke, slik at innsenderen ikke kan gjenbruke descriptoren før wrapperen er ferdig med den. Generasjonene er avgrenset til 8..1 og skal ikke ombrukes.

Proben oppretter nøyaktig to pthreads før generasjonsløkken og joiner dem etter siste oppgave. Den kontrollerer stabile, ulike pthread-ID-er, også ulike fra hovedtrådens ID. Venstre og høyre arbeider veksler mellom callback-kast og suksess. Begge må dermed lykkes etter egne oppgavefeil. Inndata varierer per generasjon, kopien i innsenderen skal forbli urørt, og resultat, feilkode, cleanup-spor, GC-telling og canary kontrolleres hver gang. Native programmet skal gi exit 42, nøyaktig `M2 pthread OS threads OK` med linjeskift og tom stderr.

Hvis andre pthread_create feiler, publiserer innsenderen en særskilt stoppgenerasjon og joiner den første arbeideren. Denne feilgrenen er implementert, men opprettingsfeil er ikke injisert i denne kvalifiseringen.

```text
NORSCODE_GC_ALLOC=1 NORSCODE_VM_FAST=1 ./bin/nc run tools/m2_worker_reuse_probe.no
NC_TEST_ALL=1 NC_TEST_QUALIFY=1 NC_SLOW_TESTS=1 SLOW_TEST_TIMEOUT=900 ./bin/nc test tests/test_arm64_worker_reuse.no
```

VM-fast-modus gjelder emitterverktøyet. GC i den native kandidaten er aktiv. Ingen C, Python, assembler eller ekstern linker inngår i kandidatbyggingen. pthread-kallene er en eksplisitt OS-grense via libSystem.

Dette er en avgrenset postkasseprotokoll med aktiv venting og fast AOT-callback. Dynamisk oppgavekø, generell funksjonsverdi-/closure-dispatch, flere verdityper, backpressure, parkering/vekking, kansellering, deadlines og generell shutdown er fortsatt utestående. Ingen generell std.tråd-backend, delt heap, Linux-/Windows-kvalifisering eller ny stage-0 hevdes.

Se [attestasjonen](attestations/m2-worker-reuse-2026-10-29/README.md).
