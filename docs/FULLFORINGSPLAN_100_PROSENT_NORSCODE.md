# Fullføringsplan: 100 % Norscode

Dato: 2026-10-28. Baseline for planlegging: `ad745b5`.
Status: M0 er gjennomført som kartlegging, med rød baseline dokumentert i [M0_BASELINE.md](M0_BASELINE.md). M1 er gjennomført i kilde og lokalt kvalifisert, med generasjonsgrenser dokumentert i [M1_STATUS.md](M1_STATUS.md). M2–M6 er åpne; ingen produksjonsgodkjenning er gitt.

Oppfølging 2026-11-05: fersk generator/CLI er gjenskapt og lokalt binært fikspunkt er kontrollert. Source-testløperen skiller nå vertsmodus fra gjestebokføring; dagens stakkinput består uten å senke standardgrensene. En sammenhengende lokal fullkjøring pågår. M2–M6 er fortsatt åpne; se [nyeste råbevis og avgrensninger](attestations/m2-autonomous-completion-2026-11-05/README.md).

## Målet og grensen

Norscode skal utvikle, kompilere, bygge, teste, kjøre og pakke seg selv fra `.no`-kilder med en kjent stage-0-binær som bootstrap-utgangspunkt. Alle språk-, runtime- og verktøyimplementasjoner som normalflyten trenger, skal eies av Norscode. Ingen Python-, C- eller Zig-kompilator, C-runtime fra arkivet eller eksternt språkverktøy skal være nødvendig i denne kjeden.

Normalveien beholdes i samsvar med AGENTS.md:

`.no → lexer/parser/semantic/bytecode → NCB JSON → selfhost/vm.no`

NCB JSON er et dataformat, og VM-en er Norscode-kode. De bryter ikke målet. AOT er en Norscode-eid byggvei som skal verifiseres der den brukes; å gjøre AOT til standard eller avvikle JSON er egne migreringer og ikke forutsetninger for å fullføre denne planen.

OS-kjernen, CPU-en og dokumenterte plattform-ABI-er er nødvendige ytre grenser. Direkte systemkall og uunngåelige OS-biblioteker er tillatt når Norscode eier bindingene. Tredjeparts implementasjoner av runtime, krypto, TLS og databaser skal ikke være påkrevd i normalflyten. En generell C-runtime skal ikke skjules som en OS-grense. Alle slike grenser må navngis og godkjennes som del av arkitekturen, ikke arves automatisk fra dagens seed.

Eksterne referanseprogrammer kan brukes i separat interoperabilitetskontroll. De skal ikke være nødvendige for Norscodes eget bygg eller for den interne korrekthetsporten. Plattformsignering og publisering registreres separat som distribusjonsgrenser med verktøy og begrunnelse.

## Regler for fremdrift

- Status per oppgave: ukartlagt → kartlagt → implementert → kildeverifisert → kandidatverifisert → promotert.
- «Stabil» i en statusmodul er en påstand som krever nytt bevis for aktuell generasjon.
- Bevis angir kildecommit, startseed-hash, kandidat-hash, plattform, kommando, exitkode, testtotal og alle skips.
- En kandidat erstatter ikke dist/stage0 før alle relevante porter er bestått. Forrige godkjente seed bevares for rollback.
- Ingen aktive C-/Python-verktøy innføres som snarvei. Historiske implementasjoner forblir i archive.
- Ingen eksisterende historikk, worktree eller brukergenererte filer slettes som del av kartleggingen.

## M0 – Etabler en etterprøvbar baseline

**Formål:** få én sann oversikt over hva som faktisk kjøres og hva som fortsatt er eksternt.

Oppgaver:

- [x] Kartlegg import- og kjøregrafen fra `bin/nc` og `selfhost/nc_main.no`, gjennom kompilator, VM, native kodegeneratorer, prosessløper, tester, release og CI.
- [x] Lag et avhengighetsregister med kildeeier, embedded versjon, native implementasjon, eksternt bibliotek/verktøy, plattform, normal/fallback og konkret erstatningsoppgave. Ukjent kildeproveniens for eksisterende binærer er eksplisitt restanse B03.
- [x] Skill OS-ABI fra tredjeparts logikk. Undersøk særlig minne, tråder, filesystem, sockets, TLS/krypto, database, prosessstart og dynamisk lasting.
- [x] Registrer alle fire mål: macOS ARM64, Linux x86-64, Linux ARM64 og Windows x86-64. «Ikke kjørt» vises eksplisitt.
- [x] Avgrens policykontrollen mot `.worktrees/` og `.claude/worktrees/`, med atferdstest og bevart kontroll av sporede filer.
- [x] Kjør aktiv flate, feature-check, seedverifikasjon og avgrensede testlaner. Feil og tidsgrenser er registrert uten å omklassifiseres til godkjenning; fullsuite-bevis gjenstår i B06.
- [x] Avstem eldre planer: historiske avhukinger og gamle CI-resultater dokumenterer historikk, ikke nødvendigvis dagens seed. Se registerets avstemmingsliste og B11.

**Leveranse:** generasjonsmanifest, avhengighetsregister og prioritert restanseliste.

**Port:** hver normal kjøre-/byggvei har navngitt eier og alle kjente eksterne avhengigheter er synlige. Baseline-feil kan bestå her, men må ha en konkret oppgave og blokkerende sluttport.

## M1 – Lukk kjente korrekthetsfeil og gjør portene pålitelige

Avhenger av M0s baseline; uavhengige feilrettinger kan starte mens registeret ferdigstilles.

- [x] Rett selfhost-JSON: full konsumering, obligatoriske skilletegn/sluttklammer, korrekt tallgrammatikk og avvisning av ugyldige escapes/kontrolltegn.
- [x] Implementer Unicode-escapes, surrogate-par og øvrige JSON-escapes uten datatap.
- [x] Kjør samme JSON-corpus mot kildeparser, native parser og fallback. En native parsefeil skal ikke bli godkjent av en tolerant fallback. Lokal macOS-kandidat er kjørt; gamle seeds erstattes i M3.
- [x] La intern feil i streng typesjekker stoppe kompilering med diagnostikk. Skill intern feil fra en normal typefeil.
- [x] Presiser vanlig `check` kontra `check --strict`; nye kompilatorfunksjoner skal ha relevant streng kontroll i tillegg til feature-check.
- [x] Isoler `test_vm_network_scope`: logg hvilket trinn som feiler, forventet policy og ABI-resultat. Skill sandboxavvik fra faktisk runtimefeil.
- [x] Gjør timeout og uventede skips blokkerende i kvalifiseringsløpet. Daglig fast-lane kan fortsatt være et delutvalg, men må rapporteres som det.
- [x] Gjør differensialkontroll blokkerende for funksjoner som erklæres støttet. Sammenlign stdout, returverdi og relevante fil-/tilstandseffekter.
- [x] Suppler kildeform-/teksttester med faktisk kjøring for kritiske kontrakter.

**Port:** kjente JSON-reproduksjoner er rettet, typesjekker feiler lukket, nettverksavvik er forklart/rettet, og ingen påkrevd test forsvinner bak timeout, skip eller continue-on-error.

## M2 – Fullfør den Norscode-eide runtimen

