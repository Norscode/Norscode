# M2 – binært fastpunkt på macOS ARM64

Oppfølging: [et nytt fastpunkt med modulvalideringen innebygd](M2_CLI_PREFLIGHT_FIXEDPOINT.md) er kvalifisert for den senere CLI-kandidaten. Resultatene nedenfor gjelder den tidligere generasjonen med closure-signaturer.

2026-10-30: Den kvalifiserte CLI-kandidaten `b67ced96c674341fd0e10ebc` har bygd neste generasjon i `build/m2/cli-candidate-9dff78bd4e173da236490aab/nc`. Både komplett NCB JSON og ferdig CLI-binær er byteidentiske mellom generasjonene. Byggemanifestet identifiserer foregående kandidat som bygger; begge generasjonene har null uløste kall og null stubber.

CLI-binæren er 24 920 857 byte med SHA-256 `c1d70b8c45e297dcd2ca9dfb188886a947dec9883fbad085e1a1abf04ef034b9`. NCB-grunnlaget er 6 108 634 byte med SHA-256 `a4c7a7f1e876601431b18f1426ada0354a1edcc649aafdbd283014b888904225`.

En separat kald prepare-kjøring med kompilator-/stdlib-cacher deaktivert gjenskaper samme NCB, med exit 0. Den nye binæren består også **7/7 CLI-smoke-kontroller og 13/13 signatursteg**, inkludert vanlig compile/run/run-ncb-pure, skyggeheap, native bygg og åtte native kjøringer.

[Attestasjonen](attestations/m2-cli-fixedpoint-2026-10-30/README.md) bevarer sammenlikning, byggeridentitet, rålogger og kilde-/binærhashene. Kontrollen bruker Norscode-eid verktøy, og den negative kontrollen avviser å telle kandidaten sammenliknet med seg selv som neste generasjon.

Dette kvalifiserer et binært fastpunkt for den aktuelle arbeidskopien og macOS ARM64-kjeden. Kald prepare er ikke en komplett kald bootstrap i ren utsjekk; binæremisjonen bruker vanlig, validert import-/cacheflyt. Kildecommit er ikke fryst, andre plattformer og samlet runtime-/CI-/releasekvalifisering gjenstår. Installert stage-0 og prebuilt-hashene er uendret; ingen promotering er utført. M2 som helhet er fortsatt åpen.
