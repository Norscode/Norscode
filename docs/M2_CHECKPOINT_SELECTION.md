# M2 – val av ventande databasecheckpoint

`db_åpne` må ikkje publisere ei gammal `.cp2` over ei nyare `.cp`. Før rettinga var ein enkelt Z-markør nok til å overskrive den publiserte databasen, uavhengig av epoke og om segmentet var komplett.

Motoren samanliknar no siste komplette, para S/Z-epoke. Segmenta må ha like start-/slutteepokar og stigande, kanoniske ikkje-negative heiltalsepokar. Ei ventande `.cp2` må ende på komplett segment og postskilje. Ho blir berre publisert når epoken er nyare enn siste komplette epoke i `.cp`, eller når ingen slik epoke finst. Lik epoke held den publiserte fila autoritativ. Ein ufullstendig eller ugyldig hale i `.cp` skjuler ikkje det komplette prefikset. Replay brukar òg dette validerte prefikset, slik at ein lausriven eller ulik Z-markør ikkje tek med ufullstendige rader. Feil under heiltalsparsing blir handterte som ugyldig kandidat eller avbroten hale. Dersom ei publisert NORSDB2-fil har segmentmarkør, men ingen gyldig komplett base, kastar opning i staden for å returnere ein tom database. Eit ekte komplett tomt checkpoint er framleis gyldig.

Dette er val og gjenoppretting etter prosessavbrot. Det er ikkje ei ny atomisk rename-, fsync- eller straumbrotgaranti. Full checkpoint skriv framleis først `.cp2`, så `.cp`; fysisk persistens, katalogsynkronisering og fleire samtidige skrivarar står opne. Framingkontrollen er ikkje ein checksum eller full validering av alle databasepostar.

Sjå [testbevis](attestations/m2-checkpoint-selection-2026-10-31/README.md).
