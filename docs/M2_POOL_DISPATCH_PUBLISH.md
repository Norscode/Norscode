# M2 – retry etter avvist oppgavepublisering

Begge pool-drivere kontrollerer nå returverdien fra transportens oppgavepublisering. En ferdigskrevet pakke markeres som ventende før publish. Ved feilstatus eller unntak beholder driveren pakken i transportbufferen, samme claim, lease og sekvens. Neste pump forsøker denne publiseringen igjen før fullføring kan leses. Ved bekreftet publisering fjernes ventemarkeringen; senere pump sender ikke oppgaven på nytt.

Feil rapporteres som `worker pool: dispatch publish failed`, også ved tomme unntak. Telleren for framdrift økes først når publiseringen er bekreftet. Felles `flush_dispatch` brukes av heltalls- og tekstdriveren. Pakken omskrives ikke ved denne retry-banen.

Dette beholder eksisterende running-cancel-kontrakt: logisk kansellering opphever ikke det aktive claimet eller den fysiske fullføringen. En allerede klargjort, ventende transportmelding kan fortsatt publiseres og fullføres; state avgjør det kansellerte sluttresultatet. Tvungen callback-stans er ikke innført.

`test_worker_pool_dispatch_publish` bruker ordinær CLI til å kompilere og kjøre testbundet NCB JSON. Tolv tilfeller dekker begge drivere, feil fra hver arbeider og feilstatus, tekstunntak eller tomt unntak. Hvert tilfelle avviser to publiseringer, kansellerer mellom forsøkene og krever uendret lease/sekvens, ingen tidlig fullføringslesing, ingen dobbel dispatch og vellykket state-fullføring/shutdown/release/destroy. Fullføringen modelleres ved OS-grensen; dette er ikke en reell transportfeil.

Feil før pakken er ferdigskrevet, for eksempel i buffer-put, er ikke rettet her. Heller ikke samtidige koordinatorer eller tvungen callback-stans. Scheduler-utvalget har nå 25 tester. Se [testbevis](attestations/m2-pool-dispatch-publish-2026-10-31/README.md). M2 er fortsatt åpen.
