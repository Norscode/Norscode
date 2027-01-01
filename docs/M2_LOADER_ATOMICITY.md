# M2: reload og JIT-frigjering

`selfhost/vm.no` lagrar JIT-kandidatar som `funksjonsnamn|verdislag`. Reload brukte tidlegare berre funksjonsnamnet ved frigjering. Dermed kunne både gamle JIT-handtak og senka operasjonar overleve reload. Ein klient i ein annan modul kan dessutan ha inlina den gamle modulfunksjonen.

Reload frigjer no heile JIT-registeret etter full preflight, før namespace og definisjonsgenerasjon blir endra. Det omfattar typa kandidatar, enno ikkje kompilerte kandidatar og inlina klientar. Registerobjektet blir behalde og tømt gjennom stadfesta frigjering, slik at aktive tolkeaktiveringar framleis peikar på rett register. JIT-senkinga godtek reine uttrykk og brukarkall, ikkje eit loader-builtin som kan utføre reload inne i eit aktivt JIT-uttrykk.

`vm_jit_free_entry` krev no `status=ferdig` frå backenden. Eit avvist svar kastar før den aktuelle registeroppføringa blir sletta. Dersom cleanup feilar etter at andre handtak er frigjevne, er dei stadfesta frigjevne oppføringane borte; attverande oppføringar står til retry. Gamle funksjonsdefinisjonar og modul-/definisjonsgenerasjon blir ikkje endra. Klienten kan rydde årsaka til feilen og prøve reload att. Dette er atomisk installasjon ved JIT-release-grensa, ikkje byteidentisk rollback av JIT-cachen.

`tests/test_vm_module_jit_reload.no` prøver typa og inlina cache, reelle kompilerte handtak, avvist frigjering av eit medvite ukjent testhandtak, delvis cleanup utan dangling registerhandtak, uendra gammal dispatch/generasjon og vellukka retry. Testen bruker SHA-256-godkjende pluginfiler; usignert lasting er av. Det ukjende handtaket er ei kontrollert ugyldig registeroppføring, ikkje ein simulert OS-/munmap- eller OOM-feil.

Allokeringsfeil, feil medan fleire kart blir skrivne ved commit, faktisk `munmap`-feil, konkurrerande reloadere, AOT-loaderparitet og andre plattformer er framleis opne krav. M2 er ikkje ferdig.
