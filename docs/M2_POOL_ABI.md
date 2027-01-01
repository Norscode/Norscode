# M2 – ordinær pool-ABI i eksplisitt AOT-kandidat

Dato: 2026-10-29. Mål: macOS ARM64. M2 er fortsatt åpen.

`std/runtime/worker_pool_adapter.no` oversetter den eksisterende `norscode-native-thread-pool-v1`-kontrakten til tekstdriveren. Kandidaten bruker de faktiske offentlige kallene i `std.tråd`: oppretting, submit, status, wait, cancel, release og shutdown. Resultatene har ordinær ABI/status, handles, tekstverdi/feil og backendmetadata `norscode-pthread-aot`. Release og shutdown oversettes til status `finished`, slik de offentlige bool-returene krever.

Adapteren krever to arbeidere og et forhåndsbundet register med 1–8 AOT-callbacker. Argumentene er tekstordbøker, resultatene er tekst; NCPV/NCWB-grensene beholdes. Submit kopierer før caller kan mutere argumentene. Status og wait driver fremdrift gjennom pump. Ugyldige eller foreldede handles avvises før pump; ugyldig timeout avvises før venting. Timeout er desimaltekst i området 0–2147483647 eller `-1` for ubegrenset venting.

Hver oppretting bruker nytt scope-suffiks. Bare én pool kan eie OS-transporten om gangen. Inntil åtte lukkede pool-poster kan beholde ufrigitte resultater, også mens en ny pool kjører. Siste release av en lukket pool destruerer state og fjerner posten. Bytte eller avinstallasjon av adapterkonteksten krever at alle pool-poster er frigitt. Oppretting krever ingen OS-ressurser før en gyldig create-request.

`worker_pool_abi_binding.no` binder eksplisitt `std.tråd._pool_kall`, adapterens getter og install-funksjon i koordinatorens NCB. Binderen kontrollerer funksjonsaritet, avviser modulinitialisatorer og kollisjon med den reserverte globalsloten. Den endrer ikke inngående funksjonskart. ARM64-transportens nye adaptermodus normaliserer uinitialisert global til boxed null før Norscode-kode leser konteksten. Konteksten ligger deretter som vanlig GC-rot. De eksisterende transportmodusene er beholdt.

Dette er en eksplisitt kandidat gjennom `tools/m2_pool_abi_probe.no`, ikke automatisk binding i `bygg-native`. Den ordinære `builtin.thread_pool`-ruten er ikke erstattet. Ingen støtte for delte bruker-atomics, closures, dynamiske kallmål, flere samtidige transporteiere, scope/capabilities eller parkering hevdes. Den opprinnelige `native-pool`-porten krever mer og skal fortsatt være rød.

Native-fixturen kontrollerer tre pool-livsløp, seks joins, 26 innsendte oppgaver og 18 fysisk utførte oppgaver. Den prøver begge callbacker, binær tekst, maksimal NCPV-pakke, callback-unntak, ugyldig resultattype, caller-mutasjon, kø-/running-cancel, wait-timeout, overlappende create, resultater beholdt over ny pool-generasjon og avinstallasjon. Sluttkontrollen krever frigitt OS-eierskap og ryddede startflagg. [Råbevis og testresultater](attestations/m2-pool-abi-2026-10-29/README.md).
