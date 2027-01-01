# Kopiering: feilrapporterende flush og close

`std/runtime_filesystem.no` krever nå vellykket overføring, flush og begge close-resultater før `native_kopier_fil` returnerer `copied`. Tidligere ble close-resultatene ignorert. Dette påvirket også `native_flytt_fil`, som kunne gå videre til kildesletting etter en uoppdaget close-feil.

`native_kopier_handtak(inn, ut)` tar eierskap til to ulike åpne håndtak. Den overfører chunker, avviser avvik mellom lest og kvittert skrevet størrelse og sender alle ordinære feil og kast til `native_fullfør_kopi(inn, ut, totalt, feil)`. Finalisering forsøker flush når overføringen er feilfri og forsøker deretter close på begge håndtak, også når den første close kaster. Close gjentas aldri. Samme offentlige håndtak i begge argumenter avvises og lukkes én gang.

Resultatet beholder `status`, `error` og `value`. `value` teller fullt kvitterte overføringer; det er ikke et løfte om rollback eller full størrelse ved en delvis mislykket write. Feilresultatene gir i tillegg separate `flush_error`, `read_close_error` og `write_close_error`. En tidligere overføringsfeil er primærfeilen; flush- og close-diagnostikk erstatter den ikke. Flush som er hoppet over etter overføringsfeil har tomt `flush_error`.

Ved feil under åpning av målet blir allerede åpen kilde lukket, og eventuell close-feil beholdes. Etter en mislykket kopi forsøker filhjelperen å slette målet og rapporterer eventuell `cleanup_error`. Flytting sletter bare kilden etter `copied`; en avvist avslutning stopper flyttingen før kildesletting.

## Grense

Kopiering er fortsatt direkte, trunkerende skriving til målet. Dette innfører ikke atomisk publisering eller bevaring av et tidligere mål ved feil. Stialiaser/hardlinks til samme underliggende fil, samtidige endringer, katalog-fsync og fysisk strømbrudd har ikke fått en ny kontrakt. Separate håndtak betyr ulike offentlige håndtaks-ID-er, ikke bevis på ulike inoder. Brukere som trenger atomisk publisering må bygge en ferdig separat fil og bruke den eksisterende publiseringsoperasjonen.

Kildeprøven dekker normal kopi og logiske håndtaksfeil i begge forespurte VM-profiler. Native-prøven kontrollerer bytes 0/255/128 og ekte EBADF på lesing, skriving, fsync og close, samt at overlevende håndtak frigjøres. Native-beviset gjelder macOS ARM64. Installert stage-0 er uendret og får ikke en ny descriptor-/fsync-godkjenning gjennom kildeprøvene.

[Før/etter-kontroller og samlet kvalifisering](attestations/m2-copy-finalization-2026-10-31/README.md).
