# M2 – native databaseport

2026-10-30: `tools/m2_native_gate.no` har gruppen `NORSCODE_M2_NATIVE_AREA=database`, med fire eksisterende NorsDB-kontrakter. Porten bygger fra aktuelle `.no`-kilder med valgt CLI-kandidat. Hver kontrakt krever exit 0, eksakt suksessmarkør og tom stderr fra bygg og kjøring. På macOS ARM64 kreves også null uløste kall og null emitterstubber.

Den ferske samlede kjøringen består **4/4**, med bygge-/kjøreexit 0, tom stderr og `uløyste=0 stubba=0` for alle fire binærer. Porten avslutter med exit 0. Feature-check og strict-check for syv berørte filer samt fem CLI-tester uten hopp består. [Attestasjon og rålogger](attestations/m2-native-database-2026-10-30/README.md).

| Kontrakt | Kontrollert atferd |
| --- | --- |
| `database-commit` | UPDATE/DDL/DELETE-transaksjoner uten innsetting, ugyldig SQL og atomisk tilbakerulling av flere setninger |
| `database-rollback` | Angrelogg for rader, skjema og indeks; constraints, rowid, commit og gjenåpning fra disk |
| `database-checkpoint` | Inkrementelt checkpoint, kompaktering, avbrutt WAL/delta, replay, `.cp2`-gjenoppretting og NORSDB1-migrering |
| `database-wal` | Binære WAL-rammer, trunkert hale, checkpoint roundtrip og avvisning av ugyldig/manglende checkpoint |

Første native bygg avdekket manglende ARM64-emisjon av `builtin.timestamp()`, som brukes av NorsDBs datofunksjoner. ARM64-emitteren støtter nå `timestamp`, `tid_no` og `unix_timestamp` som heltallssekunder siden epoken. De deler det eksisterende OS-kallet med `tid_ms`/`now_ms`, og bruker hele 64-bit-sekundverdien. Millisekundruten beholder sin eksisterende beregning. Commit-prøven kjører alle tre sekundaliasene og kontrollerer dem mot millisekundklokken.

Byggeren er den eksplisitte kandidaten `build/m2/cli-candidate-9dff78bd4e173da236490aab/nc`, SHA-256 `c1d70b8c45e297dcd2ca9dfb188886a947dec9883fbad085e1a1abf04ef034b9`. Ordinær `bygg-native` avviser den utdaterte prebuilt-hashen og laster aktuell Norscode-codegen. Klokkerettingen finnes i kilden og de ferske AOT-binærene; en ny full CLI-generasjon med rettingen innebygd er ikke bygd i dette delsteget.

Testene bruker NorsDB-motoren via `std.db`/`std.norsdb_sql`/`std.norsdb_motor`, uten SQLite-adapter. Gjenåpning skjer i samme prosess, og avbrutte filer lages eksplisitt av testene. Dette er ikke en attestasjon av strømbrudd, fsync-/diskholdbarhet, kill under skriving, flere samtidige prosesser eller transaksjonsisolasjon mellom workers. De eksisterende filtestene bruker faste `/tmp/norsdb_*`-navn og må ikke kjøres samtidig med en annen kopi av samme test. Øvrige OS/native mål, full SQL-konformitet og samlet M2 gjenstår. Installert stage-0 er uendret.
