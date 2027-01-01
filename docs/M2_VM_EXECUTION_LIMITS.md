# VM-køyregrenser og kjeldepayload

VM-en validerer no `NORSCODE_VM_MAX_TAIL_CALLS` og `NORSCODE_VM_MAX_FRAMES` før runtime-init/reset endrar tilstand. Tom verdi gir uendra standard **10000**. Eksplisitte verdiar må vere kanoniske desimaltal **100..100000**; teikn, mellomrom, leiande nullar, verdiar utanfor området og svært lange tal blir avviste før konvertering. Tidlegare kunne feil bli ignorerte, og eksplisitte verdiar hadde inga øvre grense.

Begge grenser blir tekne som eitt oppsett per VM-køyring. Vanleg funksjonsinngang les ikkje miljøet på nytt. Eit eksplisitt reset les nytt oppsett; ugyldig reset bevarer gammal heap og grenser. Eksisterande metrics viser `tail_call_limit` og `frame_limit`, også i fast-modus. Grensene er ikkje ein garanti for minnebruk eller køyretid; ytre prosessgrenser gjeld framleis.

Testløparen sender no begge variablane eksplisitt til barna og tek dei med i den kvitelista feildiagnostikken. Direkte replay tek dei frå det bevarte manifestet og maskerer uvedkommande verdiar frå replay-forelderen.

## Korrekt bygging av source-payload

Payload-materialisering mangla eksplisitt `NORSCODE_VM_HOSTED=0`. Når forelderen ikkje hadde dette sett, kunne kompilering av vm_executor produsere berre `selfhost.vm.__module_init__`, medan VM-kalla vart delegerte til verten. Kildehash og normaliseringskontroll oppdaga ikkje dette.

Barnemiljøet krev no `NORSCODE_VM_HOSTED=0` og `NORSCODE_USE_PRECOMPILED_SELFHOST=0`. I tillegg krev alle produksjonsvurderingar dei rollespesifikke funksjonane `køyr_ncb`, `køyr_funksjon` og `vm_runtime_init`, med funksjonsobjekt og ikkje-tom kode. Standalone VM bruker `__main__.`; executor bruker `selfhost.vm.`. Kontrollen går før både trust-unntaket og kontroll av kjeldehash. Ein kjent hosted-stubb kan dermed ikkje passere berre fordi han har korrekt hash eller kjem frå ein stolt CI-artefakt.

Rollekontrollen er ein strukturkontroll av nødvendige funksjonar, ikkje eit bevis for vilkårleg bytekodeinnhald. Den nye runtime-porten kontrollerer faktisk tail-/frame-unwind, vidare køyring og avvising før entry i begge VM-vegar og VM-modusar.

[Bevis, forkasta løp og avgrensingar](attestations/m2-vm-limits-source-payload-2026-10-31/README.md).
