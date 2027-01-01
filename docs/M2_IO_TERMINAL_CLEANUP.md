# M2 – cleanup etter ekstern avvisning av I/O-future

Når en registrert I/O-future allerede er avsluttet ved neste poll, skiller scheduleren nå mellom feil/kansellering og suksess. Feil og kansellering går gjennom den registrerte cleanup-callbacken før registreringen forsvinner. En eksternt fullført future beholder tidligere suksesskontrakt uten feil-cleanup.

Tidligere ble alle slike registreringer bare fjernet. Dermed kunne ekstern future_avvis, eller timeout fra vent_future, hoppe over cleanup for en fortsatt eid I/O-operasjon. Poll-batchen utelater nå også terminale futures, slik at de ikke sendes til readiness-backenden før cleanup.

Cleanup tar registreringen ut før brukerkode kalles. Rekursiv poll, shutdown og unntak fra cleanup skal ikke gi dobbelt cleanup eller erstatte den opprinnelige future-feilen. Ekstern timeout har fortsatt future-feilen timeout og cleanup-årsaken feil; I/O-registreringens egen timeout beholder sin eksisterende timeout-årsak.

Seks prøver dekker ekstern avvisning, vent_future-timeout, cleanup-unntak, shutdown fra cleanup, ekstern suksess og vanlig kansellering. De kontrollerer callback-antall, original feil/resultat, reentrans og ingen batch-poll av terminal registrering. Et bevisst ugyldig nettverkshåndtak skal aldri nå backenden når futuren allerede er avsluttet.

Separate native kontroller bytter tilbake bare cleanup-grenen eller bare batch-filteret. En normal loopback-pakke kontrollerer livsløp, backpressure og peer-close med faktisk OS-nettverk. Cleanup-prøven bruker callback-modell; den er ikke Windows IOCP- eller fysisk lekkasjekvalifisering. Se [testbevis](attestations/m2-io-terminal-cleanup-2026-10-31/README.md). M2 er fortsatt åpen.
