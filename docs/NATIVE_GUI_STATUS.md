# Native GUI og Studio – faktisk status

Oppdatert 2026-11-07. Målet er direkte native GUI frå Norscode, heile Studio utan uløyste/stubba native kall, ferdige editor-/debugfunksjonar og produksjonsklar Mac-distribusjon. Dette er ikkje oppnådd enno.

Fullføringsbroen kan no hente faktisk tekst og markør frå NSTextView. Native prøven verifiserer at tekstendring frå `p.na` til `p.nav` oppdaterer to forslag til eitt, at innsetjinga bevarer Unicode/CRLF og at tekstmarkering fjernar delegaten. Posisjons-, LSP- og feature-kontrollar består; native bygget har null uløyste/stubba kall. Broen skal kallast før ei ny fullføringshandling og er ikkje kopla inn i heile Studio enno. [Bevis for aktiv editor](attestations/native-live-completion-2026-11-07/README.md).

Oppfølgjande kontroll rettar UTF-16-område med Unicode på tidlegare linjer og avviser kolonnar etter linjeslutt. Native AppKit/pthread, ekte popup/Return, områdeprøver, feature-check og separat kjeldeport består med `ÆØÅ 🌈` før fullføringslinja. [Unicode-bevis](attestations/native-completion-unicode-2026-11-07/README.md). Oppryddinga er også starta: tre gamle C-byggrestar er flytta hashkontrollert til arkivet; [status og vidare avgrensing](OPPRYDDING_STATUS.md).

Native fullføringsliste består no faktisk Return-val: `p.na` blir `p.navn`, mottakaren blir bevart, og den originale prosessen avsluttar med exit 0 og tom stderr. Ein eigen NSTextView-subklasse bruker leverandøren sitt UTF-16-område og registrerer endeleg innsetjing. Rein GUI og kombinert GUI/pthread består med null uløyste/stubba kall, og feature-check består. Første feilaktige erstatningsområde er bevart som avvist kontroll. Dette er framleis ei isolert native prøve, ikkje ferdig integrasjon i Studio. [Native UI-bevis](attestations/native-completion-ui-2026-11-07/README.md).

Fullføringsleverandøren avgrensar no også slutt-scopes: eldre lokale tilordningar, utypede parametre og løkkevariablar blir haldne i rett funksjon/blokk. Moderne fleirlinjeheaderar er regresjonstesta. VM-, native- og feature-kontrollane består. Dette rettar ei konkret lekkasje av lokale forslag mellom eldre funksjonar; det er ikkje full semantisk analyse eller ferdig Studio-autocomplete. [Scope-bevis](attestations/native-completion-scopes-2026-11-07/README.md).

Kodefullføringskjernen er no dokumentbasert i staden for tre hardkoda ord. Scope, parametre, strukturmedlemmer, skyggelegging og UTF-16-erstatningsområde består VM-, JSON-RPC-/CLI- og native-kontrollar. Native-kjernen har null uløyste/stubba kall, og feature-check består. Studio-grensesnittet er ikkje kopla til dette enno; importert semantikk og legacy-scopes gjenstår. [Fullføringsbevis og opne avvik](attestations/native-completion-2026-11-07/README.md).

Native filvelgere består no faktisk interaktiv avbryt-, opne- og lagringsflyt med Unicode-stiar. Dialogen opprettar ikkje lagringsfila; eksplisitt .no-skriving etter OK og bevaring av originalen er kontrollerte. Tekstbroen har også ei verifisert bytebasert NUL-retting med native før/etter-kontroll. Ny GUI/pthread-regresjon og feature-check består. [Dialog- og tekstbevis](attestations/native-gui-dialogs-2026-11-07/README.md).

Ny interaktiv integrasjon består: ein `.no`-hendelsesløkke behandlar ekte AppKit-tastaturhendelser og oppdaterer ei kopi av Studios dokumentmodell. To tastaturhendelser gir éi endring, korrekt Unicode, dirty-status og uendra baseline; prosessen avsluttar med exit 0 og tom stderr. Hovudtråd blir kontrollert ved kvart runtime-kall, og native menyer/hendelsesfristar bruker systemets faktiske run-loop-modus. [Hendelsesbevis og avgrensningar](attestations/native-gui-events-2026-11-07/README.md).

Siste framsteg: `std.appkit` og den ordinære ARM64-kompilatoren kan no byggje eit vanleg `.no`-program som opprettar NSApplication, NSWindow og NSTextView, set og les Unicode-tekst og lukkar ressursane. Faktisk kjøring består med null uløyste/stubba kall, exit 0 og tom stderr. Ein ekstra kjeldevariant brukar også den ekte pthread-klokka; den kombinerte tabellen med ni OS-importar består. Råbevis ligg i `build/gui-native/appkit-source*` og `appkit-pthread-*`. Den permanente kjeldeporten `tools/native_appkit_source_gate.no` kvalifiserer heile kjeda med eigne input-, kandidat- og kjeldehashar.

Denne permanente porten er no godkjend. [Arkivert kjeldekvalifisering](attestations/native-gui-2026-11-07/README.md) inneheld faktiske input, rå prosessresultat og tolv hashverifiserte kjeldekopiar. Debugger, semantisk kodefullføring og full Studio er framleis ikkje ferdige.