Kvalifiseringspakke 2026-10-31: runtime-porten har no eksplisitte fast-/grundigprofilar (300 s/900000 ms og 900 s/1800000 ms), aliasval med konfliktavvisning, streng stderr-policy og før/etter-hashkontroll. TLS består **50/50 i begge forespurte profilar**, og rask source-stakk består **7/7**. Grundig source-stakk er **raud, 6/7**: callstack-prøva fekk SIGBUS i installert stage-0; det er ikkje ein timeout, og årsaka er open. Ny eksplisitt embedded-stakkport består **3/3 i begge forespurte profilar** mot kvalifisert CLI, med bevarte input, effektiv VM-modus og ressursmålingar. Direkte callstack går på 50–65 ms; ein ekstra nøsta kandidatprobe med same input er medvite avbroten og ikkje godkjend. Policyregresjonar består 3/3 i begge profilar. Ingen VM-/GC-/stage-0-kode er endra eller promotert, og ingen ny full 122-/64-matrise blir hevda. M2 er open. [Kontrakt](M2_RUNTIME_QUALIFICATION_PROFILES.md) og [samla bevis](attestations/m2-runtime-profiles-2026-10-31/README.md).

Nettverkspakke 2026-10-31: native-diagnose identifiserte ei pending accept-operasjon i oppsettet til poll-many. Ny native_aksepter_vent brukar readiness og éin samla tidsfrist; poll-many, peer-close og backpressure bruker no denne. Dei strenge data-/EOF-/mottrykk-/cleanup-kontrollane er bevarte. **6/6 native nettverkskontraktar og scheduler-pakka består**, og kilde-network består **3/3 i begge VM-modusar**. Ny funksjon består òg embedded VM i begge modusar; ein one-shot-kontroll utan venting feilar. Ny generator og full CLI er kvalifiserte, med byteidentisk CLI mot 9/9 smoke og 9/9 loader. Dei tre tidlegare raude nettverks-/scheduler-kontraktane har no positive berørte løp; saman med descriptor-pakka har alle fem frå historisk 57/62 seinare positive bevis. Dette er ikkje ny fullgodkjenning av registrerte 64 native-kontraktar eller 122 kildeprøver. M2 er open; tidsgrenser, plattform-/last-/sikkerheitskrav står att. Stage-0 er uendra. [Kontrakt](M2_NETWORK_ACCEPT_WAIT.md) og [testbevis](attestations/m2-network-readiness-2026-10-31/README.md).

Native filsystempakke 2026-10-31: filhandtak eig no opne POSIX-descriptorar, med openat/O_NOFOLLOW-vandring, fstat, posisjonert I/O, ekte fsync og feilrapporterande close. Rename og erstatning omdirigerer ikkje levande handtak. Heile berørt native fil-/prosessport består **8/8**, og kildeområdet består **5/5 i begge VM-modusar**. Ny sjølvbygd generator og full CLI er kvalifiserte; CLI-binæren er byteidentisk med kandidaten som består 9/9 smoke, 9/9 embedded loader og descriptor-ABI i begge modusar. Dei to flush-feila frå førre fullmatrise er lukka på macOS ARM64. Native-porten har no 63 kontraktar, utan ny full 63-kjøring. Nettverksavvika står opne; ei breiare, avbroten kildekjøring hadde stakk-/TLS-tidsgrenser og sandbox-bindfeil og er ikkje fullgodkjenning. Ein manuelt emitert CLI utan GC-profil er avvist etter byggkrasj; ordinær kandidatport er brukt i sluttbeviset. Stage-0 er uendra, og M2 er fortsatt open. [Kontrakt](M2_FILESYSTEM_DESCRIPTORS.md) og [samla testbevis](attestations/m2-filesystem-descriptors-2026-10-31/README.md).

Stor arbeidspakke 2026-10-31: checkpointvalg hindrer at en foreldet pendingfil erstatter nyere database, og replay avviser feilmerkede/ufullstendige segmenter innen den dokumenterte kontrakten. Tre native før-kontroller og ny 12/12 prosessavbruddsmatrise består. Native fallback-flush rapporterer nå manglende støtte ærlig. Fersk selvbygget emitter og full CLI består 9/9 smoke og 9/9 embedded loaderkontroller. Berørte kildeområder består 5/5 filsystem/prosess og 6/6 database i begge moduser; registrert omfang er nå 121, uten ny full 121-kjøring. Hele native-porten er kjørt uten retries: **57/62 godkjent, 5 avvist**. Røde kontrakter er filesystem-core/handles (flush), network-poll-many (uavklart assert), network-peer-close og scheduler-package (ventende i stedet for connected). Ingen seed er promotert. [Samlet testbevis](attestations/m2-next-large-2026-10-31/README.md) dokumenterer kandidat-/pool-ruter, kilder og restkrav. M2 er fortsatt åpen.

Status 2026-10-31: M2 er fortsatt åpen. Native pool, flere runtime-rettinger og avgrenset TLS-/X.509-interop har senere bevis; eldre delavsnitt under er historikk. Gjeldende blokkeringer og samlet arbeidsrekkefølge finnes i [M2-sluttlisten](M2_CLOSURE_CHECKLIST.md). Se også [M2_STATUS.md](M2_STATUS.md).

Neste store arbeidspakke 2026-10-31: prosesskrasj med transaksjonsrecovery og JIT-reload/frigjøring er rettet, med kontrollerte før/etter-bevis. 119 kildeprøver består områdevis i begge forespurte VM-moduser; databasens native krasjmatrise består 12/12. Kvalifiseringsporten avviser skjulte retries. [Samlet attestasjon](attestations/m2-large-package-2026-10-31/README.md) dokumenterer sammensatte kjøringer, ulike grenser og gjenværende krav.

Samlet arbeidspakke 2026-10-31: 117 kildeprøver består områdevis med dokumenterte gategrenser, og et native-utvalg består 12/12. Fem minutters blandet GC-last består med målt beholdt vekst på 116 byte. Pure-testtimeout og registrert VM-/JSON-/cache-miljø er rettet i porten. [Samlet attestasjon](attestations/m2-consolidated-2026-10-31/README.md) skiller gamle/rette porter, siste parserkandidat og åpne sluttkrav; dette lukker ikke M2.

OS-importgrunnlaget for macOS-tråder er nå kjørt separat med ekte pthread-arbeidere; se [M2_PTHREAD_OS.md](M2_PTHREAD_OS.md). Dette er grunnlag for neste pool-integrasjon, ikke godkjenning av NcVal-callbacks eller trådsikker GC.

Neste del er levert som en isolert [worker-kontekst med privat GC](M2_WORKER_CONTEXT.md). Generelle callbacks, deling og pool-livsløp gjenstår før trådporten kan lukkes.

Deretter er en vanlig [Norscode AOT-callback med privat runtime-kontekst](M2_WORKER_CALLBACK.md) kjørt i OS-workers. Dette kvalifiserer den avgrensede callback-kandidaten; generell funksjonsdispatch, verdioverføring og pool-livsløp er fortsatt åpne.

En [kopiert int64-melding](M2_WORKER_TRANSFER.md) er også kvalifisert for 1–8 verdier med kontroll etter frigitt worker-heap. Bredere verdioverføring, per-task feil og generell pool-dispatch gjenstår; M2 er ikke lukket.

En [kompilert oppgavegrense med kopierte feilsvar](M2_WORKER_TASK.md) er neste avgrensede steg. Den inkluderer retting av ARM64-unwind gjennom flere cleanup-rammer. Generell dispatch, arbeidergjenbruk, køer, cancellation og shutdown er fortsatt åpne; M2 er ikke lukket.

