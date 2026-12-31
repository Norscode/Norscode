# M2 – cleanup ved feil i I/O-polling

Oppfølging: [reentrant cleanup](M2_IO_REENTRANT_CLEANUP.md) har nå et eget senere bevis og en rettelse av rekkefølgen mellom terminal status, fjerning og callback. Beviset nedenfor gjelder den opprinnelige feiloppryddingsendringen.

2026-10-30: ferskt native bygg og kjøring består på macOS ARM64 med exit 0, tom stderr og `uløyste=0 stubba=0`. To kildeprøver består både med rask VM og skyggeheap, porttesten består 1/1, og feature-/strict-check for fire filer er grønne. [Attestasjon og rålogger](attestations/m2-io-error-cleanup-2026-10-30/README.md).

Schedulerens registrerte cleanup-callback ble tidligere kalt ved timeout og kansellering, men ikke når poll-callbacken returnerte `status=feil` eller kastet et unntak. `std/sched.no::_io_poll_ein` kaller nå `_io_cleanup` med årsaken `feil` i begge feilveier før future-en avvises og registreringen fjernes. Det eksisterende vern mot unntak i cleanup bevarer den opprinnelige poll-feilen.

`tests/test_m2_io_error_cleanup.no` kontrollerer seks tilfeller: returnert feil, kastet poll-unntak, cleanup som kaster etter returnert feil, vellykket fullføring, timeout og kansellering. Feiltilfellene krever én cleanup, korrekt årsak, tom registreringsliste og ingen ny fullføring ved neste poll. Cleanup-unntaket skal ikke erstatte poll-feilen. Vellykket fullføring skal gi resultatet uten å kalle cleanup. Den eksisterende `test_sched_io_poller.no` kontrollerer også venting, flere kilder og VM await/resume.

Dette gjelder sekvensiell polling med én koordinator. Reentrant cleanup, samtidige cancel/poll-races og faktisk opprydding av OS-operasjoner på Windows er ikke kvalifisert av denne prøven. Vanlige TCP-skrivinger registrerer ingen cleanup-callback; kalleren eier fortsatt soklene. Rettelsen er i runtimekilden og nye AOT-bygg, men er ikke bakt inn i en ny full CLI her. M2 er åpen; stage-0 er uendret.
