# Opprydding av arbeidsmappa

Oppdatert 2026-11-07. Oppryddinga er starta, ikkje ferdig.

Tre usporte, historiske C-byggrestar er flytta frå `build/` til [arkivet](../archive/generated-build-2026-11-07/README.md). Flyttinga omfatta 22 081 679 byte og kontrollerte SHA-256 før originalane vart fjerna. Ho ryddar aktiv flate, men frigjer ikkje diskplass. Ingen ny C-kompilering eller Python-verktøy vart brukt.

Kartlegginga fann om lag 3,1 GB i `build/`, derav 2,6 GB i `build/m2`, og 238 MB i modulcache. Dette er ikkje automatisk overflødige filer: M2-katalogen inneheld den fungerande CLI-kandidaten, eldre kontrollar, kopierte kjeldetre og refererte attestasjonar. Det er fleire hundre eksisterande endringar og slettingar i arbeidsmappa; dei blir ikkje reverserte som del av oppryddinga.

Vidare arbeid er å identifisere kva byggkandidatar som er erstatta, kontrollere referansar og bevis, og deretter fjerne eller arkivere dei konkrete filene. Bootstrap, installert kompilator, pågåande bygg og attestasjonar må vere tilgjengelege fram til erstatningane er verifiserte. Modulcache kan regenererast, men blir ikkje tømd medan kvalifiseringa brukar henne.

Den eksisterande fullreinskaren `tools/cleanup_repo.no` fjernar heile `build/` og `dist/`; han er derfor ikkje køyrd under dette arbeidet. Lettleikaren matchar også namn som startar med `debug_` og `tmp_`, og er ikkje eit bevis for at ei vilkårleg fil er unødvendig. Ingen generell namn-basert sletting er utført.
