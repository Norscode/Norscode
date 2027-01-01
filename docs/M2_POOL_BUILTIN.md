# M2 – direkte builtin-poolkall i opt-in native-bygg

Dato: 2026-10-29. Vert/mål: macOS ARM64. M2 er fortsatt åpen.

Opt-in-byggruten binder nå direkte `builtin.thread_pool(req)` til samme Norscode-adapter som `std.tråd`. Den opprinnelige `std.tråd._pool_kall`-wrapperen beholdes, inkludert resultatkontroll og catch. Dens builtin-kall går gjennom den samme bindingen som brukerkodens direkte kall. Dermed kan et pool-/task-handle opprettes gjennom ett API og brukes eller frigis gjennom det andre.

`worker_pool_abi_binding.bind_builtin` går gjennom koordinatorens NCB-funksjoner og erstatter statiske `CALL builtin.thread_pool/1` med et reservert direkte kallmål. Den støtter også den eldre uqualifiserte builtinformen `CALL thread_pool/1`, men bevarer en faktisk brukerfunksjon med dette navnet. Funksjonskart og kode i inngående NCB muteres ikke. Feil aritet, malformed kall, dobbel binding og kollisjon med det reserverte funksjonsnavnet avvises.

Kallmålet henter den GC-forankrede koordinator-konteksten og kaller adapterens ordinære ABI-handler. Ingen NcVal-peker eller kontekst deles med worker-heapene. Worker-bildene får ikke en pool-eier eller denne bindingen. Den tidligere `bind`-varianten beholdes for eksisterende avgrensede prober.

Bygging skjer fortsatt via den eksplisitte [opt-in-ruten](M2_POOL_BUILD.md), med forhåndsregistrerte AOT-callbacker, to arbeidere og kopierte tekstordbøker/tekstresultater. Stage-0 er uendret; kildefronten `tools/build_native_pool.no` brukes før en separat seed-promotering. Vanlige bygg uten opt-in får ikke automatisk en pool-backend. Dynamiske builtin-funksjonsverdier og pool-kall fra workers er ikke kvalifisert.

Den nye native-fixturen blander direkte builtin-kall og `std.tråd` i begge retninger. Den prøver ugyldige ABI-requests, overlappende create, kopierte argumenter, NUL-/UTF-8-tekst, callback-unntak, queued/running cancel, wait-timeout, release og resultater beholdt over ny pool-generasjon. En tredje, tom pool overlates til entry-cleanup. En separat én-callback-kandidat kontrollerer opprydding ved ufanga unntak.

[Kvalifisering og råbevis](attestations/m2-pool-builtin-2026-10-29/README.md). Den opprinnelige native pool-porten skal fortsatt være rød: delte bruker-atomics, standardvalg uten eksplisitt register, scope/capabilities og bredere runtime-/plattformkvalifisering gjenstår.
