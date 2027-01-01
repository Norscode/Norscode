# M2 – første macOS OS-trådbinding

Dato: 2026-10-28. Denne leveransen lukker OS-importgrunnlaget for tråder på macOS ARM64. **Den lukker ikke `builtin.thread_pool` eller M2.** Normal CLI, stage-0 og den eksisterende importfrie Mach-O-emitterens API er beholdt.

## Implementasjon og kjøring

`selfhost/native_execution/macho_arm64_imports.no` bygger en egen Mach-O-variant med dyld chained fixups og en separat RW `__DATA`-side for importpekere. `__TEXT` er RX, `__LINKEDIT` er R. Symbolbindingen går til det allerede dokumenterte macOS-systembiblioteket `/usr/lib/libSystem.B.dylib`. Ingen valgfri dylib, `dlsym`, C-kilde, assembler eller ekstern linker brukes. Importlisten tillater bare fem navngitte pthread-primitiver og avviser duplikater og andre navn.

`tools/m2_pthread_probe.no` emitterer et lite ARM64-program, signerer det med den Norscode-eide ad hoc-signeringen og kjører det med tidsgrense. Programmet bruker `pthread_create`, `pthread_join` og `pthread_self`. Begge arbeidere må starte og publisere sin identitet før hovedtråden åpner en felles release/acquire-sperre. Hver arbeider utfører 100 000 maskinsteg. Hovedtråden kontrollerer tellere, ulike identiteter og join-resultater. Hele livsløpet gjentas åtte ganger i samme prosess; forventet exitkode er 42 og stdout må stemme nøyaktig. Tidlig opprettingsfeil åpner sperren og joiner en eventuell første arbeider.

Arbeideren er et emittert native-primitiv over rå deskriptorer. Den bruker **ingen NcVal-heap, GC eller Norscode-unwind**. Dette er derfor bevis for ekte OS-tråder og systembindingen, ikke generell parallell kjøring av Norscode-funksjoner.

```text
./bin/nc run tools/m2_pthread_probe.no
NC_TEST_ALL=1 NC_TEST_QUALIFY=1 ./bin/nc test tests/test_macho_arm64_imports.no tests/test_macho_arm64_emitter.no
```

Proben krever macOS ARM64 og gir eksplisitt feil på andre verter. Strukturtesten kan kjøres på andre verter og rapporterer da at macOS-eksekveringen ikke inngår.

## Verifikasjon

- Den nye importtesten og den eksisterende Mach-O-emittertesten består: 2/2, ingen hopp.
- Små og større enn én tekstside store Mach-O-programmer lastes og kjører med dyld-importer og gyldig signatur.
- Importtabellens offset, ordinaler, segmenter, beskyttelse og header/entry kontrolleres. Ukjente, dupliserte og manipulert navngitte symboler avvises.
- Den levende OS-proben består åtte livsløp med to tråder per livsløp og 1,6 millioner arbeidsteg totalt.
- Feature-check kjøres på de fire tilførte/endrede kildefilene.
- Den skjerpede `native-pool`-kontrakten er bygd og kjørt separat. Resultatet er fortsatt exit 2, `NATIV-GAP:thread_pool`; porten gir exit 1.

Rålogger, kildemanifest og kandidathash ligger under [attestations/m2-pthread-2026-10-28/](attestations/m2-pthread-2026-10-28/README.md). Lokal dist er uendret. Ingen seed er promotert eller release publisert.

## Neste nødvendige integrasjon

Det er ikke trygt å sende eksisterende NcVal-funksjoner rett til `pthread_create`. ARM64-heapen bruker blant annet bump-register `x28`, en fast heap-kontrollblokk og én registrert stack-base. Unntaksfeltene ligger i den globale konteksten. En ekstra OS-stack er ikke automatisk en GC-rot, og samtidige arbeidere kan ikke dele disse feltene uten koordinering.

Før pool-dispatch kan kobles til OS-bindingen må følgende implementeres og testes:

1. En worker-bootstrap som initialiserer register-/heapkontekst og registrerer stack/røtter før callbacken starter.
2. Trådlokal unwind-/cleanup-tilstand og sikkert eierskap til argumenter og returverdier.
3. En synkronisert allocator og GC-protokoll som dekker alle arbeidere og deres rå pekere.
4. En eksplisitt callback-tabell i AOT-bildet, med støtte i reachability og kontroller ved dispatch.
5. Pool-kø, generationshåndtak, cancellation, deadlines, release og drenerende shutdown over ekte arbeidere.

`tools/fixtures/m2_native_thread_pool.no` krever nå to bruker-callbacks som begge må nå en atomisk sperre, fullføre og rapportere ulike trådidentiteter. Den avviser kooperativ backend og manglende backendmetadata. Dermed blir ikke M2 grønn bare fordi en fremtidig pool kan opprettes og lukkes.

Formatgrunnlag: Apples [dyld fixup-chains.h](https://github.com/apple-oss-distributions/dyld/blob/main/include/mach-o/fixup-chains.h). OS-biblioteket er en eksplisitt plattformgrense; det er ikke en ny Norscode-kompilator eller et tredjeparts runtimebibliotek.
