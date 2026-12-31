# M2 – ny frigjøring av lukket, tom pool

En pool kan være ferdig stengt og uten beholdte resultater selv om adapterens siste `destroy` feiler. Adapteren beholder da posten i konteksten. Programoppryddingen må forsøke shutdown-operasjonen også for denne posten: driverens shutdown er idempotent når poolen er lukket, og adapterens `_reap` kan forsøke destroy på nytt.

`worker_pool_entry.cleanup` hopper fortsatt over shutdown for lukkede pooler med beholdte resultater; resultatene frigjøres enkeltvis som før. Den nye grenen gjelder lukkede poster uten resultater. Ved fortsatt feil beholdes posten, uavhengig opprydding fortsetter, og reset/avinstallering avvises av den eksisterende feilkontrollen.

`test_worker_pool_empty_reap` bruker faktisk adapter-request og `_reap`. Bare tekstdriverens shutdown/destroy og reset/install erstattes ved testbinding i NCB. Første destroy avvises etter fullført shutdown; neste programopprydding må forsøke destroy igjen og fjerne posten før reset/install. Dette er injeksjon ved drivergrensen, ikke en reell OS-feil. Scheduler-utvalget omfatter nå 23 tester.

Se [testbevis](attestations/m2-pool-empty-reap-2026-10-31/README.md). M2 er fortsatt åpen.
