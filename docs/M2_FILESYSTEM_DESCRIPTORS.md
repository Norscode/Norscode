# M2 – descriptor-bundet native fil-I/O

`std/runtime_filesystem_native.no` eig no ein open POSIX-descriptor per filhandtak. `write`, `read`, `read_binary`, `seek`, `stat`, `flush` og `close` bruker den same descriptoren. Backenden slår ikkje opp filstien på nytt ved skriving eller flush. Rename, unlink og ei ny fil på den gamle stien omdirigerer difor ikkje eit allereie ope handtak.

Root blir opna og pinna som katalog. Relative underkatalogar blir opna med `openat`, `O_DIRECTORY` og `O_NOFOLLOW`, éin komponent om gongen; sluttfila har `O_NOFOLLOW` og `O_CLOEXEC`. Filer blir kontrollerte med descriptor-basert `fstat`, og berre vanlege filer blir aksepterte. Write-modus trunkerer etter typesjekken. Relativ traversal og ugyldige/NUL-haldige stiar blir avviste. Root sjølv er eit eksplisitt gitt anker og kan vere ein plattformalias som macOS `/tmp`; dette er ikkje ein ny policy for kven som får velje root.

Skriving bruker den eksisterande Norscode-løkka for delvise `write` og EINTR. Feil eller ufullstendig skriving gir feilstatus, utan lovnad om rollback av byte som alt er skrivne. Read tek høgst 32 KiB per kall. Seek bruker `lseek`, også for nullfylte hol etter EOF. Append startar ved EOF, men seinare seek gir posisjonert skriving som før; dette er ikkje atomisk multiwriter-append.

Flush kallar `fsync` på den opne descriptoren og prøver EINTR på nytt. Berre syscall-suksess gir `ok`; reell EBADF gir feil. Close invaliderer det offentlege handtaket éin gong og rapporterer OS-feil. Close blir ikkje automatisk gjenteke ved EINTR, fordi ein frigitt descriptor kan vere gjenbrukt. Stat les aktuell filstorleik via `fstat`.

Nummer og layout kjem frå `std/native_sys.no`. Darwin-nummer er kontrollerte mot lokal SDK og [XNU si syscall-tabell](https://github.com/apple-oss-distributions/xnu/blob/main/bsd/kern/syscalls.master). Linux-tabellane har tilsvarande bindingar, men denne pakken kvalifiserer macOS ARM64. Windows krev ein eigen HANDLE-backend og har ikkje ny godkjenning her.

## Kvalifiseringsgrense

Native descriptor-porten køyrer direkte mot Norscode-backenden, inkludert bytes 0/255/128, blanda tekst/binær lesing, EOF/seek, rename + erstatning, hol etter EOF, fsync og tvungen EBADF ved flush/close. Den avanserte ABI-fixturen køyrer dessutan gjennom den ferske CLI-en sin innebygde VM i begge modusar.

Installert stage-0 er uendra. Den eldre verten har path-/bufferbaserte filhandtak og skal ikkje få ny descriptor-identitetsgodkjenning gjennom enkle kilde-ABI-smoker. Den registrerte kildeprøva testar grunnleggjande open/write/flush/stat/close og avvisning av lukka handtak; direkte rå-descriptorprøver høyrer til native-porten. Den eksisterande binære owner-prøva er gjort eksplisitt native, med den same ikkje-hoppa kontrakten inkludert i descriptor-porten.

Dette er ekte `fsync`-binding, ikkje fysisk straumbrotsprøving, katalog-fsync eller Darwin `F_FULLFSYNC`. Databasepublisering, crash-atomisk rename, kopieringshjelparen si vidare handtering av close-feil og andre OS-/scope-operasjonar er separate restkrav. Nettverksavvika frå førre fullmatrise er ikkje lukka av denne pakken.

Sjå [samla testbevis](attestations/m2-filesystem-descriptors-2026-10-31/README.md).

Senere kvalifisering: [kopieringspakken](M2_COPY_FINALIZATION.md) håndterer nå kopihjelperens close-feil og stopper flytting før kildesletting ved avvist avslutning. Øvrige holdbarhets-/plattformkrav over er fortsatt åpne.