Avhenger av M0s avhengighetsregister og M1s testporter. Bruk eksisterende implementasjoner der de består portene; ikke skriv komponenter om bare fordi eldre dokumentasjon kaller dem uferdige.

| Område | Arbeid som skal lukkes | Godkjenningsbevis |
| --- | --- | --- |
| Verdier, heap og GC | Bekreft Norscode-eier for all nødvendig allokering, røtter, flytting, pinning og frigjøring; erstatt eventuelle seed-only implementasjoner | Sykluser, relokering, OOM, store payloads, langtidslast og minnegrenser på VM/native |
| Stack og unntak | Verifiser kall, rekursjon, suspendering, unwind og cleanup | Nestede kall, throw/return/finally/defer og feil under cleanup |
| Scheduler og tråder | Lukk avvik i samtidighet, yield, cancellation, deadlines og ressurslukking | Flere samtidige I/O-kilder, timeout, cancel-race, shutdown og stale-handle-avvisning |
| Filer og prosesser | Fullfør Norscode-bindinger og scopes uten skjult shell-/C-hjelper | Binær I/O, traversal/symlink-vern, argv, pipes, lukket miljø og prosessgrenser |
| Nettverk | Lukk tekst/bytes-, modul-/main- og trådavvik som fortsatt kan reproduseres | TCP/UDP/DNS, toveis klient/server, delvise lesinger, backpressure og loopback |
| TLS og krypto | Gjør ren Norscode-implementasjon til normalvei; overgangsadapter er aldri stille fallback | Kjente vektorer, negativtester, parserfuzzing, sertifikatvalidering, live interop og separat sikkerhetsgjennomgang |
| Database | Fjern eventuell obligatorisk SQLite-/ekstern motor fra normalvei | Norscode-motor, persistens, feil-/avbruddshåndtering og definert transaksjonskontrakt |
| Loader og sikkerhet | Håndhev policy ved faktisk dispatch og modulbytte | Manipulert modul, feil ABI, scopebrudd, capability-isolasjon og ressursopprydding |

Delresultat 2026-10-31: [avgrenset native GC-last](attestations/m2-gc-endurance-2026-10-31/README.md) består 256 runder med rotutskifting og 262144 midlertidige sykluser uten målt vekst i heapfront etter samling. Dette er ikke OOM eller reell langtidslast; et initialt skyggetestavvik i adaptiv GC er bevart og årsaken er fortsatt åpen.

Delresultat 2026-10-31: [avgrenset OOM-port](attestations/m2-gc-oom-2026-10-31/README.md) bekrefter native avslag på en enkelt forespørsel over heap-taket, samt skadefri OOM/gjenbruk i en liten runtime-arena. Gradvis soft-OOM og fysisk OS-OOM er ikke kvalifisert.

Delresultat 2026-10-31: [128 MiB bygggrense og gradvis native OOM](M2_GC_HEAP_LIMIT.md) består automatisk gjenvinning og korrekt avslag når levende sett passerer hard grense etter collect. Fysisk OS-OOM, øvrige profiler/plattformer og reell langtidslast er fortsatt åpne.

Delresultat 2026-10-31: [tidsavgrenset native GC-last](attestations/m2-gc-timed-load-2026-10-31/README.md) består ett minutt på 128 MiB-heap med 38809 automatiske innsamlinger og bevart levende payload. Time-/døgnlast og øvrige M2-sluttkrav gjenstår.

Delresultat 2026-10-31: [blandet tidsavgrenset GC-last](attestations/m2-gc-timed-mixed-2026-10-31/README.md) har et bestått diagnostisk ettminuttsløp med 16 utskiftbare closure-grafer og 116 byte målt vekst i beholdte objektintervaller. Et sporadisk native-dataavvik fra en tidligere variant er bevart og står uavklart; grønne diagnostiske varianter lukker ikke avviket.

Delresultat 2026-10-31: [rask native GC-replay](attestations/m2-gc-root-replay-2026-10-31/README.md) gjentar dataavviket 16/16 ganger ved bevart målefilsti/miljøprofil, cirka 143 ms per løp. Diagnostikken skiller timeout fra bestått kjøring og peker på en feiltypet closure-oppføring; årsaken og rettingen er fortsatt åpne.

Delresultat 2026-10-31: [rettet native kartkapasitet](M2_GC_MAP_CAPACITY.md) forklarer og retter det reproduserbare dataavviket over: gammel payload-vakt kunne tolke en fri-liste-peiker som kapasitet ved GC-epoke 192. Eiet metadata erstatter vakten. Uendret opprinnelig NCB består ett minutt ved opprinnelig målefilsti, og målrettet før/etter-prøve, seks native-porter, ny emitter/CLI og kildeutvalg består. Det eldre adaptive VM-avviket og øvrige M2-sluttkrav er fortsatt åpne.

Delresultat 2026-10-31: [privat GC i pool-arbeidere](M2_POOL_GC.md) består åtte oppgaver, to pool-livsløp og 2176 eksplisitte GC-kall fordelt på arbeidere og koordinator. Ordinær CLI-port består, og resultatet er byteidentisk med separat kompilert generator. Begge heapeiere omfattes nå av builtin-rapporten; scheduler-porten består 18/18 i begge VM-moduser. Delt heap-GC, tvungen callback-stans og øvrige M2-sluttkrav står åpne.

Delresultat 2026-10-31: [streng pool-byggavvisning](M2_POOL_STRICT_BUILD.md) stanser også stubber før outputbinæren skrives. Worker- og koordinator-negative porter består gjennom ordinær CLI; gyldig pool-last er byteidentisk. Scheduler-utvalget består 19/19 i begge VM-moduser. Øvrige M2-sluttkrav står åpne.

Delresultat 2026-10-31: [shutdown med bevart framdrift](M2_POOL_SHUTDOWN_RETRY.md) retter gjentatt join/pump og tapt transportfrigivelse ved delvis feil. Fire simulerte transportfeil består i VM/native, gammel native-kode feiler, og ekte OS-pool-/GC-regresjon består. Scheduler-porten består 20/20 i begge moduser. Reelle pthread-feil og øvrige M2-sluttkrav står åpne.

Delresultat 2026-10-31: [recovery etter delvis oppstart](M2_POOL_STARTUP_RECOVERY.md) bevarer intern oppryddingskontekst og forsøker alle startede arbeidere. Feilinjeksjon består i VM/native, ekte OS-matrise består 4/4, og scheduler er 21/21 i begge moduser (eksplisitt ytre 600 s-grense). Reelle pthread-feil, tvungen callback-stans og øvrige M2-sluttkrav står åpne.

Delresultat 2026-10-31: [bevar recovery ved kontekstbytte](M2_POOL_CONTEXT_RETENTION.md) hindrer avinstallering/erstatning mens gammel oppstartsopprydding fortsatt eies. Faktisk install/current-binding består i VM/native; kontroll med gammel validate_install feiler, og normal OS-pool-/GC-regresjon består. Scheduler er fortsatt 21/21 i begge moduser. Øvrige M2-sluttkrav står åpne.

