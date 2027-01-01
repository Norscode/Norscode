# M2 – samlet sluttliste

Revidert 2026-10-31 mot [fullføringsplanens M2-krav](FULLFORINGSPLAN_100_PROSENT_NORSCODE.md), [statushistorikken](M2_STATUS.md), `tools/m2_runtime_gate.no` og `tools/m2_native_gate.no`. Dette er en bevis- og arbeidsliste, ikke en ny attestasjon. Den første revisjonen var en dokumentaudit; senere kvalifisering er lenket nedenfor. M2 er åpen.

## Hva «ferdig» betyr

M2 lukkes når de åtte runtimeområdene i fullføringsplanen har dokumentert Norscode-eierskap og godkjente kontrakter for målene prosjektet lover. Hver godkjenning skal peke på nøyaktige kilder, kandidat, kommando/miljø, rålogger og grenser. Timeout, uventet skip, stubber og automatiske retries teller ikke som et grønt sluttbevis. En kjent feil forsvinner ikke fordi senere delutvalg er grønne.

Kald bootstrap, seedpromotering, samlet release og CI er egne senere milepæler. De skal ikke brukes som begrunnelse for å omskrive fungerende M2-komponenter, eller hevdes ferdige gjennom M2-deltester. Samtidig må kandidatens innebygde runtime samsvare med kildene som kvalifiseres.

## Ny samlet delkvalifisering

Status 2026-11-06: objektregisterets metadata blir no gjenvunne, og ny 200000-objektport, seks API-regresjonar og feature-check består. Ny ordinær CLI og kildebygde generasjonar har byteidentisk fikspunkt; full kvalifisering køyrer etter denne produksjonsendringa. Eldre fullresultat nedanfor gjeld den førre kandidaten. Mellomliggjande shadow-løp besto scheduler etter vert/gjest-rettinga, men vart avvist på TLS 49/50; den bevarte TLS-inputen består avgrensa replay etter metadatarettinga. [Minneregisterkontrakt](M2_MEMORY_REGISTRY_RECLAMATION.md). Linux ARM64 og emulert x86 har nye, avviste full-fast-forsøk; byteidentisk x86-sjølvbygg er eit eige prototypebevis. Pakke A–E er ikkje lukka gjennom desse delresultata.

Sluttkontroll: shadow-løpet er **avvist**, ikke lenger pågående. Minne og stakk består; scheduler har startup-recovery-timeout og treffer ytre 30 min grense. Fem øvrige områder er ukjørte; separat oppsummerer avviser 2/8. Native 65/65 og fast 123/123 er fortsatt godkjent. [Avvist shadow-bevis](attestations/m2-autonomous-completion-2026-11-05/managed-shadow-rejected/README.md) og [strengt kaldbygg](attestations/m2-autonomous-completion-2026-11-05/cold-source-sandbox/README.md) er arkivert separat. Pakke A og M2 forblir åpne. Følgende avsnitt bevarer status underveis.

Nyeste rettede kandidat 2026-11-05 består **65/65 native-kontrakter og 123/123 kildeprøver i fast-profilen**, med separat resultatkontroll. Bufferporten består 4/4; generatorens selvbygg og CLI-generasjonenes fikspunkt består. Shadow-profilen kjører fortsatt mot samme frosne kilder. Råkontroll verifiserer alle 63 positive native-binærer, to forventede negative bygg, stderr og arkiverte kilder (246 native / 155 fast). Se `managed-*` i [samlet bevis](attestations/m2-autonomous-completion-2026-11-05/README.md). Linux ARM64s separate modulinnbindingsprototype består faktisk tråd-ABI i AOT og innebygd CLI/VM, og beholder Mac-CLI byteidentisk. Linux x86-prototypen består fire fixtureprogrammer under emulering. Begge Linux-prototypene mangler produksjonsintegrasjon og full plattformkvalifisering; de lukker ikke pakke E. Ingen seed er promotert. Følgende avsnitt er historiske løp, ikke nyeste kandidatstatus.

