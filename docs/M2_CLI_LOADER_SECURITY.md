# M2 – loaderpolicy i native CLI

Oppfølging: den [nye CLI-kandidaten med modulvalidering](M2_CLI_PREFLIGHT_CANDIDATE.md) består en utvidet versjon av porten med 14 ugyldige reload-varianter og en ugyldig førstegangslast. Den gamle kandidaten nedenfor feiler den nye opcode-kontrollen som forventet. De opprinnelige 9/9-resultatene gjelder testvarianten bevart i den tidligere attestasjonen.

2026-10-30: den eksplisitte macOS ARM64 CLI-kandidaten består **9/9 steg** i `tools/m2_cli_loader_check.no`. Porten kompilerer tre plugins og en gjest fra `.no` til NCB JSON i et nytt område, kjører kontrakten i rask VM, skyggeheap-VM og vanlig `run`, og gjennomfører to negative kontroller. Dette kvalifiserer den Norscode-eide loaderen i den native CLI-ens innebygde VM. Det er ikke bygging eller kjøring av en separat AOT-pluginloader.

Kandidat: `build/m2/cli-candidate-9dff78bd4e173da236490aab/nc`, SHA-256 `c1d70b8c45e297dcd2ca9dfb188886a947dec9883fbad085e1a1abf04ef034b9`. Runtimekoden er uendret i dette delsteget; endringen er en streng kvalifiseringsport med reelle positive og negative kontroller. Ingen ny CLI-binær eller seed er promotert.

Kontrakten krever fungerende VM-loader uten skip og kontrollerer:

- Lasting, faktisk funksjonsdispatch, avvisning av dobbeltlast og hot-reload fra v1 til v2 med generasjon 1/2.
- Manipulert NCB med opprinnelig trust-hash, manglende trust-oppføring og feil ABI/format med gyldig trust-hash. Feilene må komme fra den forventede kontrollen; et vilkårlig unntak godtas ikke.
- Bevaring av forrige fungerende modul etter avvist reload, avvisning av manglende dependency og vellykket dispatch etter at dependency er aktiv.
- Avvisning av pluginens faktiske fillesing, tillatt lesing etter tildeling av `disk.read`, og ny avvisning etter tilbakekalling. En reload som ber om globalt nektet `disk.write` avvises uten å gi nye rettigheter.

Uten trust-store må den legitime første lasten feile. Med `NORSCODE_VM_ALLOW_UNSIGNED_MODULES=1` må gjestens forventning om avvisning av manipulert NCB feile. Disse to stegene har forventet exit 1; de tre positive gjestekjøringene krever exit 0, tom stderr og eksakt output med suksessmarkør og VM-ens eksisterende `entry returned`-linje. Timeout, skip og ekstra output avvises. Porten selv avslutter med exit 0.

Policyen setter både globale og målspesifikke capabilities til `env.read,disk.read`. Diskrot er arbeidsroten og `.` fordi plugin-fixturen leser `README.md` relativt. Kommandovariabler nullstilles for å hindre arvet kommandostyring. Trust-store og pluginfiler ligger i portens private kjøreområde; eksisterende `build/vm_plugin_*` overskrives ikke. Miljø, NCB, trust-store, prosesslogger og hasher bevares. [Attestasjon](attestations/m2-cli-loader-2026-10-30/README.md).

Feature-check og strict-check for tre filer samt portens egen test (1/1, ingen hopp) består. De eldre loader-røyktestene kan returnere «OK» uten VM-loader og brukes derfor ikke som dette beviset. Den nye porten tillater ingen slik reservevei.

SHA-256/trust-store er en lokal tillitskontrakt, ikke en offentlig nøkkelsignatur eller en uavhengig sikkerhetsgodkjenning. Vilkårlig manipulert opcode/funksjonslayout, atomisk reload ved alle dekodings-/installasjonsfeil, JIT-/ressursopprydding under last, andre native mål og separat AOT-loader er ikke kvalifisert her. M2 og samlet sikkerhets-/releaseport er fortsatt åpne.