Delresultat 2026-10-31: Programoppryddingen forsøker nå uavhengige pool-resultater og ventende oppstartsopprydding selv om et steg feiler. Første feil rapporteres etter forsøkene; aktive ressurser beholdes, og reset/avinstallering venter til cleanup lykkes. Seks feiltilfeller består i kilde og native; samme native-prøve med gammel cleanup feiler. Ekte OS-pool-/GC-last og tilsiktet brukerfeil består som regresjoner. Scheduler består 22/22 i begge VM-moduser uten skips, og feature-check består. Stage-0 er uendret; M2 er fortsatt åpen. [Kontrakt](M2_POOL_ENTRY_CLEANUP.md) og [attestasjon](attestations/m2-pool-entry-cleanup-2026-10-31/README.md).

Delresultat 2026-10-31: Programoppryddingen prøver nå frigjøring på nytt for lukkede pool-poster uten resultater etter en tidligere destroy-feil. Regresjonsprøven bruker faktisk adapter-request og reap; gammel cleanup feiler, rettet cleanup består i VM og native. Normal OS-pool-/GC-last, scheduler 23/23 i begge VM-moduser uten skips og feature-check består. Stage-0 er uendret. M2 er fortsatt åpen. [Kontrakt](M2_POOL_EMPTY_REAP.md) og [attestasjon](attestations/m2-pool-empty-reap-2026-10-31/README.md).

Delresultat 2026-10-31: Shutdown kontrollerer nå stoppsignalene før join: alle manglende signaler forsøkes først, feil bevarer konteksten, og retry gjentar ikke bekreftede signaler. Tolv feiltilfeller består; gammel native-shutdown feiler kontrollprøven. Normal OS-pool-/GC-last og tilsiktet brukerfeil består. Scheduler består 24/24 i begge VM-moduser uten skips; skyggekjøringen bruker eksplisitt 300 sekunder per test etter bevarte tidsavbrudd. Den nye testharnessen kjører bundet JSON gjennom ordinær CLI i stedet for nøstet VM. Feature-check består og stage-0 er uendret. M2 er fortsatt åpen; tvungen callback-stans er ikke innført. [Kontrakt](M2_POOL_STOP_PUBLISH.md) og [attestasjon](attestations/m2-pool-stop-publish-2026-10-31/README.md).

Delresultat 2026-10-31: Begge pool-drivere beholder nå ferdigskrevet oppgavepakke, claim, lease og sekvens ved publiseringsfeil. Pump prøver ubekreftet publisering på nytt før fullføringslesing, uten ny claim eller dobbel bekreftet dispatch. Tolv tilfeller med gjentatte feil og mellomliggende cancel består i VM/native; gammel pump feiler native-kontrollen. Normal OS-pool-/GC-last og tilsiktet brukerfeil består. Scheduler består 25/25 i begge VM-moduser uten skips, og feature-check består. Stage-0 er uendret. Bufferfeil før ferdig pakke og øvrige M2-sluttkrav står åpne. [Kontrakt](M2_POOL_DISPATCH_PUBLISH.md) og [attestasjon](attestations/m2-pool-dispatch-publish-2026-10-31/README.md).

Delresultat 2026-10-31: Begge pool-drivere lagrer nå staging-plan, claim og sekvens før første bufferskriving. Ved put-feil beholdes planen; retry skriver hele den upubliserte meldingen på nytt før publish og fullføringslesing. 36 tilfeller med gjentatte feil, running-cancel og bytekontroll består i VM/native; gammel pump feiler kontrollprøven. Normal OS-pool-/GC-last, flere callback-selectorer og tilsiktet brukerfeil består. Scheduler består 26/26 i begge VM-moduser uten skips, og feature-check består. Stage-0 er uendret. OOM før planen er lagret, reelle transportfeil og øvrige M2-sluttkrav står åpne. [Kontrakt](M2_POOL_DISPATCH_STAGING.md) og [attestasjon](attestations/m2-pool-dispatch-staging-2026-10-31/README.md).

Delresultat 2026-10-31: Pump forsøker nå uavhengig framdrift for begge arbeidere før første feilmelding rapporteres. En feil i put/publish/get blokkerer ikke lenger den andres dispatch eller resultatbehandling. 36 tilfeller består med korrekt resultat, frigjøring mens den andre fortsatt feiler og ingen dobbel sending/fullføring. Gammel native-pump feiler kontrollprøven; rettet variant består etter at liste-assert i fixturen ble gjort til innholdskontroll. Normal OS-pool-/GC-last, flere callbacks og tilsiktet brukerfeil består. Scheduler består 27/27 i begge VM-moduser uten skips, og feature-check består. Stage-0 er uendret; øvrige M2-sluttkrav står åpne. [Kontrakt](M2_POOL_PUMP_PROGRESS.md) og [attestasjon](attestations/m2-pool-pump-progress-2026-10-31/README.md).

Delresultat 2026-10-31: Tekstdriveren validerer nå type og byteområde før sammensetting av fullføringsheader. Det avviser blant annet en verdi på 322 som tidligere kunne skjules av OR-operasjonen og gi gyldig magic. 48 tilfeller består i VM/native med bevart claim ved feil, uavhengig framdrift og nøyaktig én fullføring etter retry. Gammel native-getter feiler kontrollprøven. Normal OS-pool-/GC-last, flere callbacks og tilsiktet brukerfeil består. Scheduler består 28/28 i begge VM-moduser uten skips, og feature-check består. Stage-0 er uendret. Dette er defensiv kontraktvalidering, ikke observert fysisk OS-korrupsjon; øvrige M2-sluttkrav står åpne. [Kontrakt](M2_POOL_HEADER_BYTES.md) og [attestasjon](attestations/m2-pool-header-bytes-2026-10-31/README.md).

Delresultat 2026-10-31: Ny avgrenset port gjentar dagens adaptive GC-prøve uten automatiske retries og bevarer NCB, input-/kildehash, stdout/stderr, tidsstempler og ressursmålinger. To samtidige sluttløp består 32/32 programmer med byteidentisk input, totalt 2048 scenarioer og dokumentert overlapp. Minneporten er utvidet til 10/10 i begge forespurte VM-moduser, uten skips eller retries; GC-prøvene tvinges til bokføringsmodus av testløperen. Feature-check består og stage-0 er uendret. Ingen produksjons-GC er endret. Det eldre adaptive avviket er ikke gjentatt, men årsaken og øvrige M2-sluttkrav står fortsatt åpne. [Kontrakt](M2_GC_ADAPTIVE_REPLAY.md) og [attestasjon](attestations/m2-gc-adaptive-replay-2026-10-31/README.md).

Delresultat 2026-10-31: Ny replay-port bruker testløperens egne compile-/miljø-/host-funksjoner til dagens uendrede adaptive GC-prøve, og sammenligner samme NCB gjennom direkte CLI. To samtidige sluttløp består 128/128 kjøringer (64 host, 64 direkte) uten retries, med byteidentisk input og dokumentert overlapp. Feature-check består og stage-0 er uendret. Ingen bevart inngang for den gamle adaptive feilen ble funnet i de undersøkte diagnostikkmanifestene. Dette kvalifiserer dagens kjøreveier, ikke en identisk historisk replay; avvikets årsak og øvrige M2-sluttkrav er fortsatt åpne. [Kontrakt](M2_GC_ADAPTIVE_HOST_REPLAY.md) og [attestasjon](attestations/m2-gc-adaptive-host-replay-2026-10-31/README.md).

