# M0 – avhengighetsregister

Kartlagt 2026-10-28 mot `ad745b5` og lokal arbeidsflate. Dette er et eierskapsregister, ikke en runtime-attestasjon. «Kilde» og «binær» er separate bevisnivåer.

## Kjøre- og bygggraf

```text
bin/nc → dist/norscode_native (lokal macOS ARM64-binær)
  ├─ innebygd CLI/kompilator
  │    nc_main → kompiler → lexer_m1 → parser → compiler.semantic
  │                                  → compiler.ir_to_bytecode → NCB JSON
  ├─ bundler → imports / kildekompilering / generert modulcache
  ├─ vm → verdier / rammer / policy / scheduler / std / native ABI
  │        └─ native_gap → Norscode-implementasjoner → OS-primitiver
  ├─ bygg-native → codegen_prebuilt.vel
  │    ├─ hashverifisert prebuilt-codegen
  │    └─ tolket .no-codegen der målet tillater det (Windows feiler uten prebuilt)
  │         ├─ native_codegen_v2 → ELF x86-64 / PE x86-64
  │         └─ macho_arm64_codegen / elf_arm64_codegen → Mach-O / ELF ARM64
  └─ kildebaserte CLI-verktøy → process_runner → process_abi → OS
       ├─ nc_test / nc_test_parallel → payloadgenerator / compile / VM / native
       ├─ selfcompile_l5/l5b → source-only/fullhost-kandidat
       ├─ build_*_seed → native kandidat
       ├─ selfcompile_stage0_elf → Gen0/1/2/3 og fikspunkt
       ├─ package_release → Norscode arkiv / payload / checksums
       └─ install_release / CI-eiere / plattformdistribusjon
```

`tools/build_norscode_native.no` materialiserer en eksisterende seed eller nedlastet release etter smoke; det er **ikke** et bevis på ny selvkompilering. Den faktiske kandidatveien går gjennom materialisering av nc_main og native codegen. `tools/rebuild_seed_kandidat.no` kan gjenbruke filer bare fordi de finnes; et kaldt M3/M4-bygg må kontrollere dette eksplisitt.

`tools/m0_inventory.no` registrerer statiske bruk/importer-kanter fra nc_main, dens direkte CLI-dispatch, plattformcodegen og seed-/release-/CI-eiere. Den gjenbruker `codegen_prebuilt.bruk_modular`. Det er en kildebasert importleser, ikke bevis på hvilke embedded funksjoner en gitt seed faktisk kjører. Dynamiske kall, miljøvalgte verktøy, prosessstarter, OS-importer og CI-actions dekkes av tabellene nedenfor. Nye dynamiske ruter må oppdatere registeret.

## Implementasjonseiere og grense

