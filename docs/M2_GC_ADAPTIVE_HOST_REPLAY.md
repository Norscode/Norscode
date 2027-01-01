# M2 – original GC-prøve via dagens testløper

`tools/m2_gc_adaptive_host_replay.no` bruker testløperens egne funksjoner for miljø, capabilities, prosessgrenser og hybridkompilering av `tests/test_runtime_gc_adaptive.no`. Den kjører den uendrede prøvens NCB både via `selfhost/tooling/ncb_host_run_entry.no` og direkte `run-ncb-pure`. Input endres ikke mellom rutene.

Hvert løp gjør 32 runder med én host- og én direkte kjøring: 64 prosesser, uten automatiske retries. To samtidige løp gir 128 kjøringer. Begge rutene bruker bokføringsmodus, hosted av og 120 sekunders tidsgrense. Minnegrensen følger testløperens NC_TEST_MEMORY_BYTES-regel; kvalifiseringen bruker 8 GiB og 128 filbeskrivelser.

Eksklusiv bevismappe beholder input-NCB, compile-output, stdout/stderr for hver prosess, exitkode og tidsstempler. Manifestet lagrer input-/stage-0-/kildehash og en eksplisitt liste over kjøreparametere. Hele miljøet logges ikke. En eneste feil gjør porten rød, selv om senere forsøk består. Den opprinnelige testen har ingen positiv markør; derfor brukes dens vanlige exitkontrakt, med tilleggskrav om tom stderr.

Dette er dagens compile-/host-bane, ikke en identisk historisk replay: den gamle adaptive feilen har ingen bevart NCB i de undersøkte diagnostikkmanifestene. Grønn kontroll forklarer ikke den gamle feilen og lukker ikke avviket eller M2. Se [testbevis](attestations/m2-gc-adaptive-host-replay-2026-10-31/README.md).