Delresultat 2026-10-31: Avviste I/O-futures går nå gjennom registrert cleanup ved neste poll, også når feilen kommer utenfra eller fra vent_future-timeout. Terminale futures sendes ikke lenger til readiness-batchen. Seks scenarier består med reentrans, original feil/resultat og korrekt callback-antall; separate native før-kontroller bekrefter både cleanup- og batch-rettingen. Endelige bygg er uten stubber. En ekte loopback-regresjon med livsløp/backpressure/peer-close består etter godkjent sandbox-unntak for lokal binding; avviste stubbygg og første kontrollwrapperfeil er bevart. Scheduler består 29/29 i begge VM-moduser uten skips, og feature-check består. Stage-0 er uendret; M2 og plattform-/sluttkrav står fortsatt åpne. [Kontrakt](M2_IO_TERMINAL_CLEANUP.md) og [attestasjon](attestations/m2-io-terminal-cleanup-2026-10-31/README.md).

Delresultat: vent_future avslutter nå for ukjente ID-er uten å pumpe andre oppgaver. Avgrenset før-kontroll, native-prøve og seks relevante tester i begge VM-moduser er bevart; hele scheduler-porten er ikke kjørt på nytt. Se [kontrakt](M2_UNKNOWN_FUTURE.md).

Delresultat: terminal future fra I/O-callback respekteres før poll-svaret brukes. 16 kombinasjoner, native før/etter, sju tester i begge VM-moduser og scheduler 31/31 i rask modus består. Se [kontrakt](M2_IO_CALLBACK_TERMINAL.md).

Delresultat: unntak etter egen future-fullføring respekterer terminaltilstanden uten feil-cleanup. 20 kombinasjoner, native før/etter, sju tester i begge VM-moduser og scheduler 31/31 i rask modus består. Se [testbevis](attestations/m2-io-callback-exception-2026-10-31/README.md).

For hvert område skal kilde, NCB/VM og relevante native mål kontrolleres separat. Manglende plattformimplementasjon skal gi eksplisitt feil, aldri tilsynelatende suksess.

Samlet arbeidspakke 2026-10-30: [native kodegenerator og ny full CLI](M2_NATIVE_CODEGEN.md) har byteidentiske selvbygg, null emitterstubber, 7/7 CLI-smoke og 9/9 utvidede loadersteg. En stor native modulpakke bygges på 37 885 ms med identisk resultatbinær gjennom eksplisitt manifestvalg. Dette baker inn siste runtimekilder og gir en kvalifisert rask vei for videre macOS ARM64-arbeid. Linux x86-64-hashporten, andre mål og samlet CI/release er fortsatt åpne; ingen stage-0 er promotert.

Samlet arbeidspakke 2026-10-30: [moduloperandar og finally-mål](M2_MODULE_OPERANDS.md) avvises før registerendring ved feil mål/type eller ugyldige captures. Fersk native kilde-VM består med både rask VM og skyggeheap; loaderporten er utvidet til 5/5 grønne kildeprøver. Full stack-/kontrollflytanalyse, JIT/OOM/commit-feil og full CLI med siste kilder gjenstår.

Samlet arbeidspakke 2026-10-30: [worker-shutdown med full kø](M2_WORKER_SHUTDOWN.md) består for heltalls- og tekstdriver på macOS ARM64. De to driverprøvene validerer samlet 102 fysiske fullføringer og 12 joins med drenering og cancel-pending; startup-/klokke-/eierskapsregresjoner består også. Hele schedulerporten er utvidet til 15/15 grønne kildeprøver. Tvungen callback-stans, samtidige koordinatortråder, injisert join-feil og øvrige mål gjenstår.

Samlet arbeidspakke 2026-10-30: [scheduler-livssyklus](M2_SCHEDULER_PACKAGE.md) har vern mot event-/poll-reentrans og permanent shutdown med avvisning av nytt arbeid. Hele utvidede schedulerporten består 14/14 i kilde-VM; én fersk native ARM64-binær består livssyklus, TCP-mottrykk og peer-lukking. Samtidige OS-trådmutasjoner og generell worker-shutdown gjenstår.

Delresultat 2026-10-30: [Reentrant I/O-cleanup](M2_IO_REENTRANT_CLEANUP.md) er kvalifisert med terminal future-status og fjernet registrering før callback. Kansellering av egen future og nestet polling gir én cleanup og bevart opprinnelig utfall i kilde-VM og ferskt native ARM64-bygg. Samtidige cancel/poll-races og faktisk Windows OS-cleanup gjenstår.

Delresultat 2026-10-30: [Cleanup ved I/O-pollfeil](M2_IO_ERROR_CLEANUP.md) er rettet og kvalifisert i kilde-VM og ferskt native ARM64-bygg. Returnert feil og kastet unntak rydder registrerte ressurser; cleanup-unntak erstatter ikke opprinnelig feil. Reentrant cleanup, samtidige cancel/poll-races og faktisk Windows OS-cleanup gjenstår.

Delresultat 2026-10-30: [Peer-lukking under ventende TCP-skriving](M2_NETWORK_PEER_CLOSE.md) består i ferskt native ARM64-bygg med faktisk mottrykk, feil før timeout uten SIGPIPE-avbrudd og tre sekvensielle forbindelser på samme listener. Generelle cleanup-callbacker og worker-/race-/plattformmatrise gjenstår. M2 er fortsatt åpen.

Delresultat 2026-10-30: [Nettverksmottrykk og delvis I/O](M2_NETWORK_BACKPRESSURE.md) består som ny native ARM64-kontrakt med 128 KiB binær tekst begge veier, faktisk full sendebuffer, cancel/timeout og gjenopptakelse. Konverteringsarbeidet i ett tekstskrivekall er begrenset til 32 KiB-prefikset som kan sendes. Worker-/race-/plattformmatrise og større/langvarig last gjenstår; M2 er fortsatt åpen.

Delresultat 2026-10-30: [Binært fastpunkt med modulvalidering](M2_CLI_PREFLIGHT_FIXEDPOINT.md) er kvalifisert med identisk NCB og CLI-binær mellom to faktiske generasjoner. Neste generasjon består 7/7 smoke- og 9/9 loadersteg, og separat kald prepare gir identisk NCB. Full kald bootstrap og samlet runtime-/plattform-/CI-/releaseport gjenstår; stage-0 er uendret.

Delresultat 2026-10-30: [En full CLI med modulvalideringen innebygd](M2_CLI_PREFLIGHT_CANDIDATE.md) består 9/9 utvidede loadersteg, 7/7 smoke-kontroller og 13/13 signatursteg, med null emitterstubber. Innebygd kompilator gjenskaper komplett CLI-NCB med identisk hash. Nytt binært fastpunkt, bredere verifikasjon og samlet sluttport gjenstår; stage-0 er uendret.

Den samme kandidaten består en ny 6/6 tråd-/pool-regresjon med ordinært native pthread-/pool-bygg og faktisk kjøring. Dette erstatter ikke øvrige M2-krav eller en full plattform-/ressursmatrise.

Delresultat 2026-10-30: [Modulvalidering før installasjon](M2_MODULE_PREFLIGHT.md) forbereder og kontrollerer bytekode før registerendring. Femten ugyldige last/reload-tilfeller bevarer registeret byteidentisk. Kildeprøver og to native ARM64-kjøringer består med null emitterstubber. Full CLI med rettingen, komplett stack-/kontrollflytanalyse og feil i JIT-frigjøring/OOM/commit gjenstår.

