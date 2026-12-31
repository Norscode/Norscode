# M2 – full CLI med modulvalidering

2026-10-30: kandidaten `build/m2/cli-candidate-9c6c23cf91bea4b1a264a836/nc` er bygd med **null uløste kall og null stubber**, exit 0 og godkjent streng rapportport. Binæren er 25 069 465 byte med SHA-256 `fe8b0595488722b5d4e93aea785359ee6c1122bf079d5cc620dec1734d011f5d`.

Den består 9/9 steg i den utvidede loaderporten, 7/7 CLI-smoker og 13/13 signatursteg. Innebygd kompilator gjenskaper hele CLI-NCB-en byteidentisk etter hashkontroll, med exit 0 og tom stderr. NCB-en er 6 139 620 byte med SHA-256 `c42ed4a22bd7b09406d7e44ce4b90a6d35d45d3e38515ec6dbaddb3601bcf850`. Denne kjøringen kvalifiserer NCB-paritet. Et [binært fastpunkt er senere kvalifisert](M2_CLI_PREFLIGHT_FIXEDPOINT.md) med samme NCB og binær i neste generasjon.

En frisk tråd-/pool-regresjon består **6/6 steg** på samme kandidat: VM-tråder/synkronisering og ordinære native bygg/kjøringer av pthread- og pool-prøvene, inkludert automatisk callback-oppdagelse. Feature-check og strict-check for tre berørte port-/testfiler samt porttest 1/1 uten hopp er grønne. Ingen ny fullsuite eller godkjenning av andre plattformer hevdes.

Kandidaten er bygd fra dagens `selfhost/nc_main.no` og VM med `vm_module_prepare`, via NCB JSON og Norscode-eid ARM64-emisjon. Byggeren er den tidligere kvalifiserte kandidaten `build/m2/cli-candidate-9dff78bd4e173da236490aab/nc`; installert seed promoteres ikke av dette arbeidet.

Loaderporten `tools/m2_cli_loader_check.no` er utvidet slik at gjesten bruker `builtin.vm_module_load` og `builtin.vm_module_reload` i kandidatens innebygde VM. Gjesten importerer ikke `selfhost.vm` fra disk. Dermed kan en gammel innebygd loader ikke bli skjult av ny VM-kilde i arbeidskopien.

Fjorten manipulerte moduler får korrekte trust-hasher: ukjent opcode, manglende operand, tekst som kallantall, negativt CALL_VALUE-antall, manglende label, duplikat label, duplikate parametere, null code, ugyldig funksjonsdefinisjon, ugyldig entry, tvetydige funksjonsnavn, eierlisteskilletegn i funksjonsnavn, tomt funksjonskart og ugyldige captures. Alle reload-avvisninger må ha bestemt feiltekst og bevare fungerende v2-dispatch. En ugyldig førstegangslast må avvises, og samme modul-id må deretter kunne lastes med generasjon 1. Neste gyldige reload av demo må ha generasjon 3, slik at avviste reload-forsøk ikke har økt modulgenerasjonen.

Dette kommer i tillegg til trust-/formatkontroll, dependency- og capability-policy, tilbakekalling og negative trust-kontroller fra den tidligere porten. Gjesten kjøres i rask VM, skyggeheap-VM og vanlig `run`. Porten har fortsatt ni prosess-steg; antallet gjesteasserts er utvidet.

Den tidligere kandidaten feiler den utvidede porten med `venta [ukjent opcode] fekk []`: den aksepterer den korrekt hashede modulen ved reload. Dette er en forventet rød kontroll, ikke et bestått resultat. [Attestasjon](attestations/m2-cli-preflight-2026-10-30/README.md).

Avgrensningen fra [modulvalideringen](M2_MODULE_PREFLIGHT.md) gjelder fortsatt: strukturell forhåndsvalidering er ikke komplett stack-/kontrollflytanalyse eller en garanti ved OOM, JIT-frigjøring og commit-feil. Andre OS/native mål, samlet M2-/CI-/releasekvalifisering og seedpromotering er separate porter.
