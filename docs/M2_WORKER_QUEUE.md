# M2 – AOT-register og delt oppgavekø

Dato: 2026-10-29. Lokal macOS ARM64-kandidat, ikke den aktive `std.tråd`-backenden. M2 er fortsatt åpen.

`worker_dispatch_binding.no` binder 1–8 forskjellige, eksplisitt navngitte funksjoner med ett argument til en kompilert Norscode-mal. Inngående NCB og malen endres ikke. Modulinitialisering, reserverte navn, ukjente/dupliserte funksjoner, feil aritet og manglende/flertydige kallplasser avvises. Siste int64 i den kopierte meldingen velger registrert kallmål; resten kopieres til callback-argumentet. Uregistrerte plasser og ukjente ID-er gir et isolert oppgavefeilsvar. Ingen kjeldestreng evalueres, og ingen funksjonspeker eller NcVal krysser heapgrensen.

`arm64_worker_queue.no` legger en avgrenset batch-kø over eksisterende oppgavegrense. To gjenbrukte pthreads får én startoppgave hver og henter deretter resterende arbeid fra samme køcursor med ARM64 LDAXR/STLXR. Hver vellykket claim øker cursoren én gang; tom kø avslutter arbeideren. Begge tråder joines før innsenderen frigir meldingsområdet. Opprettingsfeil for andre arbeider har stopp/join-gren, men er ikke feilinjisert. Batchgrensen er 2–24; den levende kvalifiseringen bruker åtte oppgaver.

Hver oppgave oppretter og frigir sin private heap. To registrerte funksjoner og deres modulkvalifiserte kall kjører i samme AOT-bilde per arbeider. Resultater inneholder ingen worker-peker. Kopierte verdier, feilstatus, cleanup-spor og canary kontrolleres etter join; hver oppgave har en registrert OS-arbeider som eier. Antall fullførte oppgaver summeres til batchstørrelsen, og cursoren må ende nøyaktig ved køslutt.

Proben bygger to kandidater og kjører hver åtte ganger: blandet suksess/list-unntak/strengunntak og samme kø med en uregistrert callback-ID. Det gir 16 native kjøringer og 128 oppgaver, alle med forventet exit 42, nøyaktig stdout og tom stderr. Dette er begrenset stresstesting, ikke bevis for alle scheduling-interleavings.

```text
NORSCODE_GC_ALLOC=1 NORSCODE_VM_FAST=1 ./bin/nc run tools/m2_worker_queue_probe.no
NC_TEST_ALL=1 NC_TEST_QUALIFY=1 NC_SLOW_TESTS=1 SLOW_TEST_TIMEOUT=900 ./bin/nc test tests/test_arm64_worker_queue.no tests/test_arm64_worker_reuse.no tests/test_arm64_worker_task.no
```

VM-fast gjelder emitterverktøyet; native GC er aktiv. Kandidaten bygges i Norscode uten C, Python, assembler eller ekstern linker. pthread er en eksplisitt OS-grense via libSystem.

Dette er en forhåndsfylt batch med faste meldingsområder, aktiv venting ved oppstart og int64-vector-kontrakt. Integrasjon i ordinær `std.tråd`/`builtin.thread_pool`, dynamisk submit, generasjonsbundne task-handles, release, cancellation/deadlines, generell shutdown, parkering/vekking, closures, flere verdityper og plattformmatrise gjenstår. Den eksisterende native pool-porten må derfor fortsatt være rød.
