# M2: AOT-callback med privat worker-kontekst

2026-10-28. Dette er neste kandidat etter [private worker-heaper](M2_WORKER_CONTEXT.md). Ingen generell native pool er åpnet.

`ncval_compile_worker` kompilerer en vanlig NCB-funksjon og nåbare funksjoner med ordinær funksjonsprolog og NcVal-retur. Prosess-entry, ny prosess-stack og delt globaltabell brukes ikke. Kandidatgrensen krever GC-modus og ett argument; manglende callback, feil aritet, modul-initialisatorer, miljø-overlay og for stor globaltabell avvises. Dette er en avgrenset kompilatorinngang; generell serialisering av argumenter og verdier er ikke implementert.

Den interne emitterkonteksten `macos-worker` velger Darwin-instruksjoner og finner GC-kontrollblokken fra x25, uten en global heapadresse. x25 peker etter samme bool-, småheltall- og null-cache som normal AOT-entry. Worker-trampolinen bygger denne cachen, private globale slots, handler-/cleanup-region og GC-kontrollfelt i en privat arena. Ingen modulglobal heapbase overstyres. Normal macOS-/Linux-GC beholder bytekontrakten sin.

`tools/fixtures/m2_worker_callback.no` er vanlig Norscode-kilde som bygges til NCB JSON og deretter AOT. Identiske kopier av callback-imaget brukes i begge worker-kandidatene; én delt kodeadresse er ikke prøvd her. Funksjonen mottar forskjellige heltall, allokerer lister og heltall utenfor cachen, kaller en hjelpefunksjon og GC i en 512-runders løkke. Den kaster en liste gjennom `endeleg`, fanger den og muterer returverdien i `utsett`, med ytterligere GC under cleanup.

Trampolinen krever den beregnede listeverdien, inkludert mutasjonen fra defer, minst 512 GC-kjøringer og balanserte handler-/cleanup-stakker. Før avmapping tømmes kontekstregionen, registerrøttene fjernes og GC må finne null levende allokeringer. To OS-arbeidere startes bak en release/acquire-sperre og joines i åtte livsløp. Returverdier kontrolleres inne i workerens livsløp; NcVal-pekerne sendes ikke til innsenderen.

```text
NORSCODE_GC_ALLOC=1 NORSCODE_VM_FAST=1 ./bin/nc run tools/m2_worker_callback_probe.no
NC_TEST_ALL=1 NC_TEST_QUALIFY=1 NC_SLOW_TESTS=1 SLOW_TEST_TIMEOUT=600 ./bin/nc test tests/test_arm64_worker_callback.no
```

Proben lagrer JSON, manifester, kilde-/kandidathasher, stdout og stderr under `build/m2/worker-callback-*`. En separat feilinjeksjon returnerer en int-boks i stedet for liste og må avvises med exit 188 og diagnostikk, uten suksessutskrift. Kompilatorgrensene prøves også med manglende callback, feil aritet og modul-init.

Testen er i slow-lanen fordi kildekompilering og native bildebygg inngår. Emitterverktøyet bruker VM-fast-modus; dette slår ikke av GC i native workerne. Tidlige bygg med fullt VM-skyggeheap-bokhold ble avbrutt før native kjøring; dette er ikke et bestått ytelsesbevis for den modusen. Den begrensede DATA-adresseringen i pthread-proben er utvidet for større callback-bilder; små primitive kandidater beholder sine bytes. Worker-bilder leses som en strøm for å unngå kvadratisk listeindeksering i hosted verktøy.

Kjøringsbevis bevares i [attestasjonen](attestations/m2-worker-callback-2026-10-28/README.md).

Gjenstående: generell funksjonsverdi-/closure-dispatch, modul-init-policy, argument-/resultatoverføring mellom heapene, uncaught exceptions til innsender, cancellation-races, køer og kontrollert pool-shutdown. En slik pool må ha en eksplisitt kontrakt for mutable verdier og deling. Denne kandidaten beviser ikke samtidig mutasjon av samme NcVal eller en delt GC-heap. Linux/Windows, langtidstester og generell `std.tråd`-dispatch gjenstår. Stage-0 er ikke promotert; M2 er fortsatt åpen.
