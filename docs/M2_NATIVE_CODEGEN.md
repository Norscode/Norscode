# M2 – kvalifisert native kodegenerator og rask byggvei

2026-10-30: en separat macOS ARM64-kodegenerator består 15/15 kvalifiseringssteg med byteidentisk selvbygg og null emitterstubber. Den bygger en ny full CLI, som bygger neste generasjon med identisk NCB og binær. CLI-en består 7/7 smoke-kontroller og 9/9 loadersteg med 21 ugyldige preflight-varianter. [Attestasjon og rålogger](attestations/m2-codegen-candidate-2026-10-30/README.md).

Den store modulpakken fra forrige arbeidspakke er bygd gjennom den nye CLI-en på **37 885 ms**, inkludert frontend og kodegenerator. Den resulterende binæren på 20 891 929 byte er byteidentisk med den tidligere kvalifiserte binæren. Begge VM-moduser består med eksakte markører og tom stderr. Dette er én konkret ende-til-ende-måling; første gamle bygg traff 600-sekundersgrensen og en senere omkjøring bestod. Ingen generell hastighetsfaktor hevdes.

## Endringene

ARM64-emitteren kjenner nå også `sha256_bytes_hex` som navn på den eksisterende SHA-256-byteemitteren. Begge navn tar en byteliste og gir en 64-tegns hex-digest. Native-prøven kontrollerer tom input og `abc` mot kjente digester, og binære data ved blokkgrenser og 4096 byte mot den rene Norscode-implementasjonen. Dette fjerner den siste stubben i kodegeneratorens egen sidesignering.

Vertsbunten importerer de faktiske Norscode-eierne for filsystemprimitivene. Kvalifiseringen skriver først et manifest etter selvbygg og fire native-prøver: finally, lambdasignaturer, closure-vern og SHA-bytealiaset. Første og andre kandidat ble korrekt avvist med henholdsvis sju og én stubber; de er bevart separat.

`NORSCODE_CODEGEN_MANIFEST` velger kandidaten eksplisitt i dagens kilde-CLI og den nye native CLI-en. Valideringen krever riktig mål/vert, schema, kvalifiseringsscope, binærhash og hasher for både kodegeneratoren og hele vertsbuntens importlukning. Et ugyldig valg feiler uten tolket reservebygg. Manifestet er et lokalt proveniensformat for en eksplisitt valgt kandidat, ikke et signert tillitslager.

Prebuilt-ruten videresender nå også `NC_BUILTIN_REPORT` og `NC_BUILTIN_KVITLISTE` til kodegeneratorprosessen. Dermed beholdes den strenge rapportporten i den raske ruten.

## Bruk den kvalifiserte veien

```sh
NORSCODE_CODEGEN_MANIFEST="$PWD/build/m2/codegen-candidate-c66c8131d280c6f967cf0536/qualified.json" \
  build/m2/cli-candidate-f3e6e2f6854f2030b58352f0/nc \
  bygg-native --target macos-arm64 tools/fixtures/m2_codegen_sha.no build/m2/sha-demo
```

Kandidaten `codegen` har SHA-256 `9f439e47f3cc115c9b850e9673e4935f917cd78a57b6e1ab1e21ef3b25587bcb`. Den nyeste CLI-en har SHA-256 `3f7a657ae7d4c9b3e0f2c665b609e5a4013abda2085ff9aa4b56fe27da0e87a2`. CLI-generasjonene `af3ea97f257e7dbea1068dbd` og `f3e6e2f6854f2030b58352f0` er byteidentiske; smoke-/loader-/byggprøvene er kjørt med den første.

Installert `./bin/nc` er ikke erstattet og får ikke denne nye valgmekanismen automatisk. Et forsøk gjennom den tolkede kilde-CLI-fronten traff 300-sekundersgrensen; den godkjente raske ruten bruker den nye native CLI-en. Endringer i kodegeneratorens eller vertsbuntens kilder krever ny kvalifisering. Ingen eksisterende bootstrap-binær eller hashpin er endret.

Linux x86-64-bootstrapens eksisterende srchash-port er fortsatt rød. Ingen samlet plattform-/CI-/releaseport eller ren kald bootstrap er kvalifisert her. M2 er fortsatt åpen; stage-0 er uendret.
