# M0 – etterprøvbar baseline

Dato: 2026-10-28. M0 er kartlegging, verktøy og dokumentert utgangspunkt. **Baseline er rød; prosjektet er ikke godkjent som 100 % Norscode.**

Kildegrunnlag er `ad745b5acb5aaee1595a54aaa7f7fd5d245e7ce0` pluss M0-endringene i arbeidsflaten. Ingen seed er bygd om, promotert eller publisert. Eksisterende brukerfiler, arkiv og andre worktrees er beholdt.

## Leveranser

- `tools/m0_inventory.no`: regenererbar statisk importgraf, kildehashar, prebuilt-codegen-status og lesing av Windows-seedens PE-importtabell.
- `tools/m0_baseline.no`: Norscode-eid kjøring av policy, seed-smoke, feature-check, fase-0, regresjonsutvalg og fast/slow-laner. Hvert steg får rålogger, status, exitkode og tidsgrense. Feil og timeout gir ikke-null exit; resten av baselinen kan likevel samles.
- Worktree-avgrensning i active-surface og eierskapskontrollen, med atferdstest. `.worktrees/` og `.claude/worktrees/` undersøkes som egne checkouts. Andre filer i `.claude/` beholdes i kontrollen. Git-sporede filer under worktree-prefiksene er fortsatt med i hovedrepoets active-surface-kontroller.
- [Avhengighetsregister](M0_AVHENGIGHETER.md) med 29 klassifiserte områder, kildeeiere, OS-grenser, overgangsflater og konkrete oppfølgingsporter.
- Bevis under [attestations/m0-2026-10-28/](attestations/m0-2026-10-28/README.md): generasjonsmanifest, statisk graf, kildehashar, binærimporter, baseline- og etterkontrolllogger.

## Generasjonen som faktisk ble undersøkt

| Artefakt | SHA-256 |
| --- | --- |
| Lokal `dist/norscode_native` | `21f16a2d679552d610aa3179b92e67bbae5c15886a26feec11279640117930db` |
| Committed macOS ARM64-seed | `b3e968beb043d99c74d745b726fa964c5c50d9cca1008c75c27d83a0b975d079` |
| Committed Linux x86-64-seed | `c5ed97193d613e4a0cf1716acc4d3e0dccde62f4dc786b25965c87af94defb42` |
| Committed Linux ARM64-seed | `6c5f8c2bbc1d359b93ae247f73f51b2312807357a3989c58ad2d7ba81d38e277` |
| Committed Windows x86-64-seed | `b772f89c1abd6defe86e2f235b2ce3006f49cf90065898ea62fc49c9d3041d6e` |

Alle fire committed seedhashar samsvarer med `bootstrap/stage0/SHA256SUMS`. Lokal dist er en annen generasjon enn macOS-seeden; den kan ikke gis seedens proveniens bare fordi begge kjører. Kildecommit for selve byggingen av disse eksisterende binærene er ikke attestert på nytt i M0.

Den endelige statiske grafen har **162 kilder, 321 importkanter og 0 uløste statiske importer**. Grafen er ikke en dynamisk call-graf eller en uttømmende kontroll av alle filer i repositoryet.

## Plattformmatrise

| Mål | Fil-/avhengighetsbevis i M0 | Lokal prebuilt-codegen fra macOS | Kjøring i denne baselinen |
| --- | --- | --- | --- |
| macOS ARM64 | Mach-O, direkte dylib-load: libSystem; lokal dist og committed seed har ulike hashar | Fersk ifølge kilde-/avhengighetshash | Lokal CLI, tester og committed seed-smoke kjørt |
| Linux x86-64 | Statisk ELF ifølge filheader | Fersk ifølge kilde-/avhengighetshash | Ikke kjørt på Linux |
| Linux ARM64 | Statisk ELF ifølge filheader | Mangler; Norscode-kilde/codegen finnes | Ikke kjørt på Linux |
| Windows x86-64 | PE-importtabell har api-ms-win-crt-*; CRT-fri-kontrollen feiler | Mangler; Windows tillater ikke tolket fallback fra denne verten | Ikke kjørt på Windows |

