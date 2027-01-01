# M2 – automatisk pool-register i kilde-CLI

Kildeimplementasjonen av `bygg-native --target macos-arm64 fil.no ut` undersøker nå programmets NCB før valg av kodegenerator. Når den statisk nåbare kallgrafen fra entry inneholder pool-builtin, velges den Norscode-eide poolbyggeren automatisk. `--pool-callbacks` er fortsatt tilgjengelig for eksplisitt register. Andre mål og eksplisitt `--ncb` er uendret.

`worker_pool_discovery.inspect` følger statiske CALL-kanter fra entry og besøker hver funksjon én gang. Den samler bokstavelige, kvalifiserte tekstkonstanter som matcher funksjoner med ett parameter i de besøkte funksjonene. Kandidatene dedupliseres og sorteres før AOT-registeret lages. Dette er et konservativt register: også et annet bokstavelig funksjonsnavn i en nåbar funksjon kan bli tatt med. Importerte, unådde pool-wrappere utløser ikke poolbygg. En brukerdefinert plain `thread_pool` behandles som en vanlig funksjon.

Registeret må inneholde 1–8 navn. Tomt/for stort register avvises med henvisning til `--pool-callbacks`; det gjøres ingen usikker gjetting på dynamiske navn. Eksplisitt deaktivert GC avvises for automatisk poolbygg. Den eksisterende poolbyggeren kontrollerer fortsatt entry, callback-arity, initializers, register og alle transportgrenser. Dette innfører ikke dynamiske callback-oppslag.

Den installerte stage-0-binæren er ikke promotert og har fortsatt den eldre CLI-en. Den aktuelle kilde-CLI-en kan kjøres gjennom `tools/build_native.no`:

```sh
NC_BUILD_SOURCE=tools/fixtures/m2_native_thread_pool.no \
NC_BUILD_OUTPUT=build/m2/pool-auto-original \
NORSCODE_VM_FAST=1 ./bin/nc run tools/build_native.no
```

Fronten kaller den ordinære seksarguments `nc_bygg_native_cli` uten pool-flagg eller callback-miljøvariabel. `NC_BUILD_TARGET` er valgfri og har macos-arm64 som standard. Dette skal ikke forveksles med at `./bin/nc bygg-native ...` i den gamle stage-0-binæren allerede bruker den nye kilde-CLI-en.

Seed-/CLI-promotering krever egne porter. Standardporten som kaller den gamle binærens bygg-native er fortsatt åpen, sammen med dynamiske callbacks, worker-konfigurasjon, scope/capabilities, parkering/fairness og øvrige M2-krav.

[Attestasjonen](attestations/m2-pool-auto-build-2026-10-29/README.md) viser 3/3 kildetester og to godkjente native-programmer med exit 0/9 fra ordinære byggargumenter. Fire nye filer består strict-/feature-check. De 80 eksisterende CLI-diagnosene registrert der er senere [rettet og kvalifisert separat](M2_CLI_TYPES.md). En separat byggkontroll uten pool ble avbrutt etter at ordinær prebuilt-hashkontroll avviste en gammel codegen-binær; den er ikke registrert som bestått.
