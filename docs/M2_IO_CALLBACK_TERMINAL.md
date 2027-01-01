# M2 – terminal future fra I/O-callback

Etter at en I/O-callback returnerer eller kaster et unntak, kontrollerer scheduleren future-statusen på nytt før poll-svaret brukes. En callback kan ha avvist eller fullført sin egen future. Den første terminale tilstanden beholdes, selv om callbacken returnerer ferdig, klar, ventende eller feil.

Avvisning går gjennom registrert cleanup én gang. Ekstern fullføring beholder suksesskontrakten uten feil-cleanup. Registreringen tas ut før cleanup, slik at rekursiv poll og cleanup-unntak ikke gir doble kall eller erstatter den opprinnelige feilen.

Tidligere kunne avvisning fulgt av ferdig/klar hoppe over cleanup. Ved ventende ble opprydding utsatt til neste poll, og fullføring fulgt av feil kunne utløse feil-cleanup på en allerede vellykket operasjon.

Prøven dekker nå 20 kombinasjoner av avvisning/fullføring, fire poll-svar eller callback-unntak og cleanup som returnerer eller kaster. Rekursiv poll fra både poll og cleanup kontrolleres. Dette er en callback-modell; nye OS-nettverkstester eller øvrige plattformkrav er ikke kvalifisert her. [Testbevis](attestations/m2-io-callback-terminal-2026-10-31/README.md). M2 er fortsatt åpen.

Unntaksveien beholder nå samme terminalkontrakt: fullføring etterfulgt av et unntak gir ingen feil-cleanup. Allerede fjernede registreringer behandles ikke på nytt. [Supplerende før/etter-bevis](attestations/m2-io-callback-exception-2026-10-31/README.md).
