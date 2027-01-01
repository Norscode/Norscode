# M2 – reentrant I/O-cleanup

2026-10-30: ferskt native bygg og kjøring består på macOS ARM64 med exit 0, tom stderr og `uløyste=0 stubba=0`. Tre kildeprøver består både med rask VM og skyggeheap, porttest 1/1 og feature-/strict-check for fire filer består. [Attestasjon og rålogger](attestations/m2-io-reentrant-cleanup-2026-10-30/README.md).

Cleanup-callbacken kunne tidligere finne sin egen aktive I/O-registrering når den gikk inn i scheduleren igjen. Ved poll-feil eller timeout var future-en fortsatt ventende, slik at kansellering fra cleanup kunne kalle cleanup på nytt og endre utfallet til `kansellert`.

Future-en får nå feilstatus før cleanup ved poll-feil, poll-unntak og timeout. `_io_cleanup` tar vare på callback og argumenter, og fjerner registreringen før den kaller brukerkoden. `io_kanseller` rapporterer fortsatt om den fant en registrering, selv om fjerningen nå skjer inne i cleanup-hjelperen. Et cleanup-unntak forblir fanget uten å erstatte opprinnelig feil. Vellykket fullføring er uendret.

Prøven `test_m2_io_reentrant_cleanup.no` dekker returnert poll-feil, kastet poll-unntak, timeout, kansellering og cleanup som kaster etter å ha gått inn i scheduleren igjen. Cleanup forsøker å kansellere egen future og kjører en nestet `io_poll`. Den må kalles én gang, se null registreringer, få avvist kanselleringen og få null fullføringer fra nestet poll. Opprinnelig feil eller kansellering må bestå. En teller stopper den gamle feilen fra å gi ubegrenset rekursjon.

Dette gjelder synkron reentrans med én koordinator. Samtidige cancel/poll-races på flere OS-tråder, cleanup som starter nye operasjoner og faktiske Windows OS-operasjoner er ikke kvalifisert her. Ingen ny full CLI er bygd med rettelsen. Stage-0 er uendret og M2 er fortsatt åpen.