Nyeste fullresultat 2026-11-05 er **65/65 native-kontrakter** mot fersk, binært fikspunktkontrollert CLI. Råaudit verifiserer 63 binærhasher, to forventede negative bygg og bare forventet OOM-stderr. Snapshotet har 251 oppføringer, med 246 No-kilder arkivert og hashkontrollert. En korrigert kildekjøring er fortsatt avvist som ufullstendig etter SIGBUS i stage-0-kontrollverten, til tross for grønne delområder; ny fullkjøring bruker fersk CLI direkte som vert. Begge samlede kildeprofiler og resten av sluttkravene står åpne. Linux ARM64s rå trådprimitiv består faktiske OS-prøver, mens integrert CLI-trådruting fortsatt har stubber. Linux x86-64 avviser full CLI og lambda-fixturen på dokumenterte backend-gap. Se [samlet bevis](attestations/m2-autonomous-completion-2026-11-05/README.md). Avsnittene nedenfor beskriver tidligere kvalifiseringer.

[Arbeidspakken 2026-10-31](attestations/m2-consolidated-2026-10-31/README.md) gir 117 beståtte kildeprøver områdevis, 12 beståtte native-kontrakter og fem minutters blandet GC-last. Stack-beviset bruker porten før miljørettingen, øvrige 110 prøver korrigert port; hele pakken i begge VM-moduser og samme-revisjons full CLI er fortsatt åpne. Parserrettingen etter femminutterslast har separat 60s-regresjon. Ingen av sluttpunktene under er automatisk lukket av dette delutvalget.

[Neste store arbeidspakke](attestations/m2-large-package-2026-10-31/README.md) tilfører database-recovery og JIT-reload-retting, 12/12 native krasjtilfeller og 119 beståtte kildeprøver områdevis i begge forespurte VM-moduser. Den avklarer konkrete deler av pakke A og C; øvrige punkter er fortsatt åpne.

[Siste store pakke](attestations/m2-next-large-2026-10-31/README.md) kvalifiserer ny emitter/full CLI, checkpointvalg og sann flush-feilrapportering. Hele native-porten er kjørt én gang: **57/62 godkjent og 5 avvist**. Flush-støtte mangler i to kontrakter; poll-many har uavklart assert; peer-close og scheduler-pakkens peer-close-del får ventende i stedet for connected. Disse kravene står åpne. Berørte kildeområder består 5/5 og 6/6 i begge moduser.

[Descriptor-pakken](attestations/m2-filesystem-descriptors-2026-10-31/README.md) lukker dei to lokale flush-feila: 8/8 native fil-/prosesskontraktar og 5/5 kildeprøver i begge modusar består, saman med ny generator/CLI og embedded descriptor-ABI. Tidlegare 57/62 er historisk fullmatrise; ingen ny full 63/63 blir hevda. Nettverksavvik, breiare kildekjøring sine tidsgrenser og øvrige sluttkrav står opne.

[Readiness-pakka](attestations/m2-network-readiness-2026-10-31/README.md) har 6/6 native nettverk, godkjend scheduler-pakke og 3/3 kilde-network i begge modusar. Ny avgrensa accept-venting fjernar umiddelbar-ready-antakelsen i oppsettet, med bevarte data-/EOF-/peer-close-kontrollar. Alle fem raude kontraktar frå historisk 57/62 har no seinare positive delbevis; full ny 64-/122-port er ikkje køyrd. Stack-/TLS-tidsgrenser og øvrige sluttkrav står opne.

[Profil-/embedded-pakka](attestations/m2-runtime-profiles-2026-10-31/README.md) avklarer tidsgrensene og skjerpar porten: TLS50/50 i begge forespurte profilar, source-stakk7/7 raskt, men grundig source-stakk6/7 med SIGBUS i installert stage-0. Dette signalet står ope. Direkte embedded-stakk3/3 i begge profilar er eit separat positivt kandidatbevis. Ingen ny full 122-/64-kjøring blir hevda.

[Ny full native-matrise](attestations/m2-native-full64-2026-10-31/README.md) består **64/64** i ett løp uten retries, med stabilt snapshot for 235 oppførte filer, bevarte rålogger og separat fullstendighets-/binærhashkontroll. Dette er siste fullresultat; historisk 57/62 ovenfor beskriver eldre avvik. 62 bygg/kjøringer har ren builtin-rapport; to negative pool-bygg avvises som forventet. Fire pool-kontrakter bruker eksisterende kildebasert pool-emitter, øvrige 60 kvalifisert generator. Dynamisk pool-runtime er ikke garantert fullt dekket av statisk snapshot; samlet kildeport 122 og full proveniens står åpne. Pakke A blir derfor ikke automatisk lukket.

