# M2 – native nettverksport

Oppfølging: gruppen har nå også `network-backpressure`, kvalifisert i en separat [1/1-kjøring for delvis I/O og mottrykk](M2_NETWORK_BACKPRESSURE.md), og `network-peer-close`, kvalifisert i en separat [1/1-kjøring for peer-lukking](M2_NETWORK_PEER_CLOSE.md). Det gir fem registrerte kontrakter. Den opprinnelige samlede 3/3-kjøringen beskrives nedenfor, med sin egen kilde-/binærproveniens. Ingen ny samlet 5/5-kjøring hevdes.

2026-10-30: `tools/m2_native_gate.no` har en egen gruppe, `NORSCODE_M2_NATIVE_AREA=network`, med tre kontrakter. Porten bygger fra aktuelle Norscode-kilder med en eksplisitt CLI-kandidat. Den krever exit 0, eksakt suksessmarkør, tom stderr fra bygg og kjøring, samt null uløste kall/stubber på macOS ARM64. En hoppmelding kan ikke godkjennes.

| Kontrakt | Kontrollert atferd |
| --- | --- |
| `network-event-loop` | TCP connect/accept, scheduler-futures, toveis ping/pong, batchet readiness, timeout og avvisning av gamle håndtak etter gjenbruk |
| `network-poll-many` | To samtidige TCP-forbindelser, tom venting, selektiv readiness, ukjent håndtak og EOF |
| `network-bytes` | Toveis TCP og UDP med NUL, høye byte og ugyldig UTF-8 via hex-ABI; UDP-peeradresse/svar, TCP-EOF, lukket UDP-håndtak og lokale DNS-ruter |

Event-loop-testen brukte tidligere testhjelperen `assert_inneholder`, som ikke har native ARM64-emisjon. Den samme delstrengskontrollen bruker nå `builtin.index_of` og vanlig `assert`. Nettverksimplementasjonen er uendret i dette delsteget.

Kandidat: `build/m2/cli-candidate-9dff78bd4e173da236490aab/nc`, SHA-256 `c1d70b8c45e297dcd2ca9dfb188886a947dec9883fbad085e1a1abf04ef034b9`. Den ordinære byggefronten bruker aktuelle stdlib-/codegenkilder og avviser en utdatert prebuilt-hash. Ingen Python, C eller ekstern assembler/linker inngår i denne ruten.

Den ferske samlede porten består **3/3**, med bygge-/kjøreexit 0, tom stderr og `uløyste=0 stubba=0` for alle tre binærer. Porten avslutter med exit 0. Feature-check og strict-check for fire berørte filer samt portens kontrakttest (1/1, ingen hopp) består. [Attestasjon og rålogger](attestations/m2-native-network-2026-10-30/README.md).

Sandboxen nekter lokal bind. Slike kjøringer er røde og bevares separat; de identiske binærene består uten sandbox. Den ferske samlede porten er derfor kjørt i miljøet som tillater loopback. Dette er ikke en påstand om at sandbox-kjøringen består.

Dette utvalget dekker macOS ARM64, lokale IPv4-sokler og små meldinger. DNS-prøven gjelder `localhost` og numerisk IPv4, ikke ekstern DNS-wiretrafikk. Delvise store overføringer, backpressure, IPv6, nettverk fra workers, bred modul-/main-paritet og øvrige OS/mål gjenstår. TLS-kjede-/revokasjonsvalidering og separat sikkerhetsgjennomgang er fortsatt åpne. M2 er ikke fullført, og installert stage-0 endres ikke.