M0 sjekker ikke alle host/target-kombinasjoner, og header-/hashkontroll beviser ikke at et helt mål virker. Windows-CRT er et faktisk binærfunn. Manglende kryss-codegen på macOS er en lokal byggveibegrensning, ikke bevis på at en Windows-/Linux-vert mangler implementasjonen.

## Baselinekjøringer

Den samlede kjøringen bruker 120 sekunder per policy/seed/fase-0-steg og 180 sekunder per feature-/regresjons-/testlane. Individuelle tester bruker 30 sekunder i fast-lane og 60 sekunder i slow-lane. Dette er et avgrenset M0-utgangspunkt, ikke et fullsuite-bevis. En avbrutt lane har ukjent sluttotal og blir aldri rapportert som grønn eller som 0 feil.

| Kontroll | Resultat | Tolkning |
| --- | --- | --- |
| Statiske importer og kildehashar | 162 kilder, 321 kanter, 0 uløste | Kartlagt lukking; ikke dynamisk attestasjon |
| Direkte active-surface | timeout, exit 124 ved 120 s | Delrapport viser reelle policyavvik; ikke godkjent |
| Committed seed isolert | exit 0 | Smoke består med deaktivert PATH/CC; ikke full selvhosting |
| Feature-check, etterkontroll | exit 1 etter ca. 191 s, grense 240 s | Fullførte policykontrollen med feil; de etterfølgende fil-/seedstegene ble ikke nådd |
| Fase-0, etterkontroll | exit 1 etter ca. 1,3 s | Eierskapsavvik uten worktree-treff; reelle avvik er bevart |
| Regresjonsutvalg | 7 bestått, 1 feil, 0 hoppet over; totalt 8 | network_scope feiler |
| Endelige policy-/eierskapstester | 5 bestått, 0 feil, 0 hoppet over | Worktree-avgrensning og eksisterende policykontrakter består |
| Streng sjekk av fem endrede/tilførte `.no`-filer | exit 0 for hver | Kildekontroll består |
| Fast-lane | timeout, exit 124 ved 180 s | 120 synlige OK-linjer og 2 eksplisitte skip-linjer; sluttotal og samlet skip-tall ukjent |
| Slow-lane | timeout, exit 124 ved 180 s | 147 synlige OK-linjer og 3 eksplisitte skip-linjer; sluttotal og samlet skip-tall ukjent |

Synlige OK-/skip-linjer er bare opptelling av mottatt delrapport. Lane-filtrerte tester kan telle som skip uten egen linje; tallene over er derfor ikke full teststatistikk. Den samlede runneren sluttet med exit 1 og seks feilede/ufullførte steg av sju.

Etter selve worktree-endringene bestod fem målrettede policy-/eierskapstester. Endrede `.no`-filer ble kontrollert med `nc check --strict`. Nettverkstesten inngår i det separate åttetestutvalget og er fortsatt et uforklart runtime-/miljøavvik.

Arbeidet ble gjort inkrementelt. Første innsamling avdekket også `.claude/worktrees`; den ble avbrutt og erstattet. Den samlede baselinen beholdes som en målt arbeidsflateobservasjon, og etterkontrollene dokumenterer siste versjon av policy-/eierskapsendringene. Endelige kildehashar ligger separat i bevismappen. Ingen av kjøringene omtales som en ren, committet releasegenerasjon.

## Restanser, sortert etter hva de blokkerer

