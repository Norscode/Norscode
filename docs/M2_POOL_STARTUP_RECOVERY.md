# M2 – bevart opprydding etter delvis oppstart

Når oppstart feilar, sender driveren no stopp til alle arbeidarar som faktisk vart starta før han prøver join. Han forsøker dei andre sjølv om éin join feilar. Vellykka stopp/join blir registrerte, og transporten blir ikkje frigitt før alle starta arbeidarar er joina. State-kvittering, transportfrigivelse og state-destroy kan deretter fullførast utan å gjenta eit fullført steg.

Dersom oppryddinga lykkast med ein gong, blir den opphavlege oppstartsfeilen kasta som før. Dersom oppryddinga feilar, kastar lågnivådriveren ein intern record med `kind=worker-pool-startup-recovery`, feilmelding, opphavleg årsak og `recovery`-kontekst. Ein lågnivåklient kan fullføre med `recover_startup(record["recovery"])`.

Pool-adapteren bevarer konteksten privat og returnerer vanleg ABI-feil utan recovery-recorden. Neste create må først fullføre gammal opprydding; feilar dette, blir ingen ny arbeidar starta. Programinngangens opprydding prøver også den bevarte konteksten før delte atomics og adapterinstallasjonen blir nullstilte. Tekstdriveren brukar same gjenopprettingslogikk. Ingen modulglobal registertilstand eller ny produksjonsfallback er innført.

`tests/test_worker_pool_startup_recovery.no` bind OS-grensa til testfunksjonar i sitt eige NCB. Heiltalls-/tekstdriver blir prøvde både med feil ved start av arbeidar 1 og timeout på identiteten etter at begge har starta. Éin join feilar, dei andre blir likevel forsøkte, deretter feilar release éin gong. Nytt forsøk må fullføre utan dobbelt join. Adapterprøva krev bevart privat kontekst, inga ny start før gammal cleanup er ferdig og idempotent cleanup når ingen kontekst står att.

Same feilinjeksjon er køyrd som native-kode, separat frå ekte OS-pool-regresjon. Dette er ikkje bevis for reelle pthread_join-feil eller tvungen stans av ein callback. Sjå [attestasjonen](attestations/m2-pool-startup-recovery-2026-10-31/README.md) for observerte resultat og avgrensingar. Ny kontrakt inngår i scheduler-porten, no 21 testar.

Kontekstbyttegrensa er seinare kvalifisert gjennom faktisk install/current-binding: [ventande recovery hindrar avinstallering og erstatning](M2_POOL_CONTEXT_RETENTION.md).
