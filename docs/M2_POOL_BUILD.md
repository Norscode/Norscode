# M2 – opt-in native-bygg for poolprogrammer

Dato: 2026-10-29. Mål og vert: macOS ARM64. M2 er fortsatt åpen.

Kildeversjonen av `bygg-native` har en egen `--pool-callbacks`-rute. Den kompilerer et vanlig program med `start()` uten argumenter og et eksplisitt register med 1–8 navngitte AOT-callbacker. Brukerkoden trenger bare den offentlige `std.tråd`-API-en. Adapterinstallasjon, OS-konfigurasjon og programopprydding ligger i runtime-inngangen.

Stage-0 er ikke promotert og kjenner ennå ikke det nye flagget. Med dagens binær kan samme kildeimplementasjon kjøres slik:

```sh
NC_POOL_SOURCE=tools/fixtures/m2_pool_build.no \
NC_POOL_OUTPUT=build/min_pool \
NC_POOL_CALLBACKS=__main__.alpha,__main__.beta \
NORSCODE_VM_FAST=1 ./bin/nc run tools/build_native_pool.no
```

Etter en separat kvalifisert seed-promotering er kilde-CLI-ens syntaks:

```sh
nc bygg-native --target macos-arm64 --pool-callbacks __main__.alpha,__main__.beta program.no ut
```

Flagget er opt-in, krever GC og støtter foreløpig kildefiler. Det kombineres ikke med `--ncb`. Andre mål og eksplisitt deaktivert GC avvises. Poolruten bruker kildeemitteren direkte og faller ikke tilbake til en ordinær kodegenerator ved feil.

[Direkte `builtin.thread_pool`-kall](M2_POOL_BUILTIN.md) i koordinatoren bruker nå samme adapter som `std.tråd`, med handles som kan brukes på tvers av de to API-ene.

## Bygg og programinngang

Kjeden er Norscode hele veien: kilde-CLI → Norscode-kodegenerator → `nc compile` for brukerprogram og en separat runtime-bunt → NCB-binding → egne worker-/koordinatorbilder → Norscode-eid Mach-O/dyld-emisjon. Runtime-bunten tilfører de nødvendige modulene uten å kopiere testfixturer inn i brukerkoden. Ulike definisjoner av samme runtime-funksjon avvises. Modulinitialisatorer og entry-parametere er fortsatt avvist.

Det ordnede callback-registeret bindes både i runtime-inngangen og i OS-transporten. Én callback bruker den eksisterende enkeltcallback-grensen; flere callbacker bruker ordinaldispatch. Begge bruker NCPV-kopierte tekstordbøker og tekstresultater.

Programinngangen installerer adapteren og kaller den opprinnelige `start()`. Ved retur stenger den levende pooler med kansellering av ventende oppgaver, venter på faktisk join og frigir alle beholdte oppgaver og pool-poster. Samme opprydding forsøkes før et ufanga unntak sendes til den kompilerte oppgavegrensen. Normal heltallsretur blir prosessens returkode. Ugyldig retur eller ufanga unntak gir exit 70 og `Norscode pool entry failed` på stderr.

Den ytre maskininngangen kontrollerer null startflagg og frigitt OS-eierskap etter koordinatoren, samt magic, versjon, status, antall og feilkode i svaret. Den frigir den rå mailbox-mappingen før normal retur eller rapportering av en oppgavefeil. Transport-/oppryddingsbrudd gir exit 71 og en egen feilmelding. Inngangen har ingen faste testkrav om retur 42, tre pooler eller seks joins.

## Grenser

Dette er en eksplisitt byggvariant med to arbeidere, privat heap per worker, tekstverdier og pump-drevet fremdrift. Direkte generell `builtin.thread_pool`, delte bruker-atomics, closures/dynamiske kallmål, brukerens scope/capabilities, parkering og andre plattformer gjenstår. Vanlig argv-/miljøinitialisering og generelle modulinitialisatorer er ikke kvalifisert i denne programinngangen. Den opprinnelige native pool-porten er fortsatt nødvendig og skal ikke erstattes med denne prøven.

[Kvalifisering og råbevis](attestations/m2-pool-build-2026-10-29/README.md).