[Pool-provenienspakken](attestations/m2-pool-provenance-2026-10-31/README.md) dekker nå den navngitte dynamiske pool-runtime-importøren og dens statiske lukking. 4/4 berørte native-kontrakter består med stabilt 129-filssnapshot, åtte bevarte NCB-input og krysskontroll mot emitterens snapshot. Begge positive binærer er byteidentiske med full64. En resultatkopi med manglende runtime-input avvises. Dette lukker det identifiserte pool-importgapet for dette utvalget, men er ikke ny full64 eller generell proveniens for alle dynamiske filoppslag. Pakke A/E beholdes åpne for de øvrige kravene.

## Arbeidspakke A – én samlet lokal kandidat

- [x] Frys et kildeøyeblikksbilde og dokumenter hvilke runtimefiler som er innebygd i CLI/emitter, hvilke som lastes fra disk, og stage-0-hash. Velg eller bygg kandidat fra dette øyeblikksbildet; gjenbruk tidligere kvalifisert generator når kildehashene tillater det. Ny generator og full CLI er arkivert i [fersk-kandidatbeviset](attestations/m2-fresh-cli-2026-10-31/README.md); senere ekstern DB-retting og skillet mellom innebygde og disk-lastede kilder er dokumentert i [samlebeviset](attestations/m2-next-large-2026-10-31/README.md).
- [x] Kjør alle åtte kildeområder med eksplisitt NCB JSON og begge forespurte VM-moduser: 119 prøver består områdevis i [den store arbeidspakken](attestations/m2-large-package-2026-10-31/README.md). Godkjente nettverkserstatninger, ny memory/stack etter kildeendring og to nye separate grundige regresjonsprøver er eksplisitt skilt. GC-prøver tvinges til bokføringsmodus selv når generell fast-innstilling er på. Dette er ikke én uavbrutt fullkjøring eller en ny komplett CLI-generasjon.
- [x] Kjør relevante native-kontrakter med samme kandidatvalg og samme kildeøyeblikksbilde. Rettet kandidat `3857cdbf…` består 65/65, med null uløste kall/stubber i 63 positive bygg og to eksplisitt forventede negative bygg. Ressursgrenser, råprosesser, binærhasher, åtte faktiske pool-NCB-input og 246 No-kilder er kontrollert i [managed-native-full65](attestations/m2-autonomous-completion-2026-11-05/managed-native-full65/summary.json). Dette er lokal macOS ARM64-kvalifisering; pakke E beholder øvrige mål åpne.
- [x] Kjør CLI-smoke/loader mot kandidatens innebygde VM uten at gjesten importerer en nyere VM fra disk. Ny full CLI består 9/9 smoke og 9/9 embedded loaderkontroller; VM-/FS-kilder og innbakingsgrense er arkivert i [kandidatbeviset](attestations/m2-fresh-cli-2026-10-31/README.md).
- [ ] Arkiver samlet resultat med delresultater per område; rapporter røde/ukjørte kontrakter eksplisitt. Gjenta bare berørte porter etter rettinger, og sluttkjør hele pakken når kildeøyeblikksbildet er stabilt.

Registrert omfang ved denne revisjonen: kildeporten har nå **123 testfiler**: memory 10, stack 7, scheduler 31, filesystem-process 6, network 3, tls-crypto 50, database 6 og loader-security 10. Nyeste registrering er kopiavslutning; filesystem-process består 6/6 i begge moduser. Network, inkludert accept-venting, består 3/3 i begge moduser. Tidligere berørte fil-/databaseområder består 5/5 og 6/6 i begge moduser; hele 123-porten er ikke gjentatt. Native-portens hovedløkke har **65 valgbare kontrakter**, inkludert negative byggeporter. For det tidligere registeret finnes et samlet 64/64-bevis lenket ovenfor; hele det nye 65-registeret er ikke kjørt. Kildeportens 123 er fortsatt opptelling av registreringer, ikke et nytt 123/123-sluttbevis. Eldre statusavsnitts «68» og «37» er historiske.

Siste komplette schedulerbevis er 31/31 i begge forespurte VM-moduser i [forrige store arbeidspakke](attestations/m2-large-package-2026-10-31/README.md). Historiske 29-/31-testavsnitt i statushistorikken beskriver eldre kjøringer.

## Arbeidspakke B – minne, unwind og samtidighet