Delresultat 2026-10-30: [Loaderpolicy i native CLI](M2_CLI_LOADER_SECURITY.md) består 9/9 steg med kildebygde NCB-plugins, reell dispatch, trust-/formatavvisning, reload, dependencies og tilbakekalling av capabilities. Rask VM, skyggeheap og vanlig `run` er kontrollert uten loader-skip. Dette kvalifiserer den native CLI-ens VM-loader; bred bytekodevalidering, reload-/ressursfeil, separat AOT-loader og øvrige mål gjenstår.

Delresultat 2026-10-30: [Native databaseport](M2_NATIVE_DATABASE.md) består 4/4 på macOS ARM64: commit, rollback, checkpoint og WAL med simulerte avbrudd/gjenåpning. Et funnet hull i ARM64-emisjon av sekundklokken er rettet og kjøres i native-prøven. Strømbrudd/diskholdbarhet, kill under skriving, flerprosess-/worker-isolasjon og øvrige mål gjenstår.

Delresultat 2026-10-30: [Native nettverksport](M2_NATIVE_NETWORK.md) består 3/3 på macOS ARM64 med ferske ordinære kandidatbygg, null emitterstubber og faktiske lokale TCP-/UDP-kjøringer. Utvalget dekker scheduler/readiness, toveis tekst/bytes, EOF/stale-håndtak og lokale DNS-ruter. Sandbox-bind-feil er bevart separat. Ekstern DNS, større overføringer/backpressure, worker-nettverk og øvrige mål gjenstår.

**Port:** ingen obligatorisk runtimefunksjon utføres av en arkivert C-implementasjon eller et påkrevd tredjeparts runtimebibliotek. Alle registerrader har godkjent Norscode-implementasjon eller en eksplisitt OS-grense.

Oppdatert 2026-10-29: [AOT-register og delt batch-kø](M2_WORKER_QUEUE.md) er lokalt kvalifisert; integrasjon i generell native pool-ABI gjenstår. [TLS KeyUpdate](M2_TLS_KEY_UPDATE.md) er implementert i ordinær sesjonskode og socket-lesebanen. M2 er fortsatt åpen: native pool-livsløp, bred verdioverføring, X.509/OCSP/interop, separat sikkerhetsgjennomgang og full native plattform-/ressursmatrise er ikke godkjent.

Videre 2026-10-29: [Pool-koordinator](M2_POOL_STATE.md) er implementert som intern Norscode-tilstandsmaskin med generasjon/lease, FIFO, tidsfrister, cancel, wait, release og shutdown-kvittering. Den kvalifiseres separat i VM og ordinær native kode. Kobling til OS-transport og `builtin.thread_pool` gjenstår; denne leveransen lukker ikke M2.

Videre 2026-10-29: [Levende OS-driver](M2_POOL_LIVE.md) binder den kompilerte Norscode-koordinatoren til ekte arbeidere med NCWV, generasjoner og faktisk join. Kandidaten dekker normal flyt og delvis oppstartsfeil; generell builtin-adapter, bredere verdier, parkering og resterende kvalifisering gjenstår.

Registerkontrollen i den levende driveren sammenligner nå eksakte callback-navn og rekkefølge mot AOT-bindingen før OS-start. Den generelle builtin-adapteren må fortsatt koble denne bindingen til vanlig native bygging, tekst/ordbok-ABI og delte atomiske brukerressurser; den opprinnelige native-pool-porten er fortsatt sluttkravet.

Driveren bruker nå en eksplisitt OS-monoton klokke for startup, wait og oppgavefrister. Native klokkevektorer og levende tidsfrister kvalifiserer denne bindingen; reell systemdvale, klokkehopp og den bredere OS-feilmatrisen gjenstår.

Den private OS-transporten reserveres nå med en generasjonsbundet lease, slik at dobbelt oppretting avvises før OS-start og gammel frigivelse ikke rammer en nyere pool. Reservasjonen gjelder den eksisterende kontrakten med én koordinator-eier; generell flerkoordinator-/scope-integrasjon gjenstår.

[NCPV v1](M2_POOL_VALUES.md) gir nå et avgrenset Norscode-kopiformat for pool-ABI-ens tekstordbøker og tekstresultater, kvalifisert fra kilde og gjennom vanlig native-bygg. Kobling til større mailbox, callback-grensen og den generelle pool-adapteren gjenstår. Formatet erstatter ikke den eksisterende heltallstransporten eller sluttkravet i `native-pool`.

[NCWB v3](M2_WORKER_VALUES.md) kobler nå NCPV til en eksplisitt kompilert callback-grense med to private OS-arbeidere og kopierte tekstsvar. Inn- og utpakkene har plass til 65 536 bytes hver; svar publiseres først etter zero-live/unmap. Kobling til den gjenbrukbare kødriverens livssyklus og den generelle builtin-adapteren gjenstår.

[Tekstdriveren](M2_POOL_TEXT.md) kobler nå NCWB til den eksisterende kø-/claim-/lease-livssyklusen, med én eksplisitt AOT-callback, gjenbrukbare arbeidere og payload-opprydding etter release. Ordinær pool-ABI/byggintegrasjon, flere callbacker og de øvrige M2-sluttkravene er fortsatt åpne.

[Tekstdispatch](M2_POOL_TEXT_DISPATCH.md) støtter nå 1–8 registrerte AOT-callbacker. State sin ordinal velger et direkte bundet kallmål, registerrekkefølgen kontrolleres før OS-start, og maksimal NCPV-pakke er fortsatt 65 536 bytes. Ordinær `std.tråd`/`builtin.thread_pool`-ABI og byggintegrasjon er neste kobling; øvrige M2-sluttkrav er fortsatt åpne.

[Pool-ABI-adapteren](M2_POOL_ABI.md) kobler nå faktiske `std.tråd`-kall til tekstdriveren i en eksplisitt AOT-kandidat. ABI/status, timeout, gamle handles, beholdte resultater og tre pool-livsløp er dekket. Automatisk binding i ordinær `bygg-native`, generell builtin-ruting, delte bruker-atomics og resterende M2-krav gjenstår.

[Opt-in native-bygg](M2_POOL_BUILD.md) kobler nå et vanlig programs `start()` og eksplisitte callback-register til adapteren i kilde-CLI-en, med opprydding ved retur og ufanga unntak. Stage-0 er ikke promotert; direkte generell builtin-ruting og de øvrige M2-sluttkravene gjenstår.

[Direkte builtin-binding](M2_POOL_BUILTIN.md) ruter nå statiske `builtin.thread_pool`-kall og den opprinnelige `std.tråd`-wrapperen til samme adapter i opt-in-koordinatoren. Standardvalg uten register, pool-kall fra workers, delte bruker-atomics og resten av M2 gjenstår.

[Delt atomisk kjerne](M2_SHARED_ATOMIC_CORE.md) gir nå prosesslokale int64-celler med generasjoner og OS-trådeid hardware-lock uten delte NcVal-objekter. [Atomic-ABI-bindingen](M2_SHARED_ATOMIC_ABI.md) kobler statiske builtin-kall og std-wrapperen til kjernen i opt-in-bygg, med versjonerte handtak og minneordningsvalidering. [Framdrift fra atomiske venteløkker og thread-current-id](M2_POOL_PROGRESS.md) er kvalifisert: den opprinnelige native pool-fixturen består uendret. [Automatisk poolvalg](M2_POOL_AUTO_BUILD.md) er deretter kvalifisert med ordinære byggargumenter i kilde-CLI-en. Den installerte stage-0-CLI-en er uendret; CLI-kandidat/seed, den binærbaserte standardporten og øvrige M2-sluttkrav gjenstår.

