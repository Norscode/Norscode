# M2 – peer-lukking under ventende TCP-skriving

2026-10-30: ferskt native bygg og kjøring består på macOS ARM64 med exit 0, tom stderr og `uløyste=0 stubba=0`. Feature-/strict-check for tre filer og porttest 1/1 uten hopp består. [Attestasjon og rålogger](attestations/m2-network-peer-close-2026-10-30/README.md).

Kontrakten `network-peer-close` fyller sendebufferen til ABI-en faktisk returnerer `ventende`. Den registrerer deretter en asynkron skriving, kontrollerer at denne fortsatt venter etter første poll, og lukker mottakeren med uleste data. Skrivefuture-en må avsluttes med en ikke-tom feil før timeout. En ny direkte skriving må også feile uten at prosessen dør av SIGPIPE. Feilen må være stabil etter en ny scheduler-poll uten fullføringer.

Tre forbindelser opprettes etter hverandre på samme listener. Hver ny forbindelse må først levere `HELLO` korrekt før mottrykk og peer-lukking prøves. Dette kvalifiserer gjenbruk av listeneren etter feil; det beviser ikke at OS-et gjenbrukte samme fil-deskriptor. Fyllingen er begrenset til 64 MiB og 15 sekunder; peer-feilen må observeres innen 10 sekunder, med future-timeout på 15 sekunder. Ingen hoppvei ved manglende mottrykk tillates.

Prøven bruker aktuell Norscode-runtime gjennom ordinær `bygg-native`, med eksplisitt CLI-kandidat `build/m2/cli-candidate-3d245246559216382b869dfa/nc` (SHA-256 `fe8b0595488722b5d4e93aea785359ee6c1122bf079d5cc620dec1734d011f5d`). Python, C og ekstern assembler/linker inngår ikke. Loopback krever kjøring uten sandboxens bind-forbud.

Kontrakten omfatter én koordinator og sekvensielle forbindelser på macOS ARM64. Samtidige cancel/write-races, worker-nettverk, IPv6, ekstern DNS, langvarig last og øvrige mål gjenstår. Den krever ingen ny runtimeimplementasjon og endrer ikke eierskapet til soklene: kalleren lukker dem. Generelle cleanup-callbacker ved scheduler-feil er ikke kvalifisert her. M2 er fortsatt åpen; stage-0 er uendret.
