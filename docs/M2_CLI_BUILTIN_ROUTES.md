# M2 – kompilator- og Argon2id-ruter i native CLI

ARM64-emitterens `ncval_gap_rute` kobler nå `builtin.kompiler_fil` til den faktiske `selfhost.kompiler.kompiler_fil` når den finnes i bunten. Reachability-planen tar dermed også med ruten og dens avhengigheter. Kallet må ha to argumenter; feil aritet stopper native-kompileringen. Manglende implementasjon blir fortsatt fail-closed, uten oppdiktet resultat.

Kilde-CLI-en importerer nå den offentlige `std.argon2id`-wrapperen i tillegg til pure-kjernen. ARM64-emitteren hadde allerede en seksargumentsrute til `std.argon2id.hash`, men målet manglet i CLI-bunten. Wrapperen går til `hash_pure`, ikke adapteren som kaller builtin tilbake. Argon2id-algoritmen og dens validering er uendret.

Den nye builtin-fixturen skal kjøres gjennom en native CLI-kandidat. Den krever at kompilator-builtin gir korrekt NCB-entry og funksjon, at ugyldig kilde avvises uten NATIV-GAP, og at Argon2id gir stabil 32-bytes digest, endres med passordet og avviser kort salt uten NATIV-GAP. Dette er en rutekontrakt, ikke en ny kryptografisk sikkerhetsgjennomgang. Den eksisterende RFC 9106-testen kvalifiserer pure-kjernen separat.

Kandidatens strenge rapportport krever fortsatt både null uløste kall og null stubber. `thread_spawn` og `thread_join` er separate runtimeoppgaver og er ikke gjort grønne med en erstatningsstubb eller ved å svekke rapportporten. Ingen stage-0 eller bootstrap-binær promoteres av dette arbeidet.

[Attestasjonen](attestations/m2-cli-builtin-routes-2026-10-30/README.md) viser en fersk kandidat med `uløyste=0 stubba=2`, seks beståtte native CLI-kontroller og tre beståtte kildetester (2/2 ruting/port og 1/1 RFC 9106). Den strenge kandidatbyggeren avslutter fortsatt med exit 3 fordi de to trådstubbene gjenstår.
