# M2 – samlet scheduler-livssyklus

Oppfølging: siste schedulerkilder er nå også bakt inn i [ny full CLI med binært fastpunkt](M2_NATIVE_CODEGEN.md). Den opprinnelige livssyklus-/nettverkskvalifiseringen nedenfor har egen proveniens.

2026-10-30: hele M2-schedulerutvalget består 14/14 i kilde-VM, åtte scheduler-regresjoner består også med skyggeheap, og samlet native ARM64-fixture består med alle fire markører, exit 0, tom stderr og `uløyste=0 stubba=0`. Feature-/strict-check for seks filer og to porttester er grønne. [Attestasjon og rålogger](attestations/m2-scheduler-package-2026-10-30/README.md).

Arbeidspakken samler event-reentrans, poll-reentrans, kansellering, permanent shutdown og nettverksregresjoner mot samme scheduler-kilde.

Et event fjernes nå fra køen og får future-status `kjorer` før callbacken kjøres. Nestet `run_ferdig` kan dermed ikke kjøre samme event på nytt. En kjørende event-callback kan ikke kanselleres som om den fortsatt ventet. Normal fullføring og feil avslutter fortsatt future-en.

En aktiv I/O-registrering merkes `polling` under callbacken. Nestet polling hopper over denne registreringen. Etter ventende resultat blir den aktiv igjen. Hvis callbacken kansellerer seg selv eller stenger scheduleren, oppdager ytre poll at registreringen er fjernet og overskriver ikke det terminale utfallet.

Den nye `sched.shutdown(s)` stenger for nytt arbeid før cleanup. Den kansellerer ventende futures, avslutter kjørende futures med `ShutdownFeil`, fjerner events og I/O og tåler gjentatt eller nestet shutdown. Terminale resultater bevares. Cleanup-unntak forhindrer ikke videre tømming. Etter stenging avvises nye events, futures, oppgaver og I/O-registreringer, og `start` returnerer usann. `stopp/start` beholder pause/gjenopptaking før permanent stenging. Shutdown avbryter ikke synkron brukerkode som allerede kjører; et senere callback-resultat kan ikke endre den avsluttede future-en. Socket-eierskap er uendret.

`test_m2_scheduler_lifecycle.no` kontrollerer nestet event-loop, shutdown inne i event-callback, nestet polling, kansellering og shutdown fra poll-callback, blandet kø med løs future, bevart ferdigresultat og cleanup som både forsøker nytt arbeid, gjentar shutdown og kaster. Den er registrert sammen med tidligere cleanup-prøver og øvrige scheduler-regresjoner i M2-kildeporten.

Native-fixturen `tools/fixtures/m2_scheduler_package.no` kjører denne prøven, 128 KiB toveis TCP med faktisk mottrykk/cancel/timeout og tre forbindelser med peer-lukking under ventende skriving. Porten krever alle fire stdout-markører i riktig rekkefølge; bare sluttmarkøren er ikke nok.

Dette er en kooperativ scheduler med én koordinator. Samtidige mutasjoner fra flere OS-tråder, generell shutdown av arbeidere, fysisk GC/OOM og Windows OS-cleanup er fortsatt åpne M2-områder. Ingen ny full CLI eller stage-0-promotering inngår.
