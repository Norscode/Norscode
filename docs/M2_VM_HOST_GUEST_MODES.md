# Uavhengig modus for testvert og source-gjest

Pure-lanen kjører `vm_executor` og Norscode-VM-kilden som et program i verts-VM-en. Tidligere fikk både denne testverten og gjesteprogrammet `NORSCODE_VM_FAST=0` når testen krevde bokføring. Det ga dobbelt bokføring av interpreterens arbeid. Samme stakkinput traff både 120- og 300-sekundersgrenser på den ferske CLI-en.

Testløperen setter nå vertsmodus til `NORSCODE_VM_FAST=1` og sender den valgte gjestemodusen separat i `NORSCODE_VM_GUEST_FAST`. Executor leser dette etter lasting av input og før gjestens entry. Den ytre VM-en har allerede festet sin modus. Gjeste-VM-en initialiseres deretter med sin egen 0/1-verdi. VM-kilden, gjestens GC-/unwind-bokføring og standardgrensene på 10000 er uendret.

Bare tom verdi, `0` og `1` tillates. Tom verdi beholder eksisterende standalone-atferd via `NORSCODE_VM_FAST`; andre verdier avvises før gjeste-entry. Testløperens generelle barnemiljø maskerer et arvet gjesteflagg med tom verdi. Bare pure-lanen velger det eksplisitt. Feilmanifestets kviteliste bevarer begge modusene; vertsmodus skal ikke forveksles med effektiv gjestemodus ved diagnose.

Gjeldende callstack-prøve består med sin opprinnelige 120-sekundersgrense etter endringen. En separat port verifiserer faktiske instruksjonsmetrics i gjestemodus 0 og 1, standardgrensene på 10000 og avvisning av ugyldig gjestemodus. Det bevarte inputet fra 300-sekundersavviket består gjennom source-executoren på 14545 ms med gjestebokføring 0. Dette er samme gjesteinput med oppdatert executor, ikke et byteidentisk replay av den gamle host-payloaden.

Den første kontrollporten avviste to ellers vellykkede gjestekjøringer fordi forventningen ikke inkluderte tre faste `[vm] entry returned`-linjer fra denne vertsveien. Den korrigerte kontrollen aksepterer bare den eksakte gjestemarkøren alene eller med disse tre linjene. Uventet diagnostikk, manglende markør, stderr, signal eller timeout kan ikke gi grønt resultat.

Dette retter den observerte tidsbruken i dagens nested source-lane. Det er ikke en bevist årsak eller retting av historisk SIGBUS, og det lukker ikke M2 eller plattform-/sikkerhetskrav.

[Samlet fremdrift og bevis](attestations/m2-autonomous-completion-2026-11-05/README.md).
