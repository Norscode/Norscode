# M2 – delvise nettverksoverføringer og mottrykk

2026-10-30: `network-backpressure` består som ny native-kontrakt på macOS ARM64. Ferskt ordinært bygg og faktisk kjøring har exit 0, tom stderr og `uløyste=0 stubba=0`. Strict-/feature-check for fire berørte filer og portens kontrakttest (1/1 uten hopp) er grønne. [Attestasjon og rålogger](attestations/m2-network-backpressure-2026-10-30/README.md).

Prøven overfører 128 KiB med NUL og 0xff i begge retninger gjennom `native_skriv_async`. Mottakeren leser høyst 4093 byte om gangen. Hele payloaden og future-resultatets byteantall må stemme, slik at tidlig ferdigmelding etter en delvis skriving oppdages.

Deretter pauses peer-lesingen mens senderen skriver 32 KiB-biter til den faktiske ABI-en returnerer `ventende`. Grensen er 64 MiB og 15 sekunder; ukjent OS-bufferstørrelse gir ingen hoppvei. Etter observert mottrykk kanselleres én skrivefuture, og en annen utløper umiddelbart. Mottakeren drenerer så alle aksepterte byte mens en ny skrivefuture fullfører en binær sluttmarkør. Ingen data fra de kansellerte/utløpte future-ene kan finnes i strømmen. Byteantall, markør, fullført future, EOF og lukking kontrolleres.

`std.native_gap.network_operation` begrenser allerede hvert OS-skrivekall til 32 KiB. Tekstgrenen konverterte likevel hele den gjenværende payloaden til en byteliste før begrensningen. Den konverterer nå bare prefikset som kan sendes i dette kallet. Antall faktisk sendte byte og kontrakten for delvise skrivinger er uendret; hex-valideringen og andre brukere av tekst-/bytekonverteringen er uendret. Ingen målt ytelsesgevinst eller generell minnegrense hevdes.

Byggeren er den eksplisitte kandidaten `build/m2/cli-candidate-3d245246559216382b869dfa/nc`, SHA-256 `fe8b0595488722b5d4e93aea785359ee6c1122bf079d5cc620dec1734d011f5d`. Den bygger aktuelle runtime-/codegenkilder med ordinær `bygg-native`. Ingen Python, C eller ekstern assembler/linker inngår. Lokal loopback kjøres uten sandboxens kjente bind-forbud.

Nettverksgruppen har nå fire registrerte kontrakter. Bevisene er den tidligere [3/3-kjøringen](M2_NATIVE_NETWORK.md) og denne separate 1/1-kjøringen, med hver sin kilde-/binærproveniens. Nettverk fra workers, større/langvarig last, IPv6, ekstern DNS og andre OS/mål gjenstår. Kanselleringen skjer før første poll; en samtidig cancel/write-race er ikke kvalifisert. Skriveoptimaliseringen er i kilden og den nye AOT-binæren; en full CLI med denne siste stdlib-endringen er ikke bygd her. M2 er åpen og stage-0 er uendret.
