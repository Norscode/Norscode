# M2 – uavhengig framdrift i pool-pump

Begge driveres pump forsøker nå hver arbeider separat i både fullførings- og dispatch-fasen. Den første feilmeldingen bevares og rapporteres etter forsøkene. En skrive-, publiserings- eller lesefeil hos én arbeider skal ikke hindre den andre i å sende oppgaver eller behandle ferdige resultater.

Claim, staging-plan og ubekreftet publisering følger eksisterende retry-kontrakter. Den feilende arbeideren får ikke ny claim i dispatch-fasen når den fortsatt eier en oppgave. Bekreftet sending og behandlet fullføring gjentas ikke. Tomme unntak normaliseres til `worker pool: pump failed`, slik at feil ikke forveksles med en vellykket pump.

Et pump-kall kan derfor gjøre framdrift selv om det kaster etterpå. Kalleren må bruke oppgave-/poolstatus ved videre behandling; et unntak betyr ikke at all framdrift er rullet tilbake. Dette er ikke samtidig koordinatorutføring eller tvungen callback-stans.

`test_worker_pool_pump_progress` dekker 36 tilfeller: to drivere, feil hos hver arbeider, put/publish/get og tre feilvarianter. To feil injiseres per tilfelle. Den friske oppgaven skal være publisert, fullført med korrekt verdi og kunne frigjøres mens den andre fortsatt feiler. Etter retry skal begge være fullført nøyaktig én gang, med én bekreftet sending per arbeider. Mock-transporten leverer faktiske NCWV-/NCPV-pakker til produksjonens dekoding og state-fullføring.

Scheduler-utvalget har nå 27 tester. Se [testbevis](attestations/m2-pool-pump-progress-2026-10-31/README.md). M2 er fortsatt åpen: feilinjeksjonen modellerer transportgrensen og beviser ikke fysisk OS-feil, samtidig koordinatorbruk, tvungen callback-stans eller generell OOM-/plattformparitet.
