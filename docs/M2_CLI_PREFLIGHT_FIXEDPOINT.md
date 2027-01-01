# M2 – binært fastpunkt med modulvalidering

2026-10-30: Fastpunktkandidaten `build/m2/cli-candidate-3d245246559216382b869dfa/nc` er bygd av den kvalifiserte CLI-kandidaten `build/m2/cli-candidate-9c6c23cf91bea4b1a264a836/nc`. **Både CLI-NCB og binær er byteidentiske mellom generasjonene**, med korrekt byggeridentitet, exit 0 og null uløste kall/stubber i begge emitterrapporter.

CLI-binæren er 25 069 465 byte med SHA-256 `fe8b0595488722b5d4e93aea785359ee6c1122bf079d5cc620dec1734d011f5d`. Komplett CLI-NCB er 6 139 620 byte med SHA-256 `c42ed4a22bd7b09406d7e44ce4b90a6d35d45d3e38515ec6dbaddb3601bcf850`.

Neste generasjon består **7/7 smoke-kontroller og 9/9 utvidede loadersteg**, inkludert innebygd modulvalidering i rask VM, skyggeheap og vanlig `run`. En separat kald prepare med kompilator-/stdlib-cacher deaktivert gir også byteidentisk NCB og exit 0. Signatur- og poolbevisene (13/13 og 6/6) tilhører forgjengeren, som nå er bekreftet byteidentisk med neste generasjon; denne omgangen gjentar smoke- og loaderportene.

`tools/m2_cli_fixedpoint.no` krever to byggeområder med fullført emisjon og ren rapport, og at neste generasjons `bootstrap-host.tsv` peker til forgjengerens faktiske binær og hash. Filene sammenlignes med størrelse, SHA-256 og rå filinnhold. En negativ kontroll med samme kandidatområde på begge sider avvises med exit 1 på feil byggerlinje.

[Attestasjonen](attestations/m2-cli-preflight-fixedpoint-2026-10-30/README.md) samler kilde-/artefakthasher, byggeridentitet, sammenlikning og rålogger. Den tidligere [CLI-kvalifiseringen](M2_CLI_PREFLIGHT_CANDIDATE.md) dokumenterer loader-, signatur- og tråd-/poolkontraktene for forgjengeren.

Avgrensning: et fastpunkt i denne arbeidskopien på macOS ARM64 er ikke en full kald bootstrap i ren utsjekk eller samlet M2-/CI-/releasegodkjenning. Kald prepare er kvalifisert separat; vanlig binæremisjon bruker validert import-/cacheflyt. Kildecommit er ikke frosset, andre mål og runtime-/ressursgrenser gjenstår. Stage-0 og prebuilt-hashene er uendret.
