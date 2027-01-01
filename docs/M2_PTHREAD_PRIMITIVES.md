# M2 – rå pthread-primitiver

2026-10-30: `arm64_pthread_primitives.no` emitterer en gjenbrukbar macOS ARM64-kjerne med spawn, join og descriptor-callback. All kode emitteres i Norscode. Ingen C, Python, assembler, ekstern linker, NcVal eller GC brukes ved callback-grensen.

`spawn(desc, importbase, stack_bytes)` tar en 64-byte descriptor og returnerer pthread-handle eller negativ errno. Importrekkefølgen er eksplisitt. Attributter initialiseres, stakkstørrelsen settes og attributtene destrueres både ved setstacksize-/create-feil og etter vellykket create. Etter create returneres handle også dersom attr_destroy skulle feile, slik at en levende tråd ikke mister eieren. Denne sjeldne destroy-feilen rapporteres ikke separat. Descriptoren og cellene må holdes levende til OS-join er fullført; rutinen validerer ikke vilkårlige minnepekere.

Callbacken støtter noop, atomisk inkrement og condition-signal. Den bruker acquire/release-eksklusiver for delte celler, leser cancel med acquire, publiserer done med release og vekker Darwin ulock-ventere. Condition-delay bruker inntil én millisekund per nanosleep-kall og kontrollerer cancel mellom kallene. Sleep-feil avslutter callbacken med descriptor-feilkode 4; den lover ikke EINTR-retry eller presis veggklokketid. Delay er antall ventesteg, ikke en absolutt deadline.

Descriptorlayout, 8-byte felt: `op`, `done`, `cancel`, `addr`, `count`, `importbase`, `error`, reservert. Op utenfor 0–2, negativ count/stakk og null/feiljustert celle for op 1–2 avvises før create. Rågrensen forutsetter gyldig descriptor og importbase. `join(handle, importbase)` utfører faktisk pthread_join og returnerer negativ errno ved feil. Handle-tabell, timeout og konsumering tilhører fortsatt ABI-adapteren som må kobles inn.

[Attestasjonen](attestations/m2-pthread-primitives-2026-10-30/README.md) dokumenterer den opprinnelige kjøringen før CLI-kobling. Senere samme dato er [ABI-adapter og ordinær Mach-O-kobling](M2_PTHREAD_ABI.md) implementert, med monoton klokke som syvende OS-import. Resultatene fra den senere CLI-kvalifiseringen holdes separat. Ingen seedpromotering eller M2-godkjenning følger av den opprinnelige kjerneprøven.
