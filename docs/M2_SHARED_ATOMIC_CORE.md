# M2 – delt int64-kjerne uten delte GC-objekter

Dato: 2026-10-29. Vert/mål: macOS ARM64. M2 er fortsatt åpen.

`std.runtime.shared_atomic_core` gir en avgrenset atomisk kjerne for opt-in poolprogrammer. Den deler 32 rå celler mellom koordinator og OS-workers, mens alle NcVal-bokser, lister, argumenter og resultater ligger på private GC-heaper. En celle identifiseres med slot og generasjon; ingen rå adresse sendes i argumentene.

Arenaen ligger ved DATA+12800, etter callback-registerets største tillatte utstrekning. Den har owner-lock, magic, den eksplisitte `pthread_self`-importen og 32 celler à fire 64-bit ord: generasjon, aktiv-status, verdi og versjon. Descriptorens gate peker på arenaen gjennom et eget kontrollfelt. Worker-wrapperen installerer dette rå kontrollhandtaket i en reservert global slot før kompilert kode kjører. Pekeren ligger utenfor workerens GC-heap og tømmes sammen med konteksten før zero-live/munmap.

## Operasjoner og eierskap

`operate(op, slot, generation, value, expected)` returnerer en ny privat liste `[status, observed, value, version, generation, slot]`. Operasjonene er create, load, store, exchange, fetch-add, CAS og destroy. Status er 0=ok, 1=foreldet handle, 2=ugyldig request, 3=versjon oppbrukt, 4=CAS mismatch og 5=full arena.

Alle operasjoner serialiseres gjennom én prosesslokal hardware-lock med LDAXR/STLXR, acquire/release og DMB ISH. Lock-ordet inneholder faktisk OS-trådidentitet. De private read/write/unlock-hookene avviser feil eier; rekursiv lock og ugyldig kontrollkontekst gir eksplisitt invariantfeil. Dette er en korrekthetsorientert, aktivt ventende kjerne uten parkering eller fairness-garanti.

Norscode-koden holder låsen gjennom validering og celleovergang og bruker `endeleg` for frigivelse, også ved retur/unntak. GC under kritisk seksjon er lokal for deltakeren og får ingen delte NcVal-pekere. Generasjon øker ved gjenbruk og stopper ved 2147483647; gamle handles blir ikke gyldige igjen. Versjoner stopper ved samme grense. Mislykket CAS endrer verken verdi eller versjon. Fetch-add bruker int64-wrap.

Programinngangen nullstiller aktive celler etter at alle pooler er joina. Generasjoner beholdes. Den ytre inngangen krever både frigitt lock og null aktive celler; brudd gir transportfeil exit 71. `reset` og OS-hookene er interne verktøy uten ferdig scope/capability-policy.

## Kvalifisering og neste kobling

Native-prøven tester gjenbruk/foreldede handles, kapasitet, CAS, exchange/store/fetch-add og int64-overløp. To AOT-callbacker venter bak en delt sperre og gjør 100 inkrementer hver med eksplisitt GC underveis. Koordinatoren krever readiness=2 før sperren åpnes, sluttverdi/versjon 200 og samlet observed-sum 19900. Tre aktive celler og beholdte oppgaver overlates til entry-cleanup. Den tidligere builtin-poolprøven brukes som regresjon.

Dette er **ikke koblingen av `builtin.atomic_operation` eller `std.runtime.atomic`**. Kjernen har et internt numerisk API og én sterk minneordning. Versjonert request-/handle-format, validering av memory-order, thread-current-id, scope/capabilities og framdrift for den opprinnelige pool-fixturens venteløkke gjenstår. Den opprinnelige native pool-porten skal fortsatt være rød.

[Kvalifisering og råbevis](attestations/m2-shared-atomic-core-2026-10-29/README.md).
