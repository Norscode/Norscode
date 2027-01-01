# M2: isolerte områdekontrollere

Fullportens kontrollprosess gjentok store binærhashinger før og etter hvert område. En avgrenset last med uendrede TLS-snapshot fikk kontrollert native OOM (exit 199) etter elleve gjentakelser i både vertsmodus 0 og 1. Dermed løser ikke vertsmodus alene dette. En tidligere fullkjøring fikk SIGBUS i installert stage-0; en fersk kandidat fikk OOM i samme fase. Signalets eksakte rotårsak er fortsatt ikke bevist.

Full `tools/m2_runtime_gate.no` delegerer nå til `tools/m2_runtime_matrix.no`. Matrisen kjører de samme åtte områdene sekvensielt, med en fersk kontrollprosess per område. Hver områdeprosess bruker den eksisterende enkeltområdeporten, med de samme testfilene, før/etter-hashene, timeoutene, JSON-formatet og gjestemodusene. Prosessavslutning frigjør midlertidige allokeringer mellom områdene. Heap eller tidsgrenser blir ikke økt, og samme test blir ikke prøvd på nytt ved feil.

Samlet resultat bevarer hver kontrollprosess' faktiske status, exit, stdout/stderr og ressursmålinger, original evidenssti, delmanifest og delresultat. Rå testlogger og snapshot kopieres uendret. En feil stopper matrisen med et ufullstendig, avvist resultat. Den separate oppsummereren binder hver delrad til samlet rad og kontrollerer identitet, profil, testantall, prosessresultat, aktuelle kildehash, matrix-kildehash og kontrollvertens binærhash.

Tre regresjoner består uten hopp. En faktisk No-bygd, feilende barneprosess gir kontrollert avvisning og bevart exit 1; oppsummereren avviser dette som 0/8. Feature-check består. Full 123-testmatrise i begge profiler og den isolerte snapshot-lasten er pågående; denne dokumentasjonen hevder ingen fullgodkjenning av dem.

Dette avgrenser kontrollverktøyets minneforbruk med prosesslivsløp. Det beviser ikke at alle langvarige VM-/GC-allokeringer er løst, og erstatter ikke M2s last-, plattform- eller sikkerhetskrav. [Råbevis og løpsstatus](attestations/m2-autonomous-completion-2026-11-05/README.md).

Den isolerte snapshot-lasten består nå: 16 ferske kontrollprosesser fullfører 32 snapshot. Høyeste målte RSS per barn er 1297530880 byte (omtrent 1,21 GiB); hvert barn avslutter med exit 0, eksakt markør og tom stderr. Dette er observert minnebruk, ikke en ny håndhevet heapgrense. Sammenhengende kontrolløkker fra før isolasjonen fikk OOM i begge vertsmodi. Rå prosessresultater ligger under `controller-isolation/isolated-load/` i bevispakken.
