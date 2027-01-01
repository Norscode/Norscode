# M2 – tekstpakker i den gjenbrukbare OS-kødriveren

Oppfølging 2026-10-30: [full kø ved worker-shutdown](M2_WORKER_SHUTDOWN.md) har et eget ferskt bevis for 24 plasser, drenering før venting og cancel-pending. Historiske tall nedenfor gjelder tidligere kildeversjoner.

`std/runtime/worker_pool_text_driver.no` kobler NCPV-tekstordbøker og tekstresultater til kødriverens eksisterende claim/lease-livssyklus. To ekte OS-arbeidere gjenbrukes med NCWB v3-pakker og ny privat heap per oppgave. Driveren har nå [1–8 eksplisitt registrerte AOT-callbacker](M2_POOL_TEXT_DISPATCH.md) og krever én koordinator-eier. Én callback beholder den opprinnelige transportvarianten. Vanlig `std.tråd`/`builtin.thread_pool` er fortsatt ikke koblet inn.

## Livssyklus og verdier

Driveren bruker eksisterende `worker_pool_state` til FIFO, kapasitet, generasjonsbundne handles, worker/lease-eierskap, cancel, deadline, wait og release. Den lagrer ikke en separat kø. State får intern heltallsmetadata `[1]`; selve brukerpakken ligger i en separat tabell nøkklet med det generasjonsbundne task-handlet. Submit koder argumentordboken til en ny NCPV-pakke før kølegging. Senere endring av innordboken påvirker ikke oppgaven.

Pump claimer en oppgave fra state, skriver NCWB-header og NCPV-bytes i den ledige arbeiderens mailbox og publiserer neste kommandogenerasjon med release. Arbeideren dekoder, kjører callbacken og koder resultat/feil på sin private heap. Den tømmer og unmap-er heapen før ferdiggenerasjonen publiseres. Først da leser koordinatoren header/pakke, validerer NCPV og fullfører den eksakte task/worker/lease-kombinasjonen i state.

Hvis state godtar fullføringen som `finished`, blir den kopierte teksten tilgjengelig. Ved callback-feil får klienten den kopierte feilteksten. Cancel/deadline-intent vinner over et sent fysisk svar: teksten lagres ikke som brukerresultat når state fullfører oppgaven som `cancelled` eller `timeout`. Kjørende cancel frigir aldri slot/worker før gyldig fullføringskvittering. Ventetimeout kansellerer ikke oppgaven. Tidskilden er den eksisterende monotone OS-klokken.

Release krever en terminal oppgave uten aktiv arbeider og fjerner deretter pakkens tabelloppføring. Tabellen er avgrenset av de 24 beholdte task-slottene og beholder ingen historiske handles etter release. Shutdown drenerer eller kansellerer ventende oppgaver gjennom tekst-pumpen; først når kø og aktive claims er tomme brukes den eksisterende driverens join-/transportfrigivelse. Transportens owner-lease beholdes gjennom alle faktiske joins.

## Native binding

`arm64_pool_transport.compile_bytes` binder de samme tolv reserverte OS-hookene med NCWB-grenser: put-indeks under 131 136 og get-indeks fra 65 568 til 131 135. Standard `compile`/`hook` beholder NCWV v2-grensene 256/128. Den lukkede byggeren må velge samsvarende driver, arbeider og transportbinding; de rå konfigurasjonsadressene er interne.

`m2_pool_live_main.program_bytes` eier et separat mmap-område på 262 272 bytes for to toveis NCWB-mailboxes gjennom alle tre pool-livssyklusene. Området frigjøres etter koordinatorretur, seks faktiske joins, null startflagg og frigitt owner-lease. Koordinatoren beholder sin tidligere NCWV v2-returgrense. Den opprinnelige byte-catch-grensen har én callback; den nye dispatch-grensen binder 2–8 callbacker med et eksakt ordnet register.

## Testutvalg

`m2_pool_text.no` prøver tre pool-livssykluser i samme prosess. Totalt tas 27 oppgaver imot: 19 kjøres fysisk, åtte kanselleres i kø. To pooler utfører åtte oppgaver hver på de samme to arbeiderne, med tekstfeil, ugyldig resultattype, ordbokmutasjon etter submit, gamle handles, cancel før validert fullføring, ventetimeout og en maksimal NCPV-argumentpakke på 65 536 bytes. Tekstsvar og tekstunntak sammenlignes bytevis, også etter NUL. Den tredje poolen prøver deadline før validert fullføring og shutdown med seks ventende oppgaver. Alle payload-oppføringer må være fjernet etter release/destroy.

[Attestasjonen](attestations/m2-pool-text-2026-10-29/README.md) viser 3/3 tester uten hopp, godkjent tekstkandidat og fire godkjente regresjonskandidater for heltallsdriveren. Heltallsarbeidernes og koordinatorens genererte bilder samt normalbinæren er byteidentiske med forrige attestasjon. Feature-check består; stage-0 er uendret.

Videre gjenstår kobling til ordinær pool-ABI og native byggkjede, delte bruker-atomics, scope/capabilities, parkering, OS-feil-/korrupsjonsmatrise og flere plattformer. Driveren er pump-drevet og bruker aktiv polling. Cancel stopper ikke callbackens CPU-kjøring; shutdown kan vente på arbeid som ikke returnerer. Denne endringen lukker ikke M2 eller den opprinnelige `native-pool`-porten.