| ID | Område / eier | Faktisk avhengighet og fallback | Klasse / videre kontroll |
| --- | --- | --- | --- |
| D01 | CLI: `selfhost/nc_main.no`, `bin/nc` | Innebygd kompilator/VM i dist; egne verktøy lastes fra disk. Lokal dist har annen hash enn committed macOS-stage0. | Bootstrap-input. Kildeproveniens og fikspunkt må bevises i M3/M4. |
| D02 | Kompilator: `selfhost/kompiler.no`, `lexer/lexer_m1.no`, `parser.no`, `compiler/semantic.no`, `compiler/ir_to_bytecode.no` | Ren `.no`; vanlig check er ikke streng typesjekk. `selfhost/lexer.no` er en annen, eldre implementasjon. | Norscode-eid kilde. M1 lukker feilsvelging/typesjekk og kilde/seed-avvik. |
| D03 | Bundle/cache: `selfhost/bundler.no`, `tools/materialize_runtime_payloads.no` | Genererte NCB-payloads, kilde-/payloadhash og modulcache. Noen seedkontrakter bruker fortsatt bootstrap/precompiled-stier. | Norscode-eid generator; artefakter er data. Kald oppstart og stale-/trust-flagg må testes i M3. |
| D04 | JSON: `selfhost/json.no`, `vm.json_parse_raw`, `std/json.no` | Native builtin med source-fallback; std-API har kompatibilitetsnormalisering. | M1: streng grammatikk, Unicode, typebevaring og lik validering. |
| D05 | VM/loader: `selfhost/vm.no`, `selfhost/bytecode_verifier.no` | NCB-instruksjoner, dynamiske funksjonsnavn, trust store, ABI og capability-dispatch. | Norscode-eid kilde; faktisk kodebane og loadernegativtester i M2/M3. |
| D06 | Native verdi/heap: `native_codegen_v2.no`, `macho_arm64_codegen.no`, `heap_layout.no`, `std/runtime_memory.no`, `std/runtime/allocator.no` | Generert maskinkode, mmap-/minneprimitiver og VM-eid heap. Ingen konklusjon om GC-paritet fra filnavn/statusstrenger alene. | Norscode/OS. Stress, relokering, pinning og OOM på hver kandidat i M2. |
| D07 | Stack/unwind: `selfhost/vm.no`, native codegen, `std/runtime_exception.no` | VM-rammer og emittert native kall-/exception-kode. | Norscode. Differensial cleanup/throw/return og suspendering i M2/M3. |
| D08 | Scheduler/tråder: `std/sched.no`, `std/tråd.no`, `std/native_gap.no`, `std/native_sys.no` | Kooperative futures og OS-/native trådprimitiver; implementasjon avhenger av generasjon og mål. | Norscode/OS. Deadlines, cancellation, contention og ekte plattformkjøring i M2/M4. |
| D09 | Filesystem: `std/runtime_filesystem.no`, `std/runtime_filesystem_native.no` | Versjonert builtin-ABI; Norscode-dispatch over dirents/stat/open/read/write/syscalls. | Norscode/OS. Symlink-/scope-/handlebevis og Windows-binding i M2/M4. |
| D10 | Prosess: `tools/process_runner.no`, `std/runtime/process_abi.no`, `std/native_gap.no` | Strukturert argv, miljø, pipes og tidsgrenser. `køyr_program` bruker `/usr/bin/env` for PATH-oppslag. | OS-grense; eksternt program må klassifiseres separat. M0-runner registrerer rå status/exit og stopptid. |
| D11 | Nettverk: `std/socket.no`, `std/native_gap.no`, `std/native_sys.no` | `network_operation` → Norscode-ruting → sockets/poll/kqueue/epoll/Windows-ABI. | Norscode/OS. Testavvik i network_scope skal diagnostiseres i M1/M2. |
| D12 | TLS/krypto: `std/tls13_session.no`, record/handshake/x509/kryptomoduler, `std/native_gap.no` | Kilden har ren Norscode TLS over sockets. `std/tls_http.no` og runtime_status omtaler også OpenSSL/systembackend. | Kildeimplementasjon finnes; ikke automatisk obligatorisk OpenSSL-avhengighet. M2 må attestere valgt backend på hver seed og forby stille overgangsadapter. |
| D13 | Database: `std/db.no` → `std/norsdb_db.no` og NorsDB-moduler | Normalmotor er NorsDB. `std/sqlite_adapter.no` og `std/pool.no:ny_sqlite` er eksplisitt valgfrie. | Norscode normalvei; valgfri ekstern kompatibilitetsflate holdes utenfor kvalifisering av kjernen. |
| D14 | Codegen-valg: `selfhost/native_execution/codegen_prebuilt.no` | .srchash/.depshash og kryssbyggenes .vertcg; manglende/stale kan gi tolket fallback på støttede mål. | Norscode. M0 registrerer status; M3/M4 krever forventet vei og ingen skjult fallback. |
| D15 | Kandidatbygg: `tools/build_x86_seed.no`, `build_arm64_seed.no`, `build_windows_seed.no`, `materialize_nc_main_fullhost_candidate.no` | Norscode-emittere og fullhost-NCB. Ressursbehov og gjenbruk av byggfiler påvirker beviset. | Norscode-kildevei. Ikke kjørt som fullbygg i M0. M3/M4 er porten. |
| D16 | Seed på Windows: `bootstrap/stage0/norscode-windows-x86_64.exe` | PE-importtabellen inneholder `api-ms-win-crt-*` for blant annet heap, runtime, stdio og string. | **Påvist C-runtime-avhengighet i committed bootstrap-binær.** M3/M4 må bygge og attestere CRT-fri PE før promotering. |
| D17 | Lokal og committed macOS-seed | Direkte load-kommando viser `/usr/lib/libSystem.B.dylib`. | Dokumentert OS-grense; ikke bevis på full call-graf eller fravær av alle dynamiske avhengigheter. M4 undersøker faktisk lasting/kjøring. |
| D18 | Linux-seed x86-64/ARM64 | `file` identifiserer begge som statisk linkede ELF uten section header. | Headerbevis, ikke kjørebevis. Ingen Linux-eksekvering i denne lokale macOS-baselinen. |
| D19 | Test: `tools/nc_test.no`, `nc_test_parallel.no`, `nc_test_oppdaging.no` | Native childprosesser, payloads/cache, lanevalg, unsupported-regler og timeout→skip i fast-lane. | Norscode-eid orkestrering. Full dekning og uventede skips er M1/M5-restanse. |
| D20 | Policy: `tools/no_c_python_active_surface.no`, `verify_norscode_surface_ownership.no`, `selfhost_phase0_verify.no` | Filsystem/Git-indeks, allowlist, kildeform- og binærkontroll. Omfang kan avvike mellom eierne. | Norscode. M0 avgrenser worktrees i active-surface; øvrig scope-/ytelsesavvik registreres, ikke skjules. |
| D21 | Release-preflight: `tools/release_preflight.no` | Git executable brukes for sporingskontroll; mange historiske kildeformkrav. | Eksternt utviklingsverktøy for repositorymetadata, ikke språkkompilering. M5 må skille kjørbar produktport fra gamle formkrav. |
| D22 | Pakking/installasjon: `tools/package_release.no`, `tools/install_release.no`, `std/zip.no` | Norscode fil-/arkiv-I/O og genererte runtime-payloads. | Norscode-kilde; ren installasjon, oppgradering og rollback verifiseres i M5. |
| D23 | macOS-vindusvert: `tools/build-macos-app.no`, `build-macos-window-host.no` | `swiftc` / `xcrun swiftc` bygger en Swift-host. | **Ekstern språkcompiler i desktop-produktvei.** M5 må erstatte verten med Norscode-eid OS-binding; ikke likestill Swift med signeringsverktøy. CLI kan vurderes separat, desktop kan ikke markeres 100 % før dette er løst. |
| D24 | macOS-pakke/signering: `package-macos-app.no`, `sign-macos-app.no`, `notarize-macos-app.no` | hdiutil/pkgbuild/codesign/xcrun notarytool/stapler. | Distribusjonsgrenser, ikke kompilatorkjerne. Krever eksplisitt scope/allowlist i M5. Ingen signering/publisering utført i M0. |
| D25 | CI: `.github/workflows/*.yml`, `tools/ci_shell_runner.no`, `ci_runtime_fileops.no` | Run-blokker bruker stage0 som custom shell; checkout/upload/download/provenance/release er GitHub Actions. | Norscode-jobblogikk med ekstern CI-/distribusjonsinfrastruktur. Actions bruker egne runtimer; «ingen Python/C i kjeden» må ikke feilaktig omtales som «GitHub inneholder ingen annen teknologi». |
| D26 | Docker-/plattformattestasjon: `tools/docker_runner.no`, plattform-workflows | Containerstart/ekstern runner for andre OS/arkitekturer og interop. | Verifikasjonsinfrastruktur; et grønt containersteg beviser ikke at verktøyene inne i containeren er Norscode-eide. Native vertsbygg kreves i M4. |

