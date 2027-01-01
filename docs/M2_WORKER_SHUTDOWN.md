# M2 – full worker-kø ved shutdown

2026-10-30: ferske native-prøver består på macOS ARM64: heltallsporten 4/4 kandidater og tekstporten 1/1, med eksakte markører, forventet exit 42 og tom stderr. De to driverløpene validerer totalt 102 fysiske fullføringer og 12 joins. Utvidet schedulerport består 15/15 i kilde-VM, fem poolprøver også med skyggeheap, og feature-/strict-check for fire filer og porttest 1/1 består. [Attestasjon og rålogger](attestations/m2-worker-shutdown-2026-10-30/README.md).

Heltalls- og tekstprøvene fyller nå alle 24 oppgaveplasser i de to første pool-livsløpene. En gyldig ekstra oppgave må avvises når køen er full. En køet oppgave kanselleres og frigjøres, og en ny oppgave gjenbruker kapasiteten med et nytt håndtak. Etter dispatch av to claims kanselleres en aktiv oppgave; frigivelse må avvises til dens transportkvittering er validert.

`shutdown(cancel_pending=false)` kalles nå mens to claims og resten av køen fortsatt er eid av koordinatoren, før ordinær venting. Den må drenere alle gjenstående oppgaver, validere fullføringene og joine begge OS-arbeiderne. En ny shutdown med `true` må være idempotent, `pump` må gi null fremdrift og ny submit må avvises. Resultater, feil og kansellering leses og valideres etter shutdown. Poolen kan først destrueres etter at alle terminale håndtak er frigjort.

Det tredje livsløpet beholder prøven med utløpt aktiv oppgave og `shutdown(cancel_pending=true)`: to utsendte oppgaver fullfører, seks køede oppgaver kanselleres, og den tidligere timeout-oppgaven holder eierskap til transportkvitteringen kommer. Hver driver må validere 51 fysiske fullføringer over tre livsløp og seks faktiske joins. Køede oppgaver som kanselleres før dispatch inngår ikke i fullføringstallet. Tekstprøven dekker også NUL/0xff, norsk tekst, callback-unntak og maksimal verdipakke.

En ny state-prøve dekker full kø, shutdown med begge innstillinger, aktiv kansellering, avvist tidlig/feil/dobbelt join-kvittering, sen fullføring, bevart resultat og krav om frigivelse før destroy. Den er lagt til M2-schedulerporten, som nå registrerer 15 tester. Modellen erstatter ikke OS-bevisene.

Dette utvider kvalifiseringen uten en ny produksjonsendring. Prøvene bruker to private OS-arbeidere, eksplisitt AOT-binding og én koordinator på macOS ARM64. Tvungen avbrytelse av en callback som aldri returnerer, samtidige mutasjoner fra flere koordinatortråder, injisert join-feil og øvrige OS/mål gjenstår. Ingen ny full CLI eller stage-0-promotering inngår.
