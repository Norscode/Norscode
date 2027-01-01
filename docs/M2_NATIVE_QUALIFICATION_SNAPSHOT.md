# Samlet native-kvalifisering med kildesnapshot

`tools/m2_native_gate.no` registrerer nå snapshot før og etter hele det valgte kontraktsettet. Snapshotet omfatter de eksplisitte runtime-/byggeierne og statisk `bruk`-lukking for disse og valgte testfiler, samt stage-0, valgt CLI, generatorens manifest og binær. En uløst import avviser kjøringen. Manglende hash, tomt snapshot eller endret innhold gir avvist sluttresultat selv om enkeltkontraktene er grønne.

Snapshotet er ikke kontinuerlig overvåking, en Git-revisjon eller et fullstendig bilde av alle dynamiske filoppslag. Endring etterfulgt av gjenoppretting mellom sjekkpunktene kan unngå oppdagelse. Genererte worker-/eierfiler er knyttet til kildeeierne og rå bygglogger, men blir ikke funnet gjennom `bruk` alene. Kildene skal holdes uendret under sluttkjøringen.

Pool-utvidelsen inkluderer nå den kjente dynamiske runtime-importøren eksplisitt og krever bevarte bruker-/runtime-NCB-input i nye pool-bevis. Se [pool-kontrakten](M2_POOL_BUILD_PROVENANCE.md). Dette endrer ikke omfanget til den historiske full64-attestasjonen; den beholder sitt opprinnelige 235-filssnapshot.

Valgt generator-manifest sendes nå eksplisitt til byggbarna. Byggmiljøet maskerer arvet NORSCODE_CMD/FILE; source-fronten setter riktig run-kommando eksplisitt. Dette hindrer at en orkestrators kommando overstyrer argv på kandidater som ligger utenfor bin/nc.

`tools/m2_native_summary.no` leser en eksplisitt absolutt `NC_NATIVE_EVIDENCE`-mappe. Den krever hver forventede kontrakt nøyaktig én gang, riktige kolonner, samsvarende prosesstatus/exit, konsistent sluttverdict og like før/etter-snapshot. En tom, avkortet eller duplisert tabell kan ikke bli godkjent bare fordi verdict.json sier accepted=true. For en komplett tabell kreves dessuten alle fire rålogger per kontrakt; en manglende logg avviser resultatet. Summary skriver bare summary.json; rå verdict og logger beholdes.

Kontrollene skiller forventet negativt utfall fra feil: de to pool-stubbene skal avvises ved bygg uten binær, og de to eksplisitte GC-OOM-kontraktene skal ha korrekt exit 199 og tekst. Den ordinære portens eksakte rapport-/utdatakrav gjelder fortsatt.

[Samlet kjøring og råbevis](attestations/m2-native-full64-2026-10-31/README.md).
