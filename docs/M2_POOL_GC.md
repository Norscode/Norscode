# M2 – sykliske grafer i private pool-heaper

`tools/fixtures/m2_pool_gc.no` køyrer to pool-livsløp med to OS-arbeidarar. Kvart livsløp har to bølgjer med to oppgåver. Ein release/acquire-sperre krev at begge arbeidarane har starta før dei får halde fram. Resultata må innehalde ulike OS-tråd-ID-ar og korrekt checksum for kvart sitt salt.

Kvar av dei åtte oppgåvene gjennomfører 256 runder med fire closure-røter, sykliske kart, listealiasar, binære bytes og tekst. Ei rot blir skifta kvar runde. Etter allokeringsstøy køyrer oppgåva eksplisitt GC og kontrollerer identitet, førre mutasjon, alias og payload. Kart får ei ny oppføring som blir kontrollert gjennom sjølvreferansen og deretter fjerna. Ulike salt skil data frå kvarandre mellom samtidige oppgåver og nye pool-generasjonar.

Koordinatoren køyrer same grafkontrakt i 32 runder etter at arbeidarane er sleppte laus. Samla last er 2048 eksplisitte worker-collect-kall og 128 koordinator-kall; alle kalla må fullføre før resultatmarkøren. Returnerte resultat blir kontrollerte mot ei separat checksum-berekning etter at oppgåvehandtaka er frigjevne. Poolen blir deretter stengd.

Dette er avgrensa samtidigheits- og GC-kvalifisering på macOS ARM64. Sperra beviser at to arbeidarar er aktive i same bølgje; ho beviser ikkje overlapp ved kvart enkelt GC-kall eller ein bestemt OS-plan. Prøva deler ikkje levande NcVal-peikarar mellom heaper og kvalifiserer ikkje delt heap-GC, tvungen callback-stans, andre mål eller langvarig last.

Kjeldeprøva `tests/test_worker_gc_graphs.no` køyrer kortare semantiske variantar i VM. `tests/test_m2_pool_gc_gate.no` avviser timeout, krasj, feil mål, manglande markør, stderr og uløyste builtins. Begge inngår i scheduler-porten, no 18 kjeldeprøver. Native-porten veljast med `NORSCODE_M2_NATIVE_AREA=pool-gc`.

Sjå [attestasjonen](attestations/m2-pool-gc-2026-10-31/README.md) for observerte resultat og avgrensingar.

Pool-generatoren samlar no ein builtin-rapport over både worker- og koordinator-emisjonen. Range-bygga gjekk tidlegare utanom standarddriverens rapport. Uløyste kall avviser bygget; native-porten krev éin rein rapport utan stubbar. Rapportinnstillinga blir gjenoppretta også ved feil, kontrollert av `tests/test_worker_pool_codegen_report.no`, som òg inngår i scheduler-porten.
