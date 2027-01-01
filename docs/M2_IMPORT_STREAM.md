# M2 – strømmende Mach-O med OS-importer

Neste del av native `thread_spawn`/`thread_join` på macOS krever at den ordinære CLI-byggeveien kan bruke pthread-importer. Den tidligere importemitteren krevde én samlet kodeliste. CLI-emitteren produserer allerede fragmenter for å unngå en ekstra stor kopi av kodebildet.

`macho_arm64_imports.skriv_program_delar(sti, delar, kode_lengd, importar)` skriver nå importbildet direkte fra fragmentene. Den eksisterende `skriv_program` delegerer til samme rute med ett fragment. Layoutbygging er skilt fra signaturberegning i `bygg_hode_hale`; den eldre `bygg_delar` beholder sitt returformat og brukes som referanse.

`macho_arm64_emitter.skriv_program_layout` er en felles intern sidestream for normal layout og importlayout. Den bruker konstruktørens header/hale, summerer fragmentlengdene før første filskriving, fyller én gjenbrukt 4096-bytes sidebuffer, beregner signaturhashene og skriver signaturen til slutt. Den beholder referanser til fragmentene, men oppretter ingen samlet kopi av kodepayloaden. Signaturmetadata vokser fortsatt med antall sider; dette er ikke en måling av total minnetopp.

Tomfragmenter og fragmentgrenser midt i instruksjoner eller signatursider støttes. Feil total lengde avvises før en eksisterende utfil endres. Importlisten, DATA-layouten, signaturalgoritmen og OS-allowlisten er uendret. Ingen vilkårlig dylib eller dlsym er åpnet.

[Attestasjonen](attestations/m2-import-stream-2026-10-30/README.md) viser 3/3 tester uten hopp, grønn strict-/feature-check, byteidentitet med den eksisterende bildesamlingen og tre native kjøringer med forventet exit 42. En fragmentert pthread-prøve kjører åtte livsløp med to ekte OS-tråder. En ekstra fil inneholder over 1 MiB kode via gjenbrukte fragmenter.

Dette kvalifiserer import-/skrivesteget. Den ordinære CLI-emitteren velger ennå ikke pthread-layout automatisk, og `thread_spawn`/`thread_join` er ennå ikke koblet til en ny native backend. De to stubbene og M2-porten er fortsatt åpne. Ingen CLI-kandidat er bygd på nytt eller promotert i dette steget.