Innbindinga av desimalmodulen skriv no alltid faktisk NCB JSON. Ein eldre vertsserializer skreiv først binært innhald; kontrollen avdekte dette, og det gamle forsøket er bevart. Den retta JSON-kjeda består også 32/32 native dokumentkontrollar, med null uløyste/stubba kall. Regresjonen for inngangsbevaring og idempotens består. Det er denne JSON-kjeda (`studio-documents.complete-json.ncb.json`, `studio-documents-emit-json.log`, `studio-documents-json-run.*`) som følgjer normalvegen.

## Verifisert denne arbeidspakken

`platform/macos/appkit/backend.no` emitterer eit faktisk ARM64 Mach-O-program frå Norscode. Den separate, faste GUI-importprofilen brukar libSystems `dlopen` og `dlsym` til AppKit/Objective-C-runtime. Ingen Swift-, C- eller WebKit-kompilering er med. Den eksisterande pthread-importprofilen avviser framleis desse importane. Begge eksisterande Mach-O-importregresjonane består, 2/2 utan hopp.

AppKit-ABI-porten opprettar NSApplication, NSWindow, NSTextView, NSScrollView, NSMenu/NSMenuItem og NSOpenPanel. Han set NSRect gjennom ARM64 sine flyttalsregister, les editorverdien tilbake og kontrollerer Unicode-innsetjing. Porten krev exit 0, eksakt stdout-markør, tom stderr og stabile kjeldehashar. Godkjent bevis: `build/gui-native/appkit-gate-fbde77bf6114465ba209ec9b/`.

Den faktiske `.app`-prøven er òg kontrollert på skrivebordet: vindu og tekst er synlege, fysisk tekstinput endrar editoren, Cmd+A og Unicode-innliming fungerer, Cmd+Z gjenopprettar originalen og Cmd+Shift+Z gjer endringa om att. Native Avslutt-meny avsluttar prøven. Første kontroll avdekte manglande Rediger-meny; handlingane er lagde til og kontrollerte på nytt. Dette er ein backendprøve, ikkje ei erstatning for heile Studio.

Studio v50 i `/Users/jansteinar/NorscodeStudio-v39` brukar allereie Swift/AppKit utan WebKit. Språkets generelle `platform/macos/window-host` brukar framleis Swift/WebKit. Desse er ulike program. Studio-kjeldene og appen er ikkje endra i denne arbeidspakken.

## Desimalstubben

Den bevarte dokumentinputen frå Studio har no 32 kontrollar, ikkje berre dei tidlegare 24. Rå eldre NCB hadde 55 doble `builtin.`-prefiks; første emisjon avviste sju kall. Studio sin eksisterande, avgrensa normaliserar fjernar berre desse prefiksa. Normalisert input gav null uløyste, men framleis éin `desimaltall/1`-stubb i dagens ARM64-emitter.

`selfhost/nc_main.no` fletta berre desimalmodulen inn for Linux x86-64 ved bygg frå NCB, sjølv om ARM64-emitteren no har desimalkrokar. Innbindinga omfattar no også macOS ARM64. Etter faktisk innbinding får same dokumentprogram **uløyste=0, stubba=0**, og den nye native binæren består **32/32** med exit 0 og tom stderr. Input, komplette NCB, bygglogg og kjørelogg er bevarte under `build/gui-native/studio-documents*`. Dette verifiserer dokumentmodellen; heile Studio er ikkje kompilert eller godkjent.

## Opne krav

- Kople AppKit-backenden til køyrande `.no`-dokumentmodell, filoperasjonar, fleire faner og eksisterande Studio-funksjonar. Den første prøven emitterer eit fast vindu; den nye `std.appkit`-vegen kan styrast frå vanleg native `.no`, men er ikkje full Studio-runtime eller universell FFI.
- Kvalifisere faktiske opne-/lagredialogar, lukking med ulagrede bufferar, hendelsesdispatch, resizing, tilgjenge og ressurslivsløp.
- Implementere og sluttverifisere debugger, semantisk kodefullføring og Studio sin periodiske teikningsfeil. Eksisterande Studio-rapport held desse opne.
- Byggje og køyre begge Mac-arkitekturane. AppKit-prøven er berre ARM64; ingen universal- eller Intel-kvalifisering er hevda.
- Developer ID-signering, notarization og Gatekeeper på den endelege appen. Lokal `security find-identity -v -p codesigning` fann **0 gyldige identitetar**. Ad hoc Mach-O-signatur er ikkje Developer ID.

Streng kjeldesjekk består for backend, byggar, ABI-port, importlayout og desimalregresjon. Samla feature-check består no for sju berørte runtime-/kompilatorfiler, med aktiv flate og stage-0-kontroll. Porten støttar eksplisitt eksisterande absolutt `NC_NATIVE`, i samsvar med andre bygg-/testverktøy; standardvalet er framleis `bin/nc`. Tidlegare avvising fordi `bin/nc` mangla er bevart. Brukaren sine slettingar i `bin/` er ikkje reverserte, og ingen installert seed er promotert.

Apple sine ABI-krav krev korrekt faste argumentregister ved direkte Objective-C-dispatch; ein variadisk kallkonvensjon kan ikkje brukast ukritisk. Sjå [arkitekturforskjellar på Apple silicon](https://developer.apple.com/documentation/apple-silicon/addressing-architectural-differences-in-your-macos-code) og [NSApplication](https://developer.apple.com/documentation/appkit/nsapplication).
