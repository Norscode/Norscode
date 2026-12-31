# M2: gjenbruk av binær- og SHA-buffere

Store gjentatte filhasher avdekket at binærleseren reserverte byte-listens kapasitet direkte ved bump-fronten. SHA-emitteren gjorde det samme med paddet melding og resultattekst. Frie hull kunne derfor bli liggende mens ny kapasitet fortsatte å flytte fronten. En direkte AOT-reproduksjon fikk SIGBUS ved byteboksingen, og kontrollverten kunne avslutte med OOM. Den konkrete bevarte kontrollfeilens instruksjoner samsvarer med binærleserens elementskriving; dette forklarer ikke automatisk alle eldre SIGBUS-avvik.

GC-modus bruker nå allokatoren for byte-listens kapasitet, SHA-meldingen og digest-teksten. Rå leste byte reserveres før listeallokering, og hver 64-KiB-lesing kontrollerer rom fram til heapgrensen. Manglende kapasitet gir kontrollert exit 199. Heap eller tidsgrenser blir ikke økt. GC-av-emisjon er byteidentisk for de kontrollerte SHA-/filgrenseprogrammene.

Før/etter-kontrollene omfatter kjent SHA-digest, 13 lesegrenser fra tom fil til 65537 byte, eksakte hasher av faktiske binærfiler og 128-MiB-heap. Gammel emitter får signal 138 på stor fil med liten heap; rettet emitter gir forventet OOM 199. En lengre last gjennomfører 4096 eksakte filhasher på omtrent 5,5 minutter med 409780224 byte målt RSS-topp og tom stderr.

`tools/m2_binary_buffer_gate.no` er nå del av fullføringskjøreren. Den krever kvalifisert generator og kandidat, bevarer faktisk NCB-input, kildehash og alle prosessresultater. Den lager sin egen 16-MiB+1-fil og prøver fire profiler: 64 gjentatte lesinger, 13 kjente lesegrenser, kontrollert OOM ved 128 MiB og GC-av. Alle fire består med stabilt snapshot. De kjente småfilhashene er bevart fra den uendrede referansen; den store filens hash måles før lasten og kontrolleres igjen etterpå.

Ordinær generator består byteidentisk selvbygg og fire fixtureprogrammer. CLI-generasjonene har samme binærhash `3857cdbf27186c7115da1637c6cc2bca243e4131ba96800651c262e230f1a3b5`; smoke, loader, embedded-stakk og bufferport består. Hele native-registeret består 65/65 med separat godkjent oppsummerer. Full kildekvalifisering av den rettede kandidaten i begge profiler er pågående.

Dette er lokal macOS ARM64-kvalifisering. Andre åpne buffere, langvarige VM-/GC-kontrakter, øvrige plattformer, uavhengig sikkerhetsgjennomgang og seedpromotering er ikke lukket av denne rettingen. [Bevispakke](attestations/m2-autonomous-completion-2026-11-05/README.md).