| Lukking | Allerede dokumentert | Restbevis / konkret neste steg |
| --- | --- | --- |
| GC og minnegrenser | Kartkapasitetsfeilen har negativ før-kontroll og retting; 128 MiB-heap, gradvis hardgrense-OOM, blandede grafer og worker-private heaps er prøvd | Samlet kandidatkjøring, lengre last med målte beholdte områder/RSS og eksplisitt OS-/ressursmatrise. Beskriv gjeldende root-/relokerings-/pinningkontrakt før nye krav antas |
| Historisk adaptiv GC-feil | Dagens uendrede prøve har 2048 scenarioer samt 128 host/direkte kjøringer uten retries | Årsaken til tidligere stille exit er ikke bevist; original feilinput mangler i undersøkte manifester. Bevar avvik som åpent og bruk diagnostikkfangst i samlet/langvarig løp; nye grønne replay-kjøringer er ikke rotårsaksbevis |
| Stack, pending og cleanup | Nestet VM-pending, loader-stakk/finally/pending-analyse og native finally-prøver har bevis | Direkte embedded-port for stakk/type/unntak, continuation-unwind og callstack/rekursjonsvern består 3/3 i begge forespurte profilar. Rask source-stakk består 7/7; grundig source-stakk har SIGBUS i callstack-prøva. Avklar dette skiljet og køyr resterande AOT/embedded cleanup-/verditype-/suspend-matrise; ikkje bruk grønt direktebevis som rotårsaksforklaring på det gamle signalet |
| Scheduler og pool | Ordinær poolbygging, flere AOT-callbacker, kopierte verdier, delte atomics, ekte workers/private heaps, shutdown/retry/startup-cleanup og I/O-terminalstatus er levert | Kjør samlet scheduler i begge moduser, faktisk samtidige cancel/poll/write-forløp og OS-feilgrenser. Dokumenter én-koordinator-kontrakten og callback-cancellation; ikke lov delte NcVal-heaps eller tvungen callback-stans uten implementasjon/bevis |

Bevis: [GC-kartretting](M2_GC_MAP_CAPACITY.md), [heapgrense](M2_GC_HEAP_LIMIT.md), [adaptiv host-replay](M2_GC_ADAPTIVE_HOST_REPLAY.md), [pool-GC](M2_POOL_GC.md), [startup recovery](M2_POOL_STARTUP_RECOVERY.md), [pending restore](attestations/m2-cli-pending-restore-2026-10-30/README.md).

## Arbeidspakke C – I/O, persistens og modulbytte

- [x] Filer/prosesser, lokal native-pakke: ny sluttkandidat består 8/8, med ny descriptor-kontrakt, binær I/O, symlenker og prosessregresjoner. Se [sluttbevis](attestations/m2-filesystem-descriptors-2026-10-31/README.md).
- [x] Kopihjelperens close-feil: begge close-resultater og kast håndteres, og flytting stopper før kildesletting etter avvist kopiavslutning. 9/9 berørte native-kontrakter og 6/6 kildeprøver i begge profiler består; se [kopieringsbevis](attestations/m2-copy-finalization-2026-10-31/README.md). Direkte måltrunkering er uendret.
- [ ] Filer/prosesser, øvrige grenser: kvalifiser reelle scope-/race-/OS-feil, andre mål, stialiaser og atomisk bevaring av kopimål. Lokal 9/9 lukker ikke alle plattform-/holdbarhetskrav.
- [x] Nettverk, lokal native-pakke: TCP/UDP/readiness/bytes, 128 KiB mottrykk, cancel/timeout, peer-lukking og accept-venting består 6/6 med same kandidat og ferskt manifest. Scheduler-pakka består òg. Se [testbevis](attestations/m2-network-readiness-2026-10-31/README.md).
- [ ] Nettverk, øvrige grenser: Legg til målrettet ekstern DNS/IPv6, større/langvarig overføring og worker-/modul/main-matrise der dette inngår i støttet kontrakt. Lokal loopback alene lukker ikke dette.
- [x] Database, prosessavbrudd: faktisk avbrutt skriver og ferske leserprosesser er kvalifisert i 12 native tilfeller. WAL-innramming hindrer replay av ufullførte transaksjoner; en avbrutt checkpoint-skriving er fanget. Se [kontrakt](M2_DATABASE_PROCESS_RECOVERY.md).
- [x] Database, checkpointvalg: foreldet pendingfil kan ikke overskrive nyere database; replay bruker komplett validert prefiks og avviser en gjenkjent segmentert base uten gyldig komplett segment. Tre native negative kontroller og ny 12/12 prosessavbruddsmatrise består. Se [checkpointkontrakten](M2_CHECKPOINT_SELECTION.md).
- [x] Filsystem, descriptor-bundet POSIX-flush på macOS ARM64: ekte fsync på den opne fila, feil ved EBADF, og close-feil med éngongs invalidasjon. Native før-kontroll feiler og ny backend består. Se [kontrakt](M2_FILESYSTEM_DESCRIPTORS.md). Fysisk strømbrudd, katalog-fsync og andre plattformer er fortsatt åpne.
- [ ] Database, resterende holdbarhet/isolasjonskrav: definer og kvalifiser strømbrudd/fsync-profil, flerprosess-/worker-tilgang eller eksplisitt avvisning av samtidige skrivere. Prosessavbrudd med OS-cache er ikke fysisk disk-/strømbrudd. De eldre fire prøvenes faste `/tmp/norsdb_*`-navn krever fortsatt sekvensiell kjøring; ny krasjmatrise bruker isolerte stier.
- [x] Loader, JIT-release-grensen: typede og inlinede JIT-kandidater ryddes ved reload. Avvist og delvis frigjering bevarer gamle definisjoner/generasjon og resterende håndtak for retry. Se [kontrakt](M2_LOADER_ATOMICITY.md).
- [ ] Loader, resterende feilatomisitet: kvalifiser reelle allokerings-/munmap-feil og commit-feil ved kartendring, samt separat AOT-loader kontra innebygd VM. Fullfør pending-verditype-/unwind-matrisen fra pakke B. Kontrollert ukjent JIT-håndtak er ikke en fysisk munmap-feil.

