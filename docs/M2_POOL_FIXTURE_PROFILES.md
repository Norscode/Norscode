# Pool-fixturer: separate vert og gjest

De to pool-prøvene for oppstartsrecovery og shutdown-retry forbereder et NCB-program, bytter OS-driveren med eksisterende mocks og kjører programmet i kilde-VM-en. I den tidligere shadow-kjøringen ble også VM-verten bokført som testobjekt. Startup-recovery traff 900 s testgrense, og scheduler-området traff 30 min ytre grense. Det avviste løpet er bevart.

`tools/m2_pool_fixture_host.no` utfører samme forberedelse med vertens fast-modus låst ved inngang. Før den nye fixture-VM-en opprettes, settes den opprinnelig forespurte gjestemodusen. Etter kjøringen kreves riktig faktisk VM-modus og positive GC-safepoints i shadow; fast krever null. Testwrapperen kontrollerer kvitteringen, fixturehash, suksessmarkør, exit og stderr. Alle originale fixtureasserts, mock-byttinger og startup-binding er beholdt.

| Fixture | Shadow etter vertsskillet | Faktiske GC-safepoints | Fast |
| --- | --- | --- | --- |
| startup-recovery | 14769 ms | 2864 | 7993 ms, 0 safepoints |
| shutdown-retry | 13355 ms | 2950 | 8012 ms, 0 safepoints |

De faktiske bundne NCB-programmene fra det gamle løpet og begge nye profiler er byteidentiske: startup SHA-256 `74134b30ede4dd2c948a722c2c4a97f26ae18af70745ef519ad856ff905137aa`, shutdown `d8ede340c02d11c37555110631a6fc3a8a203708120ea749353a7ee707c46272`. Dette er ikke en timeoutøkning eller en fixture som kjører uten forespurt bokføring. Den generelle kostnaden ved bokført VM-i-VM endres ikke av denne testvert-rettingen.

Ordinær testløper består 2/2 shadow og 5/5 fast inkludert tre controllerregresjoner, uten hopp. Feature-check består. Scheduler-snapshotet deklarerer begge hjelpere og begge dynamisk kompilerte fixturekilder. Ny samlet 123-shadow/123-fast kjøres sekvensielt; denne avgrensede rettingen er ikke et nytt fullresultat eller M2-lukking.

[Råbevis og før-kontroll](attestations/m2-autonomous-completion-2026-11-05/pool-host-guest-split/), [avvist fullrunde](attestations/m2-autonomous-completion-2026-11-05/managed-shadow-rejected/README.md).
