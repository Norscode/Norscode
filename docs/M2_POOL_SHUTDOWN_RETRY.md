# M2 – nytt shutdown-forsøk etter transportfeil

Pool-driveren bevarer no framdrift gjennom drenering, OS-join, state-kvittering og frigivelse av transporten. Kvart vellykka steg blir registrert separat. Eit nytt eksplisitt shutdown-forsøk hoppar over fullførte joins og kvitteringar; det drenerer ikkje køen på nytt etter at stopping har starta. `pump` gir då null framdrift.

Driveren blir først merkt `closed` når transportfrigivelsen faktisk har lykkast. `destroy` avviser før dette, sjølv om state-modellen har registrert begge arbeidarane som stoppa. Dette hindrar at ein feil ved frigivelse blir skjult av idempotent shutdown, eller at eigarhandtaket blir øydelagt før transporten er frigitt. Tekstdriveren brukar same framdrift og hoppar over sin eigen pump ved nytt forsøk.

Før rettelsen kunne nytt forsøk etter delvis join gå gjennom `pump` mot ein stoppa arbeidar eller prøve å joine same tråd på nytt. Ved feil frå `release` var driveren alt merkt lukka og neste kall rapporterte suksess utan å prøve frigivelsen igjen.

`tests/test_worker_pool_shutdown_retry.no` kompilerer ein fixture og bind berre OS-grensefunksjonane til feilinjeksjon i testens NCB. Produksjonsfunksjonane frå begge driverar køyrer uendra. Fire kombinasjonar dekkjer join-feil på kvar av dei to arbeidarane i heiltalls-/tekstdriveren, deretter release-feil og vellykka nytt forsøk. Prøva avviser gjenteken vellykka join, for tidleg destroy og for tidleg `closed`, og kontrollerer idempotens etter fullført shutdown. Ingen ny mock-/fallback-veg er lagt til produksjonsdriveren.

Same bunde NCB er køyrd som native-kode. Ei separat ekte OS-pool-/GC-prøve kontrollerer normal drift etter produksjonsendringa. Dette er ikkje feilinjeksjon i sjølve pthread_join, tvungen callback-stans eller støtte for fleire koordinatorar. Startup-cleanup og øvrige M2-sluttkrav er heller ikkje lukka av denne prøva.

Sjå [attestasjon og før/etter-bevis](attestations/m2-pool-shutdown-retry-2026-10-31/README.md). Ny kontrakt inngår i scheduler-porten, no 20 testar.
