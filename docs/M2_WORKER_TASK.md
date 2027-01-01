# M2: feil per oppgave ved worker-grensen

2026-10-28, macOS ARM64. Bygger videre på [kopiert int64-overføring](M2_WORKER_TRANSFER.md). En callback kan nå feile og gi et kopiert oppgavefeilsvar, mens en annen oppgave og senere livsløp fortsetter i samme prosess. Dette er fortsatt en avgrenset kandidat, ikke generell `std.tråd`-pool eller gjenbruk av OS-arbeidere.

## Kompilert unntaksgrense

`tools/fixtures/m2_worker_task_boundary.no` er vanlig Norscode: `prøv` kaller callbacken og returnerer `[0, resultat]`; `fang` returnerer `[1, unntak]`. Malen bygges til NCB JSON gjennom kompilatoren. `worker_task_binding.no` erstatter nøyaktig ett direkte kallmål i denne kompilerte funksjonen, med et kvalifisert funksjonsnavn. Ingen kildeinterpolering eller runtime-eval brukes.

Binderen avviser manglende callback, feil aritet, reservert grensenavn, modul-init og en mal uten nøyaktig ett passende kall. Bindingen endrer ikke inngangs-NCB eller malen. Worker-konstruktøren krever markør for den kompilerte catch-grensen. Dette er en intern byggekontrakt for betrodde NCB-filer, ikke autentisering eller validering av vilkårlig bytekode.

## NCWV v2

Inn- og utmelding har fortsatt hvert sitt innsendereide område på 128 byte. Versjon 2 har ferdigstatus **1 = resultat**, **2 = oppgavefeil** og feilkode ved offset 96. Status 0 betyr at svaret ikke er publisert. Magic, versjon, antall, status og payload ligger ellers på samme offset som v1. V1-kandidaten beholder sin kontrakt.

| Feilkode | Betydning | Detaljer |
| --- | --- | --- |
| 0 | Resultat | Liste med 1–8 int64-verdier |
| 1 | Callback kastet | Kastet liste med 1–8 int64-verdier kopieres; ellers antall 0 |
| 2 | Ustøttet returtype | Antall 0 |
| 3 | Returlengde utenfor 1–8 | Antall 0 |
| 4 | Returelement er ikke int64 | Antall 0 |
| 5 | Ugyldig innmeldingsheader eller antall | Antall 0; callbacken kjøres ikke |

Streng-, kart- og andre unntaksverdier får kode 1 uten detaljpayload; de konverteres ikke automatisk til tekst. Et feilsvar uten detaljer nullstiller alle åtte payloadfeltene, også når et tidligere element allerede var kopiert. Det hindrer at delvise resultater følger med et feilsvar.

Resultatet eller feilen kopieres før opprydding. Handler- og cleanup-stakker må være balansert, den private konteksten tømmes og GC må ende med null levende allokeringer. Deretter avmappes arenaen. Først da publiseres status med release-store; innsenderen joiner og leser med acquire-load. Ingen NcVal-pekere overføres.

Oppgavefeil er ikke prosessfeil i disse tilfellene. OS-minnefeil, OOM, signaler, korrupt intern catch-kontrakt og brutte runtime-invarianter er fortsatt prosessfeil. Denne kandidaten gjør ikke native kjøring til en feil-isolerende sandbox.

## Rettet ARM64-unwind mellom funksjoner

De første native kastene gjennom en indre funksjon med `endeleg`/`utsett` feilet med signal/exit 139. Cleanup-tømningen kunne fortsette inn i kallerens poster med den indre funksjonens lokalramme. Det gav feil x26/SP og ugyldige verdipekere.

Kodegeneratoren lagrer nå cleanup-grensen i hver funksjonsramme og legger en intern catch-grense rundt funksjoner med cleanup. Den eksisterende unntaksdispatcheren gjenoppretter riktig ramme når et barn eller en runtime-builtin propagere et unntak. Funksjonen tømmer sine egne poster før grensen fjernes og unntaket går videre. Normal retur tømmer også bare egne poster.

En nyere brukerhandler inne i cleanup har prioritet. En handler som allerede er forkastet under typet dispatch skal ikke hindre cleanup eller gjenopplives ved retur. Rettelsen bruker de eksisterende 80-byte handler- og 16-byte cleanup-recordene; den gjelder nybygde ARM64-kandidater. Stage-0 er ikke erstattet.

## Native utvalg

Proben har 17 tilfeller. Hver kandidat kjører åtte livsløp med to ekte OS-tråder og private heaper. Argumentene endres per arbeider og livsløp. Frisk oppgave må lykkes selv når den andre kaster, returnerer feil type eller får en ugyldig innmelding. Begge oppgaver må fullføre, joines og gi forventet kopiert status. Prosessen gir exit 42 med nøyaktig stdout og tom stderr i alle tilfellene.

Utvalget dekker ordinært resultat, kast fra begge worker-posisjoner, strengunntak, kast fra `utsett`, normal retur fra en indre cleanup-funksjon, runtime-indeksfeil, kast fra barn uten cleanup, rekursivt kast, catch inne i cleanup, typet handler som ikke matcher, tre former for ugyldig retur, to ugyldige innmeldinger og for stort unntaksdetaljsett. LIFO-sporene `1234`, `12534`, `12334` og `634` kontrolleres der detaljpayload finnes. Stress-callbackene må ha utført minst 512 collect før opprydding. Ugyldige innmeldinger må vise null collect før den avsluttende oppryddingen, som bevis på at callbacken ikke ble startet.

```text
NORSCODE_GC_ALLOC=1 NORSCODE_VM_FAST=1 ./bin/nc run tools/m2_worker_task_probe.no
NC_TEST_ALL=1 NC_TEST_QUALIFY=1 NC_SLOW_TESTS=1 SLOW_TEST_TIMEOUT=900 ./bin/nc test tests/test_arm64_worker_task.no
```

VM-fast-modus gjelder emitterverktøyet; GC i native arbeiderne er aktiv. [Attestasjonen](attestations/m2-worker-task-2026-10-28/README.md) bevarer kilde-/kandidathasher, NCB JSON, resultater, stdout/stderr og tidligere feil. En tidlig verktøyfeil brukte bytes-hash-API på JSON-tekst og gav exit 139 før native bygging; proben bruker nå tekst-hash-API for denne kontrollen. Den feilen er skilt fra native unwind-feilene.

Gjenstående: generell funksjonsverdi-/closure-dispatch, køer og gjenbruk av OS-arbeidere, flere kopierbare verdityper, timeout/cancellation-races, release-/shutdown-livsløp, dyp rekursjon og handlergrenser samt plattformmatrise. Normal native null-global-layout fra forrige rapport må også auditeres. Ingen Linux-/Windows- eller fullsuite-godkjenning, generell pool, delt GC-heap eller release hevdes. M2 er fortsatt åpen.
