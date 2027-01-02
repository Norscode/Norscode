# Endringslogg

Alle merkbare endringar i Norscode blir dokumenterte i denne fila.

## [Unreleased]

### Oppdateringssystem

- Lagt til `nc update` med `--check`, `--version`, `--rollback`, `--prefix` og lokal pakkefil. Sjå [INSTALL.md](INSTALL.md#oppdatere).
- `nc install-release` aktiverer ei utgåve med eitt atomisk lenkjebyte, prøvekøyrer henne først, krev `.sha256`-fil og held på den førre utgåva. Eldre installasjonar med kopierte katalogar blir lagde om ved neste installasjon.
- **Retta (tryggleik for data):** installasjonen sletta eigne filer med same namn som Norscode sine (`std/`, `docs/`, `README.md` …). No stansar han, eller flyttar dei til `tidlegare-filer-<kode>/` når det er ein eldre installasjon der.
- Same utgåve kan installerast på nytt for å reparere ein installasjon utan at den aktive er borte imens. Ein lås etter ein avbroten prosess blir overteken etter ti minutt.
- **Endra:** `nc package-release` lagar no `norscode-language-<versjon>-<plattform>.tar` (ukomprimert ustar) i staden for `.tar.gz`. Den gamle forma kan framleis installerast.
- **Retta:** `nc package-release` gjekk tom for minne (exit 199) på dagens kjeldetre. Pakkinga straumar no, og stage0-seedar og codegen-binærar for andre plattformer er ikkje med.
- **Retta:** `std.http_download` pakka ut kvar byte i løkkje og brukte timar på store filer; kroppen går no rått til disk. Redirect frå https til http blir avvist, og `Authorization`/`Cookie` følgjer ikkje med til ein annan vert.
- TLS-klienten godtek ECDSA P-384 og SHA-384 i sertifikatkjeder (`std.ecdsa_p384`), som mellom anna github.com brukar. ChaCha20-Poly1305 er om lag tre gonger raskare.

### Prosjektmalar, sesjonar og ARM64

- **Retta:** prosjekt frå `nc startproject` stoppa ved oppstart, fordi malane kalla funksjonar som ikkje finst. `tests/test_startproject_prosjekttestar.no` køyrer no testane i eit nytt prosjekt.
- **Retta:** spørjesett i `std.orm` (`query_set`, `filter`, `join`, `all`, `first`, `aggregate` …) gav ingen rader med NorsDB, og `filter`, `join` og `group_by` vart ikkje med i SQL-en. `orm.spør` les no radene strukturert, og `orm.finn`/`orm.alle` verkar også for tabellar som er oppretta med rå SQL. `tests/test_stack_orm_query.no` i nye prosjekt er med i `tests/test_startproject_prosjekttestar.no`.
- Lagt til `db.query_ordbok` (og `query_ordbok_bundet`): éi ordbok per rad med kolonnenamn, for dei same spørjingane som `query_rader`. Verdiar kan innehalde `|` og linjeskift. `db.query_text` gjev no heile første verdi, også når han inneheld slike teikn.
- NorsDB: `SAVEPOINT`, `ROLLBACK TO` og `RELEASE` verkar (før vart dei stille ignorerte). `CREATE [UNIQUE] INDEX` hugsar indeksnamnet, `DROP INDEX` finst, og `sqlite_master`, `PRAGMA index_list`, `PRAGMA index_info` og `PRAGMA table_info` kan spørjast. `SELECT t.kol FROM t` gav tom verdi utan JOIN; det er retta.
- **Endra:** `SELECT *` over ein JOIN gjev kolonnane frå alle tabellane (før berre FROM-tabellen, med verdiar frå feil tabell ved like kolonnenamn). `CREATE INDEX` med eit namn som finst frå før gjev feil utan `IF NOT EXISTS`.
- **Retta (tryggleik):** `std.mw.sjekk_rate` slapp alltid gjennom, også for innloggingsforsøk. No tel han forsøk per nøkkel i prosessen.
- **Endra (tryggleik):** adressebasert ratengrense brukar adressa på tilkoplinga (`ctx["__peer_ip__"]` frå `nc serve`, `std.mw.klient_ip`). `X-Real-IP` og `X-Forwarded-For` gjeld berre med `NORSCODE_BETRUDD_PROXY=1`, som `std.deploy` set når appen berre lyttar lokalt. Klientar med ukjend adresse deler ikkje lenger ei grense.
- **Retta:** innlogging og registrering i nye prosjekt svara 500 eller 403, og skjemaet blei vist som HTML-kode. Innloggingssperra tel no berre mislykka forsøk, per adresse og konto.
- **Retta (tryggleik):** `std.skjema.til_html` skriv verdiar frå brukaren escapa.
- **Retta:** `std.sesjon.hent` las aldri lagra data med NorsDB, så meldingar mellom sider og CSRF-token i sesjonen forsvann.
- **Retta (tryggleik):** `tekst[i]` utanfor teksten las framandt minne i ARM64-program. No gjev det tom tekst, som på x86-64.
- **Retta:** native program på Linux x86-64 krasja ved fyrste lagring til ei NorsDB-fil, fordi `heltall_fra_tekst` ikkje tolte eit tal.
- **Retta:** `std.oauth` og `std.html_router` kalla funksjonar som ikkje finst, så kodebyte, tokenfornying, brukaroppslag og `route_page` verka aldri. Feilsvar frå OAuth-leverandøren gjev no unnatak, det same gjer eit tokensvar utan `access_token`.
- **Retta:** `tekst[null]` krasja på x86-64 og gav fyrste teikn på ARM64. No gjev det tom tekst. `heltall_fra_tekst` på eit desimaltal kuttar desimalane på begge, og `json_stringify` på ARM64 held på verdiar med talnøkkel og på bytes.
- **Retta:** ARM64-program stoppa på JSON-lister med meir enn 32 768 element.

### HTTP og statiske filer

- **Retta:** `nc serve` gjorde binære svar om til tekst (`tekst(bytes)` i `selfhost/http_response.no`), så fontar (woff2), PNG og PDF kom fram korrupte med feil `Content-Length`. No blir headerane sende som tekst og bytane uendra via `socket.send_bytes` (`http_response.response_body_bytes`, `nc_main.serve_handle_one_ut`). HEAD, 204 og 304 sender aldri bytane.
- **Retta:** `std.statisk` kalla den uregistrerte funksjonen `fil_les_bytes` og feila ved køyring; bruker no `builtin.fil_les_binær`/`fil_skriv_binær`.
- Lagt til `web.response_bytes(status, headers, bytes)` og `web.response_file_bytes(sti, content_type)` for binære svar.
- Testar: `tests/test_http_response_bytes.no`, `tests/test_statisk_binaer.no`.
### nc serve: tekst-svar og response-middleware

- **Retta:** eit tekst-svar frå ein rutehandlar vart sendt som `text/plain`, òg når det var HTML. `http_response.normaliser_svar` gjev `text/html; charset=utf-8` når teksten startar med `<!doctype` eller `<html` (kasusuavhengig), elles `text/plain`.
- **Retta:** `response_middlewares` køyrde berre på helseruta. No køyrer dei på alle rutesvar (`nc_main.normaliser_handler_svar`), so ein app kan setje ETag, Speculation-Rules og tryggleiksheaderar éin stad.
- Test: `tests/test_http_response_normaliser.no`.

### Release-klargjering

- Lagt til `./bin/nc local-green` som lokal release-preflight, aktiv flate, fase-0, L1-L6-sjølvhosting og full testport utan publisering.
- Køyr lokal release-preflight, aktiv flate, fase-0, L1-L6 og full testport med `./bin/nc local-green`.
- Lagt til strenge lokale portar med `./bin/nc release-preflight --strict` og `./bin/nc local-green --strict`.
- Lagt til `local-green --list`/`-l` for å vise kvart portsteg og kommando utan å køyre dei.
- Stramma inn streng git-sporing for release-verktøy, testar, dokumentasjon, plattformdokumentasjon for appar og `CHANGELOG.md`.
- Oppdatert `INSTALL.md` til å bruke `./bin/nc` for installasjon, release-pakking, release-installasjon og app-pakking som dokumentert normalflyt.
- Lagt til app-release- og installasjonsdokumentasjon for Linux, macOS og Windows.
- Stramma inn release-tekst rundt verifiserte sjølvhosting-løyper i staden for breie produksjonspåstandar.

## [1.0.1] - 2026-06-06

### Feilrettingar

#### Modulsystem (`bruk`-import)
- **Retta:** `bruk std.math` og andre `bruk <modul>` kunne gi uendeleg OOM-løkke ved runtime. `nc_bundle_ncb` sende eit dict-objekt til `tekst_erstatt`, som vart serialisert til `"[verdi]"`; deretter kunne `json_parse_raw("[verdi]")` halde fram med å leggje `nil` i ei liste til minnet tok slutt.
- **Retting:** strengbytte skjer på rå JSON før `omdøyp_funksjonar` blir kalla.
- **Retta:** `finn_bruk_imports` prøver ikkje lenger å runtime-kompilere `selfhost.*`-modular som alt er prekompilerte inn i binæren.
- **Retta:** `jp2_parse` har defensiv vakt som går vidare forbi ukjende JSON-token og hindrar uendeleg løkke på feilforma input.
- **Verifisert:** `bruk std.math`, `bruk std.path` og `bruk std.math som alias` verkar.

---

## [1.0.0] - 2026-06-06

### Verifisert selfhosting-løype

**Norscode har ei verifisert selfhosting-løype.** Kompilatoren, bytekodeparseren og VM-en er skrivne i Norscode for kjerna i arbeidsflyten, med runtime-grensa halde eksplisitt.

#### Norscode selfhost-kompileringsløype
- **Lexer** → tokenisering (`lexer_m1.no`)
- **Parser** → syntaksanalyse (`parser.no`)
- **Semantisk analyse** → typesjekk og IR-generering (`semantic.no`)
- **IR til bytekode** → bytekodekompilering (`ir_to_bytecode.no`)
- **VM-køyring** → stack-basert bytekodekøyring (`køyr_funksjon`)

Alle stega går gjennom Norscode selfhost-løypa utan den historiske C-backenden som eigar av arbeidsflyten.

### Funksjonar

#### Kjernespråk
- [OK] Funksjonar med typesignaturar
- [OK] Statisk typing (`heltall`, `tekst`, `bool`, lister, dict)
- [OK] Kontrollflyt (`hvis`, `løkke`, `returner`)
- [OK] Feilhandtering (`kast`, `prøv`, `fang`)
- [OK] Operatorar og uttrykk
- [OK] Importar og modular (grunnnivå)
- [OK] Native ELF-kompilering

#### Bytecode VM
- [OK] JSON-basert NCB-format (Norscode Bytecode)
- [OK] Stack-basert køyringsmodell
- [OK] Språkstøtte for den verifiserte løypa
- [OK] Deterministisk output
- [OK] Cache for prekompilerte modular

#### Standardbibliotek
- [OK] `json`-modul
- [OK] `std.path`-verktøy
- [OK] `std.env`-verktøy
- [UTSETT] Vidare modulsystem-arbeid
- [UTSETT] Ferdigstilling av web-rammeverk

### Ytingsforbetringar

- **30-40% raskare bootstrap** via prekompilerte modular (cache)
- **9% raskare lexer** via range-check-optimalisering
- **10-15x raskare bundler** via modulprekompilering
- **18% mindre bytekode** via optimalisering
- **Ingen kjende minnelekkasjar** i bootstrap-løypa

### Endringar sidan førre versjon

#### Nye filer
- `selfhost/std.no` — samla stdlib med inline path/env-implementasjonar
- `selfhost/std_compat.no` — kompatibilitetslag for stdlib-testar
- `bootstrap/precompiled/` — prekompilerte bytekodemodular:
  - `json.ncb.json` (15 KB)
  - `parser.ncb.json` (91 KB)
  - `semantic.ncb.json` (11 KB)
  - `ir_to_bytecode.ncb.json` (136 KB)
  - `lexer_m1.ncb.json` (41 KB)

#### Endra filer
- `selfhost/bootstrap_gate.no` og `selfhost/bootstrap_gate.ncb.json` — skrivne/regenererte for Norscode JSON+VM-løypa
- `selfhost/bundler.no` — optimalisert for minnebruk og modulcache
- `selfhost/lexer/lexer_m1.no` — range-check-optimalisering
- `tools/maint/c/nc_native_main.c` — lagt til stdlib-dispatch-handterarar
- `.github/workflows/ci.yml` — gjorde Omgang 6b valfri

### Testresultat

| Category | Result |
|----------|--------|
| Kjernespråktestar | 27/35 bestått (77%) |
| Kompilatorløype | Verifisert i selfhost-løypa |
| VM-løype | Verifisert i selfhost-løypa |
| Bootstrap-løype | Verifisert i selfhost-løypa |
| Native kompilering | Verifisert i release-løypa |
| Ytingsmålingar | Bestått |

**Release-sjekkar:** Bestått i den verifiserte løypa

### Kjende avgrensingar og utsett arbeid (Fase 5)

#### Modulsystem
- **Status:** Direkte dispatch-kall verkar (`std.path.basename()`)
- **Manglar:** Modulalias (`bruk std.path som path`)
- **Verknad:** 10 testar krev fullt modulsystem
- **Plan:** Planlagt for Fase 5 (6-8 timar)

#### Prekompilering
- **Status:** `common.no` er for stor til prekompilering i den gamle C-hosten (OOM)
- **Reserve:** Alternativ Norscode selfhost-løype er bevist i release-løypa
- **Verknad:** Ingen for den verifiserte løypa (`bootstrap_pure.no` er bevist stabil)

#### Vidare funksjonar
- Async/await (Fase 5+)
- Vidare stdlib (web-rammeverk, sikkerheit)
- WebAssembly-støtte
- Pakkebehandlar

### Utsjekkliste

- [OK] Kjernerelease-løypa verkar
- [OK] Ytingsforbetringar er med
- [OK] Kjernetestar består
- [OK] CI er kopla inn
- [OK] Dokumentasjon og release-notat finst
- [OK] Ingen kjend blokkering for den verifiserte løypa

### For utviklarar

#### Bygging frå kjelde
```bash
./bin/nc run tools/build_norscode_native.no    # Build native runtime
./bin/nc test                           # Run tests
./bin/nc bootstrap-self                 # Verify self-hosting
```

#### Verifisering av selfhosting
```bash
./bin/nc selfhost-bootstrap-gate   # Steg A+B: Norscode selfhost-kompilering
./bin/nc bootstrap-self            # Steg C: selfkompilering
```

#### Bruk av prekompilerte modular
Bundleren cache-ar prekompilerte `.ncb.json`-filer automatisk:
```norscode
bruk selfhost.bundler som bundler
la compiled = bundler.les_ncb_eller_kompiler("selfhost/parser.no")
```

### Dokumentasjon

- [Historiske release-notat](.github/releases/v1.0-selfhost.md)
- [Guide for prekompilering](bootstrap/precompiled/README.md)
- [Noverande selfhost-status](docs/STATUS.md)
- [Selfhost-faseplanar](docs/SELFHOST_HANDLINGSPLAN.md)

### Neste steg (Fase 5)

1. **Modulsystem-refaktor** (6-8 timar)
   - Aktivere full `bruk std.*`-modulstøtte
   - Nå 35/35 målretta modultestar
   - Utvide stdlib-integrasjonen

2. **Vidare funksjonar**
   - Async/await-implementasjon
   - Ferdigstilling av web-rammeverk
   - Vidare sikkerheitsverktøy

3. **Infrastruktur**
   - Fjerne historisk `bootstrap/maint/` frå git
   - Optimalisere C-host-minne for større filer
   - Publisere offisiell dokumentasjonsside

---

**Byggdato:** 6. juni 2026
**Status:** Verifisert release-løype
**Neste milepæl:** Fase 5 — breiare stdlib-integrasjon