Bevis: [filer/prosesser](M2_FILESYSTEM_PROCESS.md), [callbacks](M2_NAMED_CALLBACKS.md), [nettverksmottrykk](M2_NETWORK_BACKPRESSURE.md), [peer-lukking](M2_NETWORK_PEER_CLOSE.md), [database](M2_NATIVE_DATABASE.md), [loader preflight](M2_MODULE_PREFLIGHT.md).

## Arbeidspakke D – TLS, sertifikater og sikkerhet

- [x] Dagens 50 TLS-kildeprøver består i begge forespurte profilar, med eksplisitte ressursgrenser og stabile før/etter-hashar. Se [profilbevis](attestations/m2-runtime-profiles-2026-10-31/README.md).
- [ ] Samle desse kildeprøvene og relevante native TLS/X.509-kontraktar mot éin kandidat. Samle profil, kjende vektorar, parserfuzzing, negative sertifikat-/alert-/sekvensgrenser og kjørevei i éi sluttattestasjon.
- [ ] Avklar og implementer nødvendig revokasjonskontrakt: OCSP-stapling er nå metadata, ikke kryptografisk responsvalidering; `require_ocsp` feiler fortsatt stengt. Skal OCSP inngå i den lovede profilen, må signatur, respondertillit, sertifikatbinding, status og gyldighet valideres og negativtestes før dette punktet kan lukkes.
- [ ] Beskriv støttet X.509-/navneprofil og resterende Unicode/DN/IDNA-/andre navneformer. Ikke bland fail-closed avvisning av ustøttede former med full støtte.
- [ ] Utvid referanseinterop rundt støttet profil og fatal-/close_notify-/KeyUpdate-forløp. Lokal OpenSSL-interop finnes allerede; referanseprogrammet skal forbli separat testverktøy, aldri normal runtime-/byggavhengighet.
- [ ] Utfør og arkiver separat sikkerhetsgjennomgang med åpne funn og tiltak. Grønne vektorer eller intern kodegjennomlesing alene er ingen slik godkjenning.

Bevis: [kjede-/sesjonskontrakt](M2_TLS_CLIENT_CHAIN.md), [sertifikattilbud](attestations/m2-tls-certificate-offers-2026-10-31/README.md), [referanseinterop](attestations/m2-tls-reference-interop-2026-10-31/README.md), [protokollalert/7-forløpsinterop](attestations/m2-tls-protocol-alert-2026-10-31/README.md), [native mottak](attestations/m2-tls-native-receive-2026-10-31/README.md).

## Arbeidspakke E – støttede mål og endelig eierskap

