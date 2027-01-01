# M2 – venting på ukjente futures

sched.vent_future returnerer nå tom tekst når future-ID-en ikke finnes, i samsvar med future_resultat. Kontrollen skjer før kjøring av kølagte oppgaver og gjentas ved hver runde. Ukjente futures får fortsatt status ukjent; det opprettes ingen feil-future.

Tidligere kunne timeout ikke avslutte ventingen fordi future_avvis avviser ukjente ID-er. Dette ga gjentatt venting også ved timeout 0. Gyldige futures beholder fullføring, feil, kansellering og timeout som før.

Regresjonsprøven dekker ugyldige ID-er, ugyldig scheduler-kart og tomt ID fra oppretting etter shutdown, samt gyldige slutt- og ventetilstander. [Bevarte testbevis](attestations/m2-unknown-future-2026-10-31/README.md) viser gammel kode med avgrenset timeout, rettet VM/native og seks relevante tester i begge VM-moduser. Hele scheduler-porten og øvrige M2-sluttkrav er ikke kvalifisert på nytt her.
