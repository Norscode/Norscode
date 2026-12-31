# M2 – avgrensa venting på accept

`std.socket.native_aksepter_vent(listener, timeout_ms)` ventar på ein innkommande forbindelse innan éin samla tidsfrist. Første accept er ikkje-blokkerande. Ved `ventende` ventar funksjonen med `native_poll_vent` på leseklar listener og prøver accept igjen. Ny `ventende` etter readiness startar ikkje tidsgrensa på nytt. Klokkebasis er den eksisterande `builtin.now_ms`; dette innfører ikkje ein ny monoton klokke-ABI.

Tidsgrensa må vere 0–2147483647 ms. Null prøver berre éin gong. Når fristen går ut, blir det returnert `ventende`; OS-/håndtaksfeil blir returnerte som feil, og ukjend readiness-status blir avvist. Negative eller for store tidsgrenser gir eksplisitt feil. Funksjonen lukkar ikkje listeneren. `native_aksepter` er framleis ikkje-blokkerande; schedulerbrukarar har òg `native_accept_async`.

## Kva dei gamle raude kontraktane viste

Den opphavlege poll-many-prøva kravde at begge accept-kalla gav `connected` umiddelbart etter connect. Ei avgrensa native-diagnose med utskrift berre ved avvik fann `s1=connected s2=ventende`. Det er ein legitim mellomstatus for ikkje-blokkerande accept. Tidlegare peer-close og scheduler-pakka stoppa òg på `ventende != connected`; dei hadde same umiddelbare setup-antakelse. Ei separat 64-sesjonsdiagnose av peer-close bestod, men er ikkje eit identisk replay av det tidlegare avviket.

Poll-many, peer-close og backpressure bruker no den avgrensa ventefunksjonen i oppsettet. Kontrollane etter oppsettet er bevarte: berre rett handle er dataklar, EOF er klar, 128 KiB-data begge vegar er byteeksakte, reelt mottrykk oppstår, cancel/timeout verkar, og peer-lukking gir terminal feil og cleanup utan timeout. Ingen poll-/peer-close-feil er omdefinert til godkjent resultat.

## Bevis

Ny accept-prøve dekker tom listener, null og 10 ms tidsgrense, ugyldige tidsgrenser, ukjend/lukka listener, 16 forbindelser på same listener og faktisk dataflyt. Han er køyrd native, gjennom kildeporten og gjennom kandidatens innebygde VM i begge modusar. Ein separat one-shot-adapter som ignorerer ventinga feilar den native kontrakten; dette er ein kontrolladapter, ikkje ein påstand om at den nye API-en fanst i førre revisjon.

Berørt native nettverksport består 6/6 og scheduler-pakka består separat. Kildeområdet består 3/3 i begge modusar. [Samla attestasjon](attestations/m2-network-readiness-2026-10-31/README.md) dokumenterer kilder, kandidatar, negative kontrollar og rålogger.

Dette kvalifiserer lokal loopback på macOS ARM64. Ekstern DNS/IPv6, større/langvarig last, OS-races, andre mål og heile M2 er eigne sluttkrav. Den registrerte native-porten har no 64 kontraktar og kildeporten 122 prøver; ingen ny full 64-/122-kjøring blir hevda.
