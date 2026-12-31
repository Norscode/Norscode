# M2 – kontrollerte ARM64-closure-kall

2026-10-30: Vanlige `CALL_VALUE`-kall kontrollerer nå null, closure-tagg 8 og lagret aritet før funksjonspekeren leses. Ugyldige verdier gir fangbar `TypeFeil`, og feil argumenttall gir `AritetsFeil`. Negativt argumenttall i NCB avvises under bygg. Grensen på sju brukerargumenter beholdes.

Begge ARM64-planleggerne reserverer unntaksbokføring når `CALL_VALUE` forekommer, også uten eksplisitt `try`, `THROW` eller `ncb_call_fn`. En ufanga feil avslutter dermed med exit 1 og en feilmelding, i stedet for å bruke desimalpayload som funksjonspeker.

Den nye native prøven fant dessuten at en runtimefeil fra et barn kunne hoppe over en aktiv `finally` når en ytre catch i samme ramme ble valgt. ARM64-loweringen legger nå en lokal syntetisk handler over hver cleanup-region. Handleren gjenoppretter riktig ramme, fjernes og kaster videre gjennom den eksisterende cleanup-veien. Ved normal `FINALLY_RUN` fjernes den lokale handleren først. Dette gjelder også runtimefeil utenfor closure-kall.

Prøvene dekker ugyldige null-/heltalls-/bool-/desimal-/tekst-/liste-/kartverdier, feil aritet i begge retninger, gyldig capture før og etter GC, samt finally mellom kall og catch. Den eksisterende native unntaksprøven dekker typede catch, nestet finally, utsett og retur gjennom cleanup, og gir sin forventede exit 42. [Attestasjonen](attestations/m2-closure-guards-2026-10-30/README.md) bevarer resultater, kilder og binæridentiteter.

Videre samme dato er også [closure-metodefeltets aritetskontroll](M2_CLOSURE_METHODS.md) implementert og kvalifisert. Full VM-paritet for standard-/restargumenter, over sju closure-argumenter, alle linker-/OS-veier og M2 som helhet gjenstår. Ingen ny full CLI eller stage-0 er promotert.
