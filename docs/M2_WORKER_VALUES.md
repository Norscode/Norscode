# M2 – tekstverdier over en ekte OS-arbeidergrense

Videre arbeid: [tekstdriveren](M2_POOL_TEXT.md) kobler nå denne bytegrensen til gjenbrukbare arbeidere og state-eid kø/livssyklus. Engangskandidatene nedenfor beholdes som egen grensekvalifisering.

Den nye eksplisitte AOT-kandidaten flytter [NCPV v1](M2_POOL_VALUES.md)-argumenter og tekstresultater mellom innsenderen og to ekte macOS ARM64-arbeidere. Callbacken får en ny tekstordbok på sin private heap, aldri innsenderens NcVal-objekter. Dette er en ny byte-/callback-grense; den eksisterende kødriveren bruker fortsatt NCWV v2-heltallsvektorer, og vanlig `builtin.thread_pool` er fortsatt uferdig.

## Kjeden

`arm64_worker_bytes.no` implementerer NCWB v3: 32-byte transportheader med magic `0x4e435742`, versjon 3, uint64 byteantall og uint64 status, etterfulgt av høyst 65 536 bytes. Inn- og utpakke har stride 65 568 bytes. Request-status er 1; ferdig svarstatus er 1 for verdi og 2 for oppgavefeil. Status publiseres med release først etter at arbeiderens heap er tømt med zero-live-kontroll og unmap-et. Proben leser først etter faktisk `pthread_join`.

Rådekoderen lager en privat byte-liste og bruker arbeiderens egen cache for byte-heltall. Den kompilerte Norscode-malen `m2_worker_value_boundary.no` validerer og dekoder NCPV, kaller ett eksplisitt AOT-bundet callback-mål og koder tekstresultatet. Inputvalidering og resultatvalidering gir avgrensede faste feiltekster. Tekstunntak fra callbacken kopieres med høyst 16 384 bytes; andre unntak får en fast feiltekst. Den rå koderen kontrollerer liste-/heltallstyper og bytegrenser og flytter bare bytes til utpakken. Ingen NcVal- eller funksjonspeker inngår i pakkene.

Den nye `program_bytes`-inngangen i den eksisterende arbeider-emitteren krever en eksplisitt byte-catch-markør. De tidligere scalar-/vektor-/oppgaveinngangene beholder signatur og format. Arbeiderne har egne faste virtuelle heapbaser, globals, cache, GC og unwind/cleanup-tilstand. Opprydding og publisering bruker samme eksisterende zero-live-/unmap-kjede som heltallsoppgavene.

## Native bevis

`tools/m2_worker_values_probe.no` bygger seks separate kandidater fra aktuelle NCB-kilder, gjennom Norscode-emittert ARM64/Mach-O/dyld og signering. Hver kandidat oppretter og joiner to OS-arbeidere. Ingen C, assembler, ekstern linker, eval eller promotert seed inngår.

| Kandidat | Kontroll |
| --- | --- |
| `text` | Norsk tekst, emoji, NUL og alle 256 byteverdier; callbacken muterer sin private ordbok og kjører GC |
| `throw` | Tekstunntak med NUL og norsk tegn kopieres som oppgavefeil |
| `bad-result` | Et heltallsresultat avvises av tekstkontrakten |
| `bad-request` | Ugyldig NCPV avvises inne i den kompilerte catch-grensen |
| `maximum` | Nøyaktig 65 536 inputbytes dekodes på arbeiderheapen; 16 384 tekstbytes returneres |
| `empty` | Tom argumentordbok og tom resultattekst |

Innsenderen eier separate mmap-områder for bytepakkene gjennom begge joins og frigir dem etter validering. Den sammenligner hver inputbyte med originalen etter kjøring, hver outputbyte med forventet NCPV-pakke, alle transportheaderfelt og en kanariverdi etter hver toveis buffer. Den krever forskjellige arbeider-ID-er, begge ulike innsenderens, og ferdigmarkøren fra begge oppryddede arbeidere. Hver kandidat må gi exit 42 med tom stdout og stderr.

## Begrensninger og neste kobling

[Attestasjonen](attestations/m2-worker-values-2026-10-29/README.md) viser 3/3 tester uten hopp, seks godkjente bytekandidater og fire godkjente regresjonskandidater for heltallsdriveren. Bytekandidatene utfører tolv arbeideroppgaver i separate engangstråder; to avvises før callback-kallet på grunn av ugyldig NCPV. De beviser ikke køstyring eller gjenbruk med byteformatet. Den senere [tekstdriveren](M2_POOL_TEXT.md) prøver claim/lease, gjenbruk, cancel, wait og shutdown med 1–8 AOT-callbacker separat. Vanlig `std.tråd`/`builtin.thread_pool`, delte bruker-atomics, scope/capabilities, parkering og plattform-/feilmatrisen gjenstår.

Rå NCWB-header og AOT-markør er interne grenser for den lukkede byggeren; ugyldig rå transporttilstand er fatal. Avvisning av ugyldig NCPV inne i gyldig NCWB er en vanlig oppgavefeil. Denne proben kvalifiserer ikke alle OS-feilkoder eller opprydding ved hver mulig syscall-/join-feil. Ingen generell native-pool- eller M2-godkjenning hevdes.
