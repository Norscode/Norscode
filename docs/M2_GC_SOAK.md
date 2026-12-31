# M2 – lengre blandet native GC-last

`tools/fixtures/m2_gc_timed_mixed.no` støtter nå eksplisitt varighet gjennom `NORSCODE_M2_GC_DURATION_MS`. Standard er fortsatt 60000 ms, med samme resultatmarkør og terskler som før. Godkjente varigheter er 60000–86400000 ms i kanonisk heltallsformat. Kjøringen krever fortsatt native ARM64-probe og 128 MiB GC-heap.

Målingen krever at hele den valgte tiden har gått, at automatisk GC faktisk har kjørt, og at payload/grafer forblir korrekte gjennom rotutskifting og eksplisitt innsamling. Samlet beholdt volum beregnes fra unionen av live-map-intervallene. Vekstgrensen er fortsatt mindre enn 8 MiB; lengre varighet løsner ikke minnekravet. Overløp på 30 sekunder godtas ikke. En ytre prosessgrense må settes over valgt varighet og dette toleransevinduet.

Sluttmålingen inkluderer både requested_ms og elapsed_ms. Fem minutters prøve er et mellomsteg; time-/døgnlast, OS-OOM og andre mål krever egne bevis. Dette lukker ikke det historiske adaptive VM-avviket.

Eksempel for en allerede kildebygd og kvalifisert binær:

```text
NORSCODE_GC_ALLOC=1 NC_GC_HEAP_MIB=128 \
NORSCODE_M2_OOM_PROBE=native-arm64-timed-mixed-v1 \
NORSCODE_M2_GC_METRICS=/absolutt/sti/metrics.tsv \
NORSCODE_M2_GC_DURATION_MS=300000 /absolutt/sti/soak-native
```

Det eksisterende native-gate-scenariet er fremdeles en 60-sekunders prøve med 90-sekunders ytre grense. Lengre last kjøres separat med eksplisitt høyere prosessgrense; den skal ikke hevdes godkjent av den gamle porten.

[Samlet attestasjon](attestations/m2-consolidated-2026-10-31/README.md) bevarer femminuttersresultatet, parserkontrollene og den endelige kandidatens 60s-regresjon med separate kilde-/binærhash.
