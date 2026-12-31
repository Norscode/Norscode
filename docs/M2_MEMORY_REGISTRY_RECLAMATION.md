# M2 – gjenvinning av objektmetadata

Oppdatert 2026-11-06. `std/runtime_memory.no` fjernar no metadata for døde objekt etter fysisk opprydding i både minor og major sweep. Historikken `freed_ids`, som ikkje har lesarar, blir ikkje lenger utvida. Objekt-ID-ar blir framleis aldri gjenbrukte; offentlege teljarar og levande objekt har same kontrakt.

Tidlegare blei ti registerfelt per dødt objekt og ein stadig lengre tekst med frigjevne ID-ar liggjande etter samling. Berre sletting av felta var ikkje tilstrekkeleg: den bevarte TLS-inputen nådde framleis 900 s-grensa. Med begge endringane fullfører same input på 705369 ms, med korrekt TLS-markør, tom stderr og målt RSS-topp 105283584 byte. Dette er eit avgrensa før/etter-bevis, ikkje ei full runtimegodkjenning.

Den nye porten `tools/m2_memory_registry_gate.no` byggjer faktisk NCB JSON og native-fixture med eksplisitt kvalifisert generator, 128 MiB GC-heap og 120 s grense. Han krev eksakt resultat for 200000 allokeringar, 200000 frigjeringar og null levande objekt, tom stderr, stabile kjeldehashar og bevart prosessresultat. Begge produksjonskøyringane består. Porten er med i fullføringskjøraren, og port/fixture er med i runtimeportens minnesnapshot.

Ein separat kontroll av gammal kode stoppa på **timeout 124 etter 120006 ms**; retta kode fullførte på 17454 ms med same grense. Kontrollkjøraren hadde venta OOM 199 for gammal kode og avviste difor samla kontrollresultat. Den avvisinga skal bevarast; ho er ikkje eit OOM-bevis.

Seks eksisterande minne-/GC-/VM-rotprøver består utan hopp, og feature-check består. Ny ordinær CLI-kandidat og heile native-/kildematrisa blir kvalifiserte etter endringa. Eldre 65/65- og 123/123-resultat gjeld den tidlegare kandidaten og erstattar ikkje denne køyringa. M2 er open; ingen seed er promotert.

Råbevis ligg under `build/m2/autonomous-2026-11-05/`, særleg `registry-churn-control.log`, `runtime-memory-reclaim-v2-api-v2.log`, `tls-metadata-reclaim-v2-replay.log`, `memory-registry-production-gate-v2.log` og `registry-completion.log`. TLS-prosessresultatet ligg i `build/m2/metadata-reclaim-v2-cli/tls-replay.process.json`. Den nye portens godkjende resultat ligg i `build/m2/memory-registry-0431d4fe684183ee27861a03/verdict.json`.
