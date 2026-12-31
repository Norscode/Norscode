# M2 – strenge bytegrenser i fullføringsheader

Tekstdriverens `_get64` krever nå at hvert element fra OS-get er et heltall i området 0–255 før skift/OR. Ugyldige elementer gir `text pool: invalid completion byte`. Headerens eksisterende kontroller av magic, versjon, lengde og status følger etter denne bytevalideringen.

Tidligere kunne bitoperasjonene skjule ugyldige verdier: erstattes første magic-byte 0x42 med 0x142, er ekstra bit allerede satt av neste byte 0x57. Den sammensatte magic-verdien blir da uendret. Tilsvarende type-/områdeavvik skal avvises ved transportgrensen, selv om den ordinære native get-bindingen normalt returnerer gyldige byte.

Prøven bruker faktisk pump, dekoding og state med modellert OS-grense. 48 tilfeller dekker første byte i fire headerfelt (magic, versjon, lengde, status), begge arbeidere og verdiene 322, 256, -1, tekst, boolsk verdi og desimaltall. To ugyldige lesinger injiseres før gyldige data. Det kreves at claim/lease beholdes, at feilende oppgave ikke fullføres tidlig, at den andre oppgaven kan fullføres/frigis, og at retry deretter fullfører nøyaktig én gang.

Dette er defensiv validering av Norscodes transportkontrakt. Det er ikke observasjon av en fysisk korrupt OS-buffer eller generell plattform-/OOM-kvalifisering. Heltallsdriveren validerer allerede resultatpakkens byte i state.complete_packet. Scheduler-utvalget har nå 28 tester. Se [testbevis](attestations/m2-pool-header-bytes-2026-10-31/README.md). M2 er fortsatt åpen.
