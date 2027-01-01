# M2 – behold klargjort melding ved bufferfeil

Begge pool-drivere lagrer nå den klargjorte meldingen, claimet og sekvensen før første transportskriving. En felles staging-rutine kontrollerer hvert put-kall og bevarer planen ved feilstatus eller unntak. Neste pump skriver hele den upubliserte meldingen på nytt, inkludert nullstilling av fullføringsfelt. Først etter vellykket klargjøring kan meldingen publiseres og fullføring leses.

Retry beholder samme oppgave, lease, sekvens, nyttelast og callback-selector. Den bygger ikke pakken på nytt fra state etter en logisk running-cancel. Delvis innhold blir ikke publisert. Når staging er ferdig, fjernes planen; etterfølgende publish-retry omskriver ikke meldingen. Feil får meldingen `worker pool: dispatch write failed`, også ved tomme unntak.

`test_worker_pool_dispatch_staging` bruker faktisk driver/state med testbinding av OS-grensen og ordinær run-ncb-pure. 36 tilfeller dekker to drivere, to arbeidere, tre skriveområder og feilstatus/tekstunntak/tomt unntak. Hvert tilfelle avviser to skriverunder og kansellerer mellom forsøkene. Prøven krever ingen tidlig publish eller fullføringslesing, samme claim/lease/sekvens og bytekorrekt nyttelast og nullstilte fullføringsfelt etter retry. Modellert fullføring følges av vanlig shutdown/release/destroy.

Native regresjoner kontrollerer normal OS-pool-/GC-last, brukerfeilbanen og flere callback-selectorer. Feilinjeksjonen er fortsatt en modell ved transportgrensen, ikke en fysisk OS-feil. OOM før klargjort melding er lagret, faktisk transportfeil, tvungen callback-stans, samtidige koordinatorer og andre plattformer er ikke kvalifisert her. Scheduler-utvalget har nå 26 tester. Se [testbevis](attestations/m2-pool-dispatch-staging-2026-10-31/README.md). M2 er fortsatt åpen.