## M3 – Bygg en komplett kandidat fra aktuelle kilder

Delresultat 2026-11-05: [OS-avgrenset kaldbygg på macOS ARM64](attestations/m2-autonomous-completion-2026-11-05/cold-source-sandbox/README.md) bruker en ny kopi av 1210 No-kilder, eksplisitt prosjektkonfigurasjon og deklarerte CLI-/generatorinput. Gamle kildeområder og alle programstarter utenfor de deklarerte No-input-/outputkatalogene nektes av OS-sandkassen; negative kontroller bekrefter grensene. To generasjoner gjenskaper byteidentisk NCB og CLI `3857cdbf…`, med null uløste kall/stubber. Dette er lokalt bootstrapbevis, ikke alle mål, frosset releasecommit eller seedpromotering. Full runtime-shadow hadde en separat scheduler-timeout; korrigert testvertsprofil kvalifiseres nå, se [pool-profilkontrakten](M2_POOL_FIXTURE_PROFILES.md).

Forberedelse til gjenværende native trådkall: [importemitteren strømmer nå kodefragmenter](M2_IMPORT_STREAM.md) og deler side-/signaturskriving med normalemitteren. Tre tester og tre native prøver består. Ordinær pthread-kobling og de to trådstubbene er fortsatt åpne.

Videre er [pthread-attributter og stakkgrensen](M2_PTHREAD_ATTRS.md) kontrollert med faktisk create/join på 64 KiB stakk og OS-avvisning av ugyldig størrelse. To tester består uten hopp. Descriptor-callback, feilopprydding og ordinær CLI-kobling gjenstår.

En separat [rå pthread-kjerne](M2_PTHREAD_PRIMITIVES.md) implementerer nå descriptor-callback, spawn/join, atomiske inkrementer, condition-signal og cancellation. Den må fortsatt få ABI-adapter og kobles inn i ordinær CLI-emisjon før de to trådstubbene kan lukkes.

Senere 2026-10-30: [ABI-adapteren og ordinær Mach-O-kobling](M2_PTHREAD_ABI.md) er nå implementert. Fersk fullhost-CLI har **null uløste kall og null stubber**, består streng rapportport og 7/7 CLI-kontroller med ekte pthread-backend. De to tidligere CLI-stubbene er dermed lukket i kandidaten. Installerte seed-/bootstrapporter, øvrig runtime-matrise og M2-sluttkrav er fortsatt åpne; ingen seed er promotert.

Den samme kandidaten består 6/6 ekstra tråd-/pool-steg, inkludert ordinært bygg og faktisk kjøring av den opprinnelige native pool-fixturen uten callback-flagg. Native pool-bygg er dermed bekreftet i denne kandidaten; historiske resultater mot installert seed beholdes som egne resultater.

Neste [fil-/prosessport](M2_FILESYSTEM_PROCESS.md) fant to kildefeil: manglende automatisk native_gap-import for ARM64-AOT og eksplisitt unsupported binærlesing. Begge er rettet. Ny CLI-generasjon er bygd fra den kvalifiserte kandidaten med identisk compiler-NCB mot seedens prepare, null rapporterte stubber og 7/7 CLI-kontroller. Seks native fil-/prosesskontrakter er sist observert grønne etter separate rettinger; porten forblir rød på schedulerens `ncb_call_fn/2`. Neste konkrete lukking er dynamisk callback-dispatch på ARM64, med korrekt navne-/closure-/aritetskontroll. Ingen ny CLI med den siste binærleserrettingen, seedpromotering eller komplett bootstrap-/M2-godkjenning hevdes.

Videre samme dato: [Navngitt AOT-callback-dispatch](M2_NAMED_CALLBACKS.md) er implementert med type-/navne-/aritetskontroll og transitive registreringsrøtter. Den opprinnelige scheduler-/filprøven består nå, og en ny samlet fil-/prosessport gir **7/7 godkjent**, null emitterstubber og portexit 0. Åtte native callback-kjøringer og fem kildetester består. Closure-verdier avvises eksplisitt i denne builtin-grenen, mens vanlig CALL_VALUE er regresjonstestet. Full closure-/namespace-paritet, batch-/pool-linkutvidelse og øvrige M2-/bootstrap-/releasekrav gjenstår; ingen ny CLI-generasjon eller seedpromotering er utført her.

Videre 2026-10-30: [kompilator- og Argon2id-kallene](M2_CLI_BUILTIN_ROUTES.md) er koblet til Norscode-implementasjonene og kvalifisert i en ny native CLI-kandidat. Seks native CLI-kontroller består, og rapporten har nå to gjenværende stubber (`thread_spawn`, `thread_join`). Den strenge kandidatporten er fortsatt rød.

Kandidatforsøk 2026-10-30: [native CLI-kandidaten](M2_CLI_CANDIDATE.md) er bygd fra fersk fullhost-NCB og består fem CLI-smoker samt ordinært poolbygg/kjøring. Kandidatporten er fortsatt rød på fire native-stubber. Den installerte stage-0-binæren er uendret; dette lukker ikke M2 eller M3.

Forberedelse fra M2: [kilde-CLI-ens strenge typeport](M2_CLI_TYPES.md) er nå grønn etter korrigering av 80 eksisterende diagnoser. 1/1 verdikontrakttest, 3/3 regresjoner og ordinært poolbygg består. Serve-integrasjonen er fortsatt uavklart etter avbrutt kjøring; dette er ikke godkjenning av en native CLI-kandidat eller seed.

Avhenger av M1 og nødvendige M2-komponenter.

- [ ] Generer kompilator, VM og nødvendige runtime-payloads fra aktuelle `.no`-kilder i et isolert kandidatbygg.
- [ ] Kontroller opcode-, builtin-, verdi- og unntaksparitet mellom kilde-VM og native mål; inkluder closures, strukturer, desimaler og importert standardbibliotek.

Delresultat 2026-10-30: [Ny full CLI-kandidat](M2_CLI_SIGNATURE_CANDIDATE.md) har closure-signaturene innebygd og består ordinær compile/run/run-ncb-pure/native-bygg, med null emitterstubber. [Binært fastpunkt](M2_CLI_FIXEDPOINT.md) er senere kvalifisert med samme NCB og binær i neste generasjon, samt separat kald prepare. Full kald bootstrap, samlet sluttkvalifisering og seed-/releasepromotering gjenstår.

Delresultat 2026-10-30: [Closure-signaturer](M2_LAMBDA_SIGNATURES.md) bevarer standard-/restparametere gjennom kildekompilator, kilde-VM og ARM64 direkte/dynamiske/metodekall. Mutable standardverdier og restlister er ferske per kall. Den nye interne argumentlistekontrakten krever ny full CLI-kandidat og videre bootstrap-/plattformkvalifisering før normal CLI/seed kan godkjennes.

Delresultat 2026-10-30: [Closure-metodefelt](M2_CLOSURE_METHODS.md) kontrollerer aritet før indirekte ARM64-kall og reserverer unntaksbokføring også uten eksplisitt try/throw. Dette lukker den tidligere åpne metodefeltkontrollen innen grensen på sju brukerargumenter. Standard-/restargumenter og full verdi-/unntaksparitet gjenstår.

