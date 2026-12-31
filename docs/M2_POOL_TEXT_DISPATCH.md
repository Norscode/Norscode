# M2 – flere AOT-callbacker i tekstpoolen

Tekstdriveren støtter nå 1–8 eksplisitt registrerte callbacker. Én callback beholder den tidligere NCWB v3-grensen. Med 2–8 callbacker velger state en ordinal fra det validerte registeret per oppgave, og arbeideren kaller et direkte AOT-bundet mål. Dette introduserer ingen runtime-eval, funksjonspeker eller vilkårlig navneoppslag på arbeideren. Den ordinære `std.tråd`/`builtin.thread_pool`-adapteren er fortsatt åpen.

## Valg uten mindre pakkekapasitet

I dispatch-varianten er NCWB-request-status `1 + selector*256`, med selector 1–8. Magic, versjon, byteantall, stride og NCPV-payload er uendret. Rådekoderen krever nøyaktig denne formen og avviser null, selector over åtte og andre statusbiter. De fulle 65 536 payload-bytene er fortsatt tilgjengelige.

Selectoren blir første element i en ny privat arbeiderliste, fulgt av NCPV-bytene. Den kompilerte Norscode-malen fjerner dette private prefikset og dekoder ordboken. Intern registerkontekst nullstilles før callbacken kalles; ordinalen blir ikke en envp-/closure-kontekst. Resultat- og feilpakker bruker fortsatt status 1/2 og den eksisterende NCPV-koderen, med publisering etter zero-live/unmap.

`program_dispatch_bytes` krever en egen `norscode-worker-byte-dispatch-v1`-markør; den gamle `program_bytes` krever fortsatt `norscode-worker-byte-catch-v1`. Malene kan ikke blandes ved et tilfeldig valg av inngang. Den lukkede byggeren må også velge samsvarende registerlengde og transportvariant. Driveren velger dispatch-header når registeret har mer enn én callback.

## Eksakt AOT-register

Den eksisterende `worker_dispatch_binding.bind` brukes også for tekst: hvert av åtte reserverte kallmål i den nye malen må forekomme nøyaktig én gang, ha ett argument og retargeteres til den respektive registrerte funksjonen. Ikke-registrerte plasser bindes til en eksplisitt feilfunksjon. Ukjente funksjoner, duplikater, feil aritet, reserverte navn og modulinitialisering avvises som før. Original NCB endres ikke.

Byggeren bruker registerordene fra den samme bind-operasjonen når den initialiserer transporten. Driverens konstruktør sammenligner navn og rekkefølge eksakt før OS-start. State oversetter et godkjent callback-navn til ordinal og beholder denne i claimen. Den samme eksisterende task/worker/lease-valideringen avgjør om et fysisk resultat kan leveres; dispatcher-valget endrer ikke cancel, timeout, wait eller release.

## Native utvalg

`m2_pool_text_dispatch.no` registrerer åtte forskjellige callbacker og prøver alle åtte plasser. Normale svar har funksjonens indeks i teksten og kontrolleres bytevis, inkludert bytes etter NUL. Callback 1 kan kaste et tekstunntak, callback 2 kan returnere ugyldig type, og callback 7 kreves for den maksimale argumentpakken på 65 536 bytes. Andre callbacker fortsetter etter feil. Callback 0 og 1 gir normale svar i siste livssyklus, slik at både tidligere running cancel og oppgavefeil etterfølges av vellykket dispatch.

Den snudde registerrekkefølgen må avvises før første OS-start. Kandidaten beholder tre pool-livssykluser, 27 mottatte oppgaver, 19 fysisk utførte, åtte queued cancellations, seks faktiske joins, null startflagg/aktiv owner-lease og siste owner-generasjon tre. Queued/running cancel, deadline før validert fullføring, wait-timeout, gamle handles og payload-release kontrolleres som i den opprinnelige tekstkandidaten.

Kildetesten prøver også alle åtte malplasser, ugyldig request/selector og avvisning av feil ABI-markør. Én-callback-tekstpoolen og heltallsdriveren kjøres separat som regresjoner. Flere plattformer, ordinær pool-ABI/byggintegrasjon, delte bruker-atomics, scope/capabilities, parkering og den bredere OS-feilmatrisen gjenstår. Ingen M2-godkjenning hevdes.

[Attestasjonen](attestations/m2-pool-text-dispatch-2026-10-29/README.md) viser 3/3 tester uten hopp og en påfølgende 1/1-gjentakelse av oppdatert dispatch-grense. Siste dispatch-kandidat, én-callback-kandidaten og fire heltallskandidater består. Feature-check og kilde-/kandidathasher er kontrollert; stage-0 er uendret.
