# M2 – avvis stubbar før pool-binæren blir skriven

Pool-generatoren krev no både null uløyste kall og null stubbar i den samla rapporten frå worker- og koordinator-emisjonen. Ein feil gir eksplisitt avvisningsmelding og exit 1 før Mach-O-skriving. Rapportinnstillinga blir framleis gjenoppretta ved retur/unntak. Gyldige program får uendra maskinkode.

Tidlegare returnerte `ncval_rapport_skriv()` berre talet på uløyste kall, medan stubbar vart talde separat. Pool-byggeren kontrollerte berre returverdien. Eit program med `uløyste=0 stubba=1` kunne difor bli skrive, sjølv om den seinare native-porten avviste rapporten. Rettelsen kontrollerer også den faktiske stubblista.

To negative fixture-ar plasserer `native_fs_chmod/2` kvar sin stad: i ein arbeidar og i koordinatoren. Dei er berre byggprøver og blir aldri køyrde. Native-portane `pool-stub-worker` og `pool-stub-owner` krev ferdig byggprosess med exit 1, nøyaktig éin rapport med éin kjend stubb, eksplisitt avvisningsmelding og fråvær av outputbinær. Timeout, krasj, manglande/dobbel rapport, anna feil eller ein skriven binær blir avvist. Ingen kandidat blir køyrd dersom eit negativt bygg feilaktig lykkast.

`tests/test_m2_pool_stub_gate.no` kontrollerer klassifiseringa og inngår i scheduler-porten, no 19 kjeldeprøver. Portane veljast med `NORSCODE_M2_NATIVE_AREA=pool-stub-worker` eller `pool-stub-owner` og eksplisitt CLI-kandidat. Koden er avgrensa til dagens macOS ARM64-pool.

Sjå [før/etter-bevis og rålogger](attestations/m2-pool-strict-build-2026-10-31/README.md). Dette lukkar ikkje andre M2-krav eller kvalifiserer andre plattformer.
