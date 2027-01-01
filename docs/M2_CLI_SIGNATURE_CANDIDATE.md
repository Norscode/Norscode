# M2 – full CLI med closure-signaturer

Oppfølging samme dato: kandidaten har nå bygd en [byteidentisk neste generasjon](M2_CLI_FIXEDPOINT.md). Den separate fastpunktporten kvalifiserer både NCB og CLI-binær; prepare-kontrollen beskrevet nedenfor er beholdt som opprinnelig delbevis.

2026-10-30: En ny isolert macOS ARM64-kandidat er bygd i `build/m2/cli-candidate-b67ced96c674341fd0e10ebc/nc`. Den har innebygd oppdatert kompilator og VM, og streng emitterrapport viser null uløste kall og null stubber. SHA-256 er `c1d70b8c45e297dcd2ca9dfb188886a947dec9883fbad085e1a1abf04ef034b9`.

Kandidaten består de sju eksisterende CLI-smoke-kontrollene og 13 signatursteg gjennom vanlig `compile`, `run-ncb-pure`, `run`, skyggeheap og `bygg-native` med åtte faktiske native kjøringer. Disse bruker kandidatens innebygde kompilator; den særskilte signatur-emitterfronten er ikke brukt. Vanlig native bygg avviser utdatert prebuilt og bruker aktuell Norscode-codegen, uten endring av hashporten.

En frisk tråd-/pool-regresjon består også **6/6 steg**, inkludert ordinært pthread- og automatisk pool-bygg med faktisk kjøring. Kandidaten er dermed kontrollert både for de nye signaturene og det eksisterende tråd-/pool-utvalget.

Den nye kompilatoren gjenskaper også CLI-ens komplette NCB JSON byteidentisk med byggegrunnlaget: 6 108 634 byte, SHA-256 `a4c7a7f1e876601431b18f1426ada0354a1edcc649aafdbd283014b888904225`. Den tidsavgrensede reprisen med eksplisitt rask VM-modus avslutter med exit 0. En direkte probe uten dette valget ble avbrutt etter at samme NCB var skrevet; stor selvkompilering i den modusen er ikke kvalifisert. Dette er prepare-paritet, ikke et bevist binært fastpunkt eller en komplett bootstrap-/releaseport.

[Attestasjonen](attestations/m2-cli-signatures-2026-10-30/README.md) bevarer råresultater og identiteter. Forrige kandidat avvises av den nye signaturporten, som negativ kontroll. Installert `./bin/nc`/stage-0 er uendret; den nye binæren må velges eksplisitt. Ingen dist-/bootstrap-promotering er utført. Øvrige M2-, plattform- og releaseporter gjenstår.
