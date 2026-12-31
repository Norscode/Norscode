# M2 – aritet for closure-metodefelt

2026-10-30: ARM64-metodekall til closure-felt kontrollerer nå lagret aritet før funksjonsadressen og capture-kartet brukes. Argumenttallet gjelder brukerargumenter; mottakeren sendes ikke som et ekstra argument til feltets closure. Feil aritet gir fangbar `AritetsFeil`. Manglende felt eller feil felttype følger fortsatt `MetodeFeil`.

Både ordinær og batch-planlegging reserverer unntaksbokføring når `kall_metode` forekommer, også uten try, THROW eller CALL_VALUE. Dette hindrer at et ellers enkelt metodeprogram mangler feilmaskineriet.

Native prøver dekker null, ett og sju brukerargumenter, for få og for mange argumenter med typet catch, ugyldige null-/desimal-/kart-/listefelt, gyldig capture etter GC og feil gjennom finally. Et eget program uten eksplisitt unntakshåndtering avslutter med forventet exit 1 og AritetsFeil. [Attestasjonen](attestations/m2-closure-methods-2026-10-30/README.md) bevarer råresultater og identiteter.

Grensen på sju closure-argumenter beholdes. [Standard-/restparametere for closure-felt](M2_LAMBDA_SIGNATURES.md) er senere samme dato implementert og kvalifisert gjennom kildefronten. Strukturmetodenes fulle kallkontrakt, alle linker-/plattformveier og øvrig M2 gjenstår. Ingen ny full CLI eller stage-0 er promotert.
