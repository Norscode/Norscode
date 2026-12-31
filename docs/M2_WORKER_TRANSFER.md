# M2: kopiert int64-melding mellom innsender og worker

2026-10-28, macOS ARM64. Bygger videre på [AOT-callback-kandidaten](M2_WORKER_CALLBACK.md). En avgrenset kandidat kopierer nå argumenter inn i en privat worker-heap og resultater ut til innsendereid lagring. `std.tråd` sin generelle native pool er fortsatt utilgjengelig; M2 er åpen.

## Eierskap og meldingsformat

`arm64_worker_transfer.no` emitterer NCWV v1: en liste med **1–8 signerte 64-bits heltall**. Hvert 128-byte, 8-bytejusterte meldingsområde inneholder disse 64-bits feltene:

| Offset | Innhold |
| --- | --- |
| 0 | Magic `0x4e435756` |
| 8 | Versjon 1 |
| 16 | Antall, 1–8 |
| 24 | Status: innmelding klar = 1; utmelding venter = 0, ferdig = 1 |
| 32–95 | Inntil åtte int64-payloads |
| 96–127 | Reservert; ikke brukt av denne kandidaten |

Inn- og utmelding ligger i separate områder som eies av innsenderen gjennom `pthread_join`. Arbeideren validerer innmeldingsheaderen før allokering, bygger en ny NcVal-liste med private heltallsbokser og bruker samme kapasitetsregel som GC: `8 + next_pow2(n)*8`, rundet av allokatoren. Callbacken får bare denne private listen.

Etter retur kontrolleres listetaggen, antallet og hver elementtagg før payloadene kopieres ut. Bare hele 64-bits payloads overføres; ingen NcVal-pekere lagres i meldingen. Worker-konteksten tømmes og samles til null levende allokeringer, og arenaen avmappes. **Først deretter** publiseres utmeldingens ferdigstatus med release-store. Innsenderen joiner, leser status med acquire-load og kontrollerer resultatet i sin egen lagring.

Dette er en intern kandidat-ABI med fast, betrodd bufferlagring. Den er ikke en generell parser for vilkårlige bufferadresser, variable pakkestørrelser eller ubetrodd input fra andre prosesser. Strenger, bytes, bool, desimaler, kart, nestede lister, sykliske grafer, closures og ressurshåndtak støttes ikke som verdier i denne overføringen. Ugyldige meldinger gir prosessfeil; per-task feilsvar og exception-transport er ikke implementert.

## Native bevis

Vanlig Norscode-kilde i `tools/fixtures/m2_worker_transfer.no` bygges til NCB JSON og AOT. To OS-arbeidere får ulike argumenter som også endres mellom åtte livsløp. Callbacken muterer sin private liste, kaller hjelpefunksjon og GC i en 512-runders løkke og bruker kast/fang, `endeleg` og `utsett`.

Innsenderen kontrollerer etter join at innmeldingen er urørt og at utmeldingen inneholder beregnede resultater. Null, negative tall og verdier større enn 32 bit (`2^40` og `-2^40-1`) må bevares. Ubrukte payloadfelt og et vaktfelt etter meldingsområdet må være uendret. Meldingsstatus tømmes for hvert livsløp, slik at gamle resultater ikke kan godtas. Arbeiderne må ha ulike pthread-identiteter; begge er klare bak en release/acquire-sperre før lasten starter.

| Tilfelle | Forventet native utfall |
| --- | --- |
| Seks verdier, GC og exception-/defer-livsløp | Exit 42, nøyaktig suksessutskrift, tom stderr |
| Åtte verdier, full meldingskapasitet | Samme, exit 42 |
| Én verdi, callback uten globale slots | Samme, exit 42; inputkopien muteres og heapen tømmes |
| Feil meldingsversjon | Exit 189 med transfer-diagnostikk |
| Ni innverdier | Exit 189 før dekoding |
| Tom innliste | Exit 189 før dekoding |
| Bool i returlisten | Exit 189 før ferdigstatus |
| Ni returverdier | Exit 189 før ferdigstatus |

Testen med én verdi avdekket to feil i kandidatens tomme globale kontekst. En ubetinget tøm-løkke skrev forbi et tomt intervall og traff guard-siden (SIGBUS/exit 138). Etter avgrensing av løkken viste null-live-kontrollen at x25 sammenfalt med første GC-objekt og holdt det levende (exit 188). Kandidaten reserverer nå en 16-byte statisk plassholder også uten globale slots, slik at x25 ligger under `gc_lo`. Begge feilkjøringene bevares som feil i attestasjonen. Denne rettingen gjelder worker-trampolinen; tilsvarende null-global-layout i andre native entry-varianter må fortsatt auditeres under M2.

## Kjøring og videre arbeid

```text
NORSCODE_GC_ALLOC=1 NORSCODE_VM_FAST=1 ./bin/nc run tools/m2_worker_transfer_probe.no
NC_TEST_ALL=1 NC_TEST_QUALIFY=1 NC_SLOW_TESTS=1 SLOW_TEST_TIMEOUT=900 ./bin/nc test tests/test_arm64_worker_transfer.no
```

VM-fast-modus gjelder emitterverktøyet. GC i native workerne er aktiv. Proben samler NCB JSON, kilder-/kandidathasher, stdout, stderr og forventede exitkoder under `build/m2/worker-transfer-*`. [Attestasjonen](attestations/m2-worker-transfer-2026-10-28/README.md) bevarer sluttbevisene og de tidligere feilene.

Neste arbeid er generell callback-/closure-dispatch, en bredere kopieringskontrakt, per-task resultat-/exception-livsløp, køer, cancellation-races og pool-shutdown. Native pool-porten skal forbli rød frem til den faktiske kontrakten er implementert. Ingen mutable kryssheap-referanser, delt GC-heap, Linux-/Windows-runtime, langtidslast, stage-0-promotering eller release kvalifiseres her. Alle nye verktøy og emittere er Norscode; pthread og Darwin-minnesyscallene er eksplisitte OS-grenser.
