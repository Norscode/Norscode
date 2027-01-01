# M2 – kopiformat for poolens tekstverdier

`std/runtime/worker_pool_values.no` implementerer NCPV v1 i Norscode for verdiene i den eksisterende pool-ABI-en: tekstordbok som argument og tekst som resultat. Formatet kopierer bytes; det inneholder ingen NcVal-peker, funksjonspeker, JSON eller eval. Codec-en er nå også brukt i en [egen native byte-/callback-grense med ekte OS-arbeidere](M2_WORKER_VALUES.md), men er ennå ikke en utvidelse av kødriverens NCWV v2-heltallsmeldinger. Den generelle `builtin.thread_pool`-porten er fortsatt rød.

## Format og grenser

| Offset | Innhold |
| --- | --- |
| 0–3 | ASCII `NCPV`: 78, 67, 80, 86 |
| 4 | Versjon 1 |
| 5 | Type: 1 for resultattekst, 2 for argumentordbok |
| 6–7 | Reservert; må være null |
| 8 og videre, type 1 | uint32 little-endian byteantall, så akkurat disse tekstbytene |
| 8 og videre, type 2 | uint32 little-endian antall par, deretter lengde+bytes for hver nøkkel og verdi |

Pakker kan være høyst 65 536 bytes, tekstfelt høyst 16 384 bytes, nøkler høyst 256 bytes og ordbøker høyst 64 par. Tom tekst, tom ordbok og tom nøkkel er gyldig. Formatet bevarer alle 256 byteverdier, inkludert NUL og ugyldig UTF-8, i samsvar med runtime-ABI-ens bytebaserte tekststrenger. Norsk tekst og emoji bevares uten normalisering. Rekkefølgen på ordbokpar følger nøkkeliterasjonen; formatet lover ingen kanonisk sortering.

`encode_args`/`decode_args` og `encode_result`/`decode_result` har separate typer i headeren. Feil type, versjon eller reserverte bytes, ugyldige byteverdier, overskredne grenser, avkorting, duplikatnøkler og bytes etter siste verdi kaster en feil. Lengder kontrolleres før tekstbygging. Koderen kontrollerer resterende pakkekapasitet før hvert felt legges til; feil gir ingen delvis returverdi. Dekoderen lager en ny ordbok og nye tekstverdier. Returverdier deler ingen muterbar struktur med innpakken eller innordboken.

## Kvalifisering og neste kobling

`tests/test_worker_pool_values.no` bruker gullbytes for begge meldingstyper og tester kopiuavhengighet, binære verdier, Unicode, alle avkortinger av to små gullpakker, feil header/type/bytes, duplikatnøkler, tomme verdier, felt-/nøkkel-/antallsgrenser og en pakke på nøyaktig 65 536 bytes samt én byte for mye. Samme test kjøres gjennom vanlig `bygg-native` i den nye native-kontrakten `pool-values`.

[Den første codec-attestasjonen](attestations/m2-pool-values-2026-10-29/README.md) viser 3/3 kildetester og godkjent native codec-kontrakt på macOS ARM64. Den kvalifiserer formatet i vanlig native-kode. Den senere [OS-arbeidergrensen](M2_WORKER_VALUES.md) prøver reell tekstoverføring mellom private heaper, og [tekstdriveren](M2_POOL_TEXT.md) kobler den til gjenbrukbar kø/livssyklus med 1–8 AOT-callbacker. Ordinær pool-ABI, delte bruker-atomics, scope/capabilities og øvrige M2-krav gjenstår.