Delresultat 2026-10-30: [CALL_VALUE-kontrollene](M2_CLOSURE_GUARDS.md) gir nå fangbare type-/aritetsfeil og reserverer unntaksbokføring uten eksplisitt try/throw. En funnet ARM64-feil med runtimekast gjennom finally til ytre catch er rettet med lokale syntetiske cleanup-grenser. Nye native feilprøver, eksisterende callback-prøve og den brede finally-/utsett-fixturen består. Full verdi-/unntaksparitet forblir åpen.

Delresultat 2026-10-30: ARM64 `ncb_call_fn` håndterer closures med 0–7 argumenter, egen tagg 8, lagret aritet og GC-layout på 32 byte. Åtte native kjøringer med GC og én uten består capture-/metode-/unntaksprøven. Dette erstatter den tidligere eksplisitte closure-avvisningen, men lukker ikke full verdi-/unntaksparitet. Se [grenser og bevis](M2_NAMED_CALLBACKS.md).
- [ ] Fullfør manglende ELF-, Mach-O- og PE-generering i Norscode der registeret viser aktive hull.
- [ ] Avvis uløste builtins, stubber og foreldede prebuilt-artefakter. Verifiser hashes for hele avhengighetslukningen.
- [ ] Test kald oppstart og kompilering uten gamle build-cacher og uten eksterne payloads som ikke er eksplisitt deklarert bootstrap-input.
- [ ] Kjør uten tilgjengelig Python-/C-/Zig-verktøykjede for å avdekke skjulte oppslag eller prosessstarter.

**Port:** kandidaten kan kompilere, kjøre, teste og bygge neste kandidat fra samme kilder. Ingen udeklarert hostavhengighet, stille tolk-/adapterfallback eller stale payload skjuler en manglende implementasjon.

## M4 – Bevis selvhosting og reproduksjon

Avhenger av M3.

- [ ] Frys én kildecommit og alle deklarerte bootstrap-inputs.
- [ ] Seed S0 bygger S1. S1 bygger S2. S2 bygger S3 med identiske innstillinger.
- [ ] Krev byte-identitet mellom S2 og S3 per mål. Stabiliser metadata i selve bygget; signering skjer etter sammenligningen.
- [ ] Gjenta i en ren arbeidsflate uten tidligere genererte cacher.
- [ ] La S2/S3 kjøre full relevant suite og selv kompilere og kjøre representative programmer.
- [ ] Utfør per mål på ekte macOS, Linux og Windows. Emulering er nyttig tillegg, men erstatter ikke nødvendig OS-attestasjon.
- [ ] Kontroller hvilke biblioteker kandidatene faktisk laster, samt hvilke programmer bygg-/testløpet starter, med dokumenterte plattformkontroller.

**Port:** stabilt fikspunkt, full relevant testdekning og godkjent avhengighetsinventar for samme generasjon på alle fire mål. Fikspunkt beviser reproduksjon, ikke alene korrekthet; atferdstestene er også obligatoriske.

## M5 – Lås bygg, release og CI til den selvstendige kjeden

Avhenger av M4 for endelig godkjenning; CI-arbeidet kan forberedes tidligere.

- [ ] Gjør aktive kvalitets-, test-, pakke- og releaseoperasjoner Norscode-eide.
- [ ] Gjør alle selvstendighetsporter obligatoriske. Et rødt påkrevd mål skal stoppe kvalifiseringen.
- [ ] Registrer forventede tester per mål og krev fullført fast+slow-dekning. Plattformutelatelser begrunnes og kontrolleres; de kan ikke skjule en lovet funksjon.
- [ ] Installer pakken i ren katalog og test CLI, imports, kjøring og kandidatbygg uten utviklingscheckouten.
- [ ] Test oppgradering og rollback. Verifiser SHA-256, kilde-/generasjonsbinding og distribusjonssignatur der plattformen krever det.
- [ ] Flytt ubrukt historisk kode og gamle planer til tydelig historikk etter import-/manifestkontroll.
- [ ] Oppdater README, runtime_status og selvstendighetsdokumentasjon fra samme verifiserte generasjon.

**Port:** ren installasjon og ny selvbygging fra pakken består; normal CI/release bruker bare den godkjente kjeden og dokumenterte ytre grenser.

## M6 – Endelig godkjenning

Alle punkter skal være oppfylt på samme kildecommit og kandidatgenerasjon:

- [ ] M0–M5 har tilgjengelige bevis og ingen åpne blokkerende avvik.
- [ ] Norscode eier hele kompilator-, runtime-, bygg-, test- og pakkekjeden.
- [ ] Ingen obligatorisk C/Python/Zig-kilde, compiler, generell C-runtime, arkivert runtime, shellhjelper eller tredjeparts TLS-/databasemotor brukes i normalveien.
- [ ] OS- og distribusjonsgrenser er eksplisitt listet og verifisert.
- [ ] S2/S3 er byte-identiske per mål; kalde bygg og full testsuite består.
- [ ] `feature-check`, `release-preflight --strict` og `local-green --strict` er grønne sammen med nødvendige plattform-/runtimeporter. Oppsummeringen viser testantall og alle utelatelser.
- [ ] Kandidatene promoteres kontrollert med rollback og gjeldende generasjonsmanifest.

Først da kan prosjektet markeres **100 % Norscode innenfor den definerte OS-grensen**. Publisering/tagging er en egen handling etter at godkjenningen er dokumentert.

## Gjennomføringsrekkefølge

Kritisk sti: **M0 → M1 → M2 → M3 → M4 → M5 → M6**.

Kartlegging og konkrete feilrettinger kan overlappe. Runtimeområder kan utvikles uavhengig når ABI-er og porter er fastlagt. Release-/CI-arbeid kan forberedes under M2–M4, men lukkes først mot verifisert kandidat. Nye språkfunksjoner og produktutvidelser prioriteres etter blokkerende fullføringsarbeid.

Første arbeidsrunde:

1. Rett policyvandring og få en fullført baseline/feature-check.
2. Rett og verifiser JSON-grammatikk og Unicode.
3. Fjern typesjekkerens stille feilsvelging.
4. Diagnostiser nettverkstestavviket.
5. Fullfør avhengighetsregisteret og ranger gjenværende runtime-/backendhull etter hva som blokkerer kandidatbygg.

Ingen sluttdato settes før M0 er ferdig: resterende eksternavhengigheter og plattformbevis er ikke tilstrekkelig kartlagt til et troverdig tidsestimat. Etter M0 estimeres hver åpen implementasjon, kandidatbygg og plattformattestasjon separat.

## Forhold til eksisterende planer

Denne planen konkretiserer brukerens mål og følger AGENTS.md og SELFHOST_HANDLINGSPLAN.md. Den erstatter ikke historiske bevis eller markerer tidligere arbeid som ugjort. MASTERPLAN_100_SELVSTENDIG.md og SELVSTENDIGHET_SLUTTPLAN.md brukes som oppgavekilder; deres status og ekstra AOT-/JSON-migreringer må skilles fra fullføringskravene her.

M2, 2026-10-29: [Postkassebasert arbeidergjenbruk](M2_WORKER_REUSE.md) er lokalt kvalifisert på macOS ARM64: to OS-tråder, åtte oppgaver hver, stabile ID-er og suksess etter egne oppgavefeil. Fast callback og aktiv venting; generell native kø/dispatch og pool-sluttport er fortsatt åpne.