- [x] Lag en eksplisitt matrise for runtimekontrakter på macOS, Linux og Windows, med arkitektur og hva som faktisk kan kjøres. [Målmatrisen](M2_PLATFORM_RUNTIME_MATRIX.md) dekker alle seks registrerte mål og skiller aktiv kode, separate prototyper, emulering og manglende vert. Bevis overføres ikke automatisk mellom mål.
- [ ] Kvalifiser ressurslukking, fil-/nettverksscope, GC/OOM og trådlivsløp på de lovede målene. Emulering kan supplere, men ikke erstatte nødvendige OS-bevis.
- [ ] Knytt all nødvendig runtimeallokering, dispatch og OS-binding til aktive Norscode-kilder. Normal kjede skal ikke innføre Python, C, NCBB, arkivert runtime eller skjult shellhjelper.
- [ ] Publiser endelig M2-beslutning med alle åpne punkter, støtteprofil og lenker til samlet råbevis. Ingen prosent eller antall «Neste»-omganger settes før blokkerende implementasjonsgap og maskintilgang er avklart.

## Historiske restanser som ikke skal bygges på nytt

Statusfilen er en løpende historikk med flere senere overstyringer. Følgende eldre formuleringer er ikke en aktuell mangelbeskrivelse:

| Eldre formulering | Nyere bevis / riktig avgrensning |
| --- | --- |
| «Native pool mangler; porten skal være rød» | Pool ABI, ordinær/automatisk bygging og direkte builtin-binding er levert. Sluttmatrise og andre mål er fortsatt åpne |
| «CLI har fire/to stubber» | Pthread-ABI og nyere CLI-kandidater rapporterer null uløste kall/stubber. Det beviser ikke installert stage-0 eller nyeste kildeøyeblikksbilde |
| «X.509-kjede og live interop mangler» | Klient/serverkjeder, avgrensede constraints og lokal referanseinterop er levert. OCSP-verifisering, bredere profil og separat sikkerhetsgjennomgang gjenstår |
| «Loader har ingen stack-/finally-analyse» | Stack, catch, cleanup-eierskap, operander og pending-restore er senere implementert og innbakt i kandidater. Feilatomisitet og bredere paritet gjenstår |
| «Backpressure og generell I/O-cleanup mangler» | Mottrykk, peer-lukking, reentrans og terminal-/unntakscleanup har konkrete før/etter-bevis. Samtidige OS-races og øvrige mål gjenstår |

Prioritet: start pakke A og avgrenset langtidslast fra B samtidig. Bruk røde sluttkrav til å velge produksjonsrettinger. C og D kan arbeides uavhengig med klare filgrenser. E krever reell plattformtilgang; dette må synliggjøres tidlig fremfor å erstattes av flere lokale småtester.

## Hva kan lukkes her, og hva krever andre ressurser?

| Avhengighet | Punkter | Praktisk grense |
| --- | --- | --- |
| Lokal macOS-maskin og eksisterende Norscode-verktøy | A; lokal del av B; scope-/nettverks-/database-/loaderprøver i C; TLS-regresjoner og OCSP-implementasjon i D; kildeeierskap i E | Kan utføres nå med begrenset tid/minne og bevart bevis. Lokal socket-binding kan kreve godkjent sandbox-unntak. Referanseinterop bruker separat installert testreferanse |
| Tid og kontrollert belastning på lokal maskin | Lengre GC-/nettverkslast, cancel-races og prosessavbrudd | Krever faktisk kjøretid, men ingen ny ekstern tjeneste. Prosesskill er ikke fysisk strømbrudd; fysisk disk-/strømbruddholdbarhet trenger egnet testmiljø og eksplisitt kontrakt |
| Linux-/Windows-verter med riktige arkitekturer | E og native OS-/ressursdelene av B/C/D for disse målene | Ingen slik ny attestasjon foreligger i dette dokumentet. Kildeendringer kan forberedes lokalt; OS-godkjenning krever faktisk kjøring på vertene |
| Separat sikkerhetsgjennomgang | D sitt siste punkt | Krever et særskilt gjennomgangsarbeid med definert omfang og arkiverte funn. En lokal grønn testport oppfyller det ikke. Dette dokumentet hevder ikke at en kvalifisert reviewer er tilgjengelig |
| Eksternt nettverk / referansemiljø | Ekstern DNS og interop utover lokal referanse | Kan kreve nettverkstilgang, kontrollerte endepunkter og sertifikater. Dersom tilgang mangler, markeres kontrakten ukjørt; lokal loopback er eget bevis |

Manglende vert, testreferanse eller reviewer skal ha egen blokkering i sluttresultatet, med hvilket bevis som mangler. Det er ikke en produksjonsfeil og skal ikke gi ubegrenset lokal småretting.
