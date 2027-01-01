# Publisering av runtime-payloadar

Materialisering kompilerer og normaliserer no i eit nytt stagingområde ved sida av målfila. Feil under kompilering, normalisering, validering eller den avsluttande kjeldehash-kontrollen lar den førre publiserte payloaden og markøren liggje. Normal opprydding fjernar berre byggaren sitt stagingområde.

Etter validering blir ein ferdig markør skriven privat. Payloaden blir erstatta med filesystem-ABI-en sin atomiske file_replace (rename), deretter markøren. Staging og mål har same forelder og filsystem. Den eksisterande copy/delete-flyttinga blir ikkje brukt til publisering.

Dei to rename-operasjonane er **ikkje ein felles transaksjon**. Eit avbrot mellom dei kan gi ny komplett payload og gammal markør. Alle forbrukarvurderingar krev derfor både ein markør og samsvarande payload-hash, også med `NORSCODE_PAYLOADS_TRUST=1`. Trust hoppar berre over samanlikning med den lokale kjeldelukkinga. Umerkte eldre payloadar må genererast på nytt. CI-artefaktlista inneheld allereie begge .srchash-filene.

Rollevalidering og digest bruker same fangede tekstverdi. Hashen blir ikkje henta ved å opne den delte filstien ein gong til; det kunne gitt bytes frå ein annan generasjon. Normal lesing av ei publisert fil kan dermed sjå den førre eller neste komplette versjonen. Eit par som ikkje stemmer, blir avvist og krev ny generering. Kontrollen låser ikkje filstien fram til ein seinare konsument opnar han.

Kjeldehash blir kontrollert på nytt etter kompilering/normalisering. Ei vedvarande endring i den deklarerte kjeldelukkinga stoppar publisering. Dette er ikkje kontinuerleg kjeldeovervaking; ei endring som blir gjort og reversert mellom sjekkpunkta blir ikkje oppdaga.

Dette er prosess- og samtidigheitsvern på den kvalifiserte macOS-verten. Pakken hevder ikkje fsync av katalogar, fysisk straumbrotsdurabilitet, låsing av alle lesarar, Windows-/Linux-kvalifisering eller vern mot uvedkommande som endrar publiserte filer på staden. Avbrot kan etterlate private stagingområde. Hashing av store fangede tekstverdiar har ein målbar kostnad som framleis må ned.

[Kontrollar og bevis](attestations/m2-payload-publication-2026-10-31/README.md).