## Kilde og embedded versjon

Importinventaret lagrer SHA-256 for hver kilde i den kartlagte lukningen. Generasjonsmanifestet lagrer separate hashes for lokal dist og de fire seedene. M0 har ikke en kilde-til-embedded-funksjon-proveniens for alle eksisterende seedbinærer; dette er eksplisitt restanse B03, og registeret merker derfor kildeeierskap separat fra binærbevis.

## Eksisterende statuspåstander som må avstemmes

- `docs/MASTERPLAN_100_SELVSTENDIG.md` og `docs/SELVSTENDIGHET_SLUTTPLAN.md` har ulike ferdigkriterier og historiske avhukinger. De er oppgave-/historikkilder, ikke bevis for denne generasjonen.
- `docs/PRODUKSJON_HULL_PLAN.md` sier at kjernen i praksis er ferdig, men beskriver samtidig overgangsadaptere og runtimeavvik. Dette kan ikke erstatte faktisk avhengighetskontroll.
- `std/runtime_status.no` og `std/stdlib_status.no` inneholder selvrapportert status og til dels eldre OpenSSL-/SQLite-beskrivelser. De oppdateres i senere milepæler etter levende porter.
- `docs/05-development/RUNTIME_ARCHITECTURE.md` omtaler flere implementerte områder som fremtidige. Arkitekturdokumentasjonen må avstemmes i M5.

M0 fastslår ikke at alle gamle avhukinger er feil; den fastslår at bevis må knyttes til riktig binær, commit, mål og kjørevei.

Andre registrerte språk-/plattformflater:

| ID | Flate | Klassifisering og oppfølging |
| --- | --- | --- |
| D27 | `tools/install.ps1` | PowerShell-installasjon er en ekstern bootstrap-/distribusjonsflate. Må erstattes med Norscode-installatør eller avgrenses som eksplisitt førstegangslevering i M5; er ikke bevis på Norscode-eid kjøring. |
| D28 | `tools/startproject_templates/*/bin/nc` | Eksisterende shebang-/shellshims i genererte prosjekter. M5 må gi nye prosjekter en Norscode-eid startvei og verifisere kald bruk av malen. |
| D29 | Makefile, frontend/web-/editorressurser | Data, publiserte klientressurser og valgfrie integrasjoner må skilles fra programmer som bygger eller kjører Norscode. Eventuelle nødvendige verktøy fra disse flatene inn i normal kjede blokkerer M5. F0-rapport/allowlist er inventar, ikke automatisk godkjenning av 100 %-målet. |
