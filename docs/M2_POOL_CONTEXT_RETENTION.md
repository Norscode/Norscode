# M2 – kontekstbyte må bevare ventande opprydding

`worker_pool_adapter.validate_install` avviser no både avinstallering og erstatning når den gamle konteksten har `startup_recovery`. Den eksisterande sperra for aktive/behaldne poolar er uendra. Produksjonsbindinga kallar kontrollen før eigarslotten blir skriven, så avvist installasjon bevarer gammal eigar og recovery-record.

Utan denne kontrollen kunne ein kontekst med tomt `pools`-kart, men uferdig oppstartsopprydding, bli kopla frå. Dette var ein manglande kontroll etter innføringa av startup-recovery.

Den eksisterande startup-prøva brukar no faktisk bunden `install`/`current`. Ho krev at både `install(null)` og installasjon av ein annan gyldig kontekst blir avviste medan recovery står att. Den gamle konteksten og recovery-recorden må framleis vere installerte etter begge forsøka. Etter fullført opprydding må avinstallering lykkast.

Testbindinga er berre i testens NCB. Ho tek vare på den eine fixture-eigde initialiseringsfunksjonen og initialiserer den reserverte eigarslotten eksplisitt til null i VM-prøva. Dette utvidar ikkje produksjonsbindingas støtte for modulinitialisering og endrar ikkje produksjonsbindinga sjølv.

Sjå [før/etter-bevis og kvalifisering](attestations/m2-pool-context-retention-2026-10-31/README.md). M2 står framleis open; prøva er avgrensa til privat eigarskap i éin pool-koordinator og kvalifiserer ikkje samtidige kontekstbyte eller andre plattformer.