| ID | Prioritet / milepæl | Konkret restanse | Lukkeport |
| --- | --- | --- | --- |
| B01 | P1 / M1 | Policy avviser lokale `.py` under `arkiv/`, C-fixtures under tests/fixtures og shell-/backupfiler utenfor godkjent archive-flate. Filene er ikke endret eller flyttet i M0. | Kartlegg eierskap/import før opprydding; aktiv flate og feature-check skal fullføre med exit 0 uten nye unntak. |
| B02 | P1 / M1 | Selfhost-JSON har kjente grammatikk- og Unicode-feil; streng typesjekker svelger interne feil. | Felles negativ-/Unicode-corpus og intern feil skal feile lukket. |
| B03 | P1 / M3–M4 | Lokal dist og committed macOS-seed er forskjellige; full kilde-til-binær-proveniens og fikspunkt er ikke målt her. | Kald kandidat fra aktuell kilde, S2==S3 og samme generasjons testbevis. |
| B04 | P1 / M3–M4 | Committed Windows-seed har C-runtime-importer. | Norscode-bygd CRT-fri PE, importtabellkontroll og ekte Windows-test før promotering. |
| B05 | P1 / M1–M2 | test_vm_network_scope feiler i eksplisitt kjøring; loggen angir ikke hvilket trinn/ABI-resultat som avviker. | Instrumentert test med forventet scope, OS-/sandboxstatus og faktisk listen/close-resultat. |
| B06 | P1 / M1–M5 | Fast/slow har ikke fullført innen M0-grensene; timeout/skip og ikke-blokkerende CI-laner svekker fullsuite-påstander. | Fullfør lane/shards med forventet testinventar, alle skips begrunnet og påkrevde steg blokkerende. |
| B07 | P1 / M5 | macOS-desktop krever swiftc; installasjons-/malflater har PowerShell og shellshims. | Norscode-eide erstatninger og ren installasjon/nytt prosjekt. Ekstern språkcompiler er ikke en signeringsgrense. |
| B08 | P2 / M3 | Kryss-codegen fra macOS til Linux ARM64 og Windows mangler lokalt. | Bygg/pinn korrekt vert/mål-kandidat, eller verifiser den deklarerte native vertsveien på målplattformen. |
| B09 | P2 / M2–M4 | Valgt TLS-/DB-/tråd-/GC-backend er ikke dynamisk attestert på hver binær og plattform. | Atferdstester og avhengighetsbevis for faktiske kandidater; statusstrenger er ikke tilstrekkelig. |
| B10 | P2 / M1 | Policykjøringen er tung og første direkte active-surface nådde tidsgrensen før ferdig rapport. | Profilér/avgrens faktisk aktiv flate og behold sporede distribusjonsfiler; ingen skjult ignorering av reelle avvik. |
| B11 | P2 / M5 | Eldre planer og runtime_status beskriver ulike generasjoner/modenhetsnivåer; tillatte OS-/CI-/signeringsgrenser må samles. | Samme manifest og levende bevis styrer README, statusmatriser og releasekriterier. |

## Kjør M0 igjen

```sh
./bin/nc run tools/m0_inventory.no
NORSCODE_M0_COMMIT=<40-tegns-kildecommit> ./bin/nc run tools/m0_baseline.no
```

Hver kjøring lager en ny mappe under `build/m0/`. Commitverdien er operatørmetadata; kildehashene må følge med når arbeidsflaten er endret.

For et enkelt steg settes `NORSCODE_M0_STEG` til `active-surface`, `verify-seed`, `feature-check`, `phase0`, `regression`, `fast` eller `slow`. `NORSCODE_M0_TIMEOUT_MS` kan gi en større ytre grense. Et enkelt grønt steg godkjenner ikke resten av baselinen. Ingen av verktøyene promoterer stage0 eller publiserer noe.

## M0-porten

M0 kan lukkes som kartlegging når registeret, generasjonsidentitetene, kjøringene og restansene er bevart. De røde portene følger videre som B01–B11 og blokkerer senere kvalifisering. M1 starter med reelle policyavvik og korrekthetsfeil; M3/M4 må fortsatt bevise selvhosting og plattformparitet.
