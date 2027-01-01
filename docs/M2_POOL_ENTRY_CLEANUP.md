# M2 – opprydding skal forsøke uavhengige ressursar

Programinngangens `cleanup` stoppar ikkje lenger ved første avviste shutdown eller release. Han bevarer den første feilen, forsøker dei andre pool-postane og dei andre resultata frå lukka poolar, og forsøker deretter eventuell ventande oppstartsopprydding.

Oppgåver frå ein pool som ikkje er ferdig stengd blir framleis eigde av poolen. Dei blir ikkje frigjevne etter ein mislukka shutdown. Shared atomics blir ikkje nullstilte og adapteren blir ikkje kopla frå dersom noko cleanup-steg feila. Eit nytt eksplisitt cleanup-forsøk brukar oppdatert kontekst og gjentek ikkje resultat som allereie er frigjevne. Tomme unntaksmeldingar får ei ikkje-tom reservemelding, slik at feilen ikkje blir forveksla med vellykka opprydding.

`tests/test_worker_pool_entry_cleanup.no` køyrer den faktiske cleanup-funksjonen med testbinding berre for adapter-request, ventande cleanup, atomic-reset og install. Seks tilfelle kombinerer feilstatus, tekstunntak eller tomt unntak med anten ein aktiv pool eller ventande oppstartsopprydding, saman med resultat frå tidlegare lukka poolar. Testen krev at uavhengige resultat blir frigjevne, at aktivt oppgåveeigarskap blir bevart, og at reset/install ventar til eit nytt forsøk fullfører resten.

Same fixture køyrer som native-kode. Ho simulerer grensene og er ikkje bevis for reelle pthread-feil. Ei separat ekte OS-pool-/GC-prøve og eit program som kastar ved inngangen kontrollerer vanlege native-køyrebanar. Sjå [attestasjonen](attestations/m2-pool-entry-cleanup-2026-10-31/README.md).

Ny kontrakt inngår i scheduler-porten, no 22 testar. M2 er framleis open; samtidig opprydding frå fleire koordinatorar, tvungen callback-stans og andre plattformer er ikkje kvalifiserte her.
