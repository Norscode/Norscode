# M2 – stadfesta stopp før shutdown-join

Normal shutdown kontrollerer no at kvart stoppsignal er sendt før nokon join blir forsøkt. Tidlegare vart returverdien frå `os.publish(...,-1)` ignorert, og join av første arbeider kom før stoppsignalet til den andre. Ein avvist publisering kunne dermed føre til venting på ein arbeider som ikkje hadde fått stopp.

Driveren bevarer `shutdown_stop_sent` per arbeider. Etter drenering blir alle manglande signal forsøkte, også om eit tidlegare signal feila eller kasta unntak. Dersom noko signal feilar, kastar shutdown `worker pool: shutdown stop failed` før join og transportfrigjering. Konteksten blir behalden. Neste forsøk sender berre manglande signal. Fullførte joins, state-kvitteringar og transportfrigjering følgjer eksisterande retry-kontrakt.

Det er ikkje ei tvungen stansing av callbacks. Kø og aktive callbacks må framleis drenerast før stoppsignal. Ingen join-timeout eller automatisk callback-avbrot er innført.

`test_worker_pool_stop_publish` injiserer avvist status, tekstunntak og tomt unntak for kvar av to arbeidarar i både heiltalls- og tekstdriveren: tolv tilfelle. Testen krev alle stoppsignal før første join, ingen join/release ved signalfeil, bevart eigarskap og ingen gjentaking av vellykka signal eller joins ved retry. OS-grensa blir bytt berre i test-NCB. Harnessen køyrer denne JSON-fila gjennom ordinær run-ncb-pure med eksplisitt vald VM-modus; fixture-assertions er dei same i begge modusar. Dette er ikkje bevis for ein reell OS-publiseringsfeil.

Scheduler-utvalget omfattar no 24 testar. Testporten har valfri NORSCODE_M2_TEST_TIMEOUT_SECONDS (1–3600, standard 120); manifestet bevarer både denne grensa og ytre tidsgrense. Dette styrer berre kvalifiseringsprøver. Sjå [testbevis](attestations/m2-pool-stop-publish-2026-10-31/README.md). M2 er framleis open.
