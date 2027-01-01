# M2 – bygggrense for ARM64 GC-heap

Kandidatfunksjon: NC_GC_HEAP_MIB setter en valgfri øvre grense ved bygging
med ARM64-GC. Verdien må være en kanonisk desimal toarpotens fra 128 til
65536 MiB. Tom verdi bevarer tidligere størrelsesvalg. Dette endrer ikke
heapen i en allerede bygd binær.

Den genererte initialiseringen bruker den minste av automatisk valgt størrelse
og grensen. Ved mmap-reserveforsøket kan heller ikke reserveheapen overstige
grensen. Minimum 128 MiB holder de eksisterende soft-/hard-avstandene på
64/32 MiB innenfor heapen. Metadata, guard og collector bruker samme G-felt.

CLI-kandidaten videresender flagget til eksplisitt valgt emitter. Ugyldig verdi,
GC deaktivert, ikke-ARM64-mål eller pool-profil avvises før bygg/output endres.
Implementasjonen deles av macOS/Linux ARM64, men bare macOS ARM64 er kjørt her.
Det er ikke lagt til støtte i andre emittere eller worker-poolens private heap.
Installert stage-0 er ikke promotert; bruk den kvalifiserte kandidaten eller
kilde-CLI-fronten for denne nye funksjonen.

Native-portene gc-bounded og gc-soft-oom bygger med 128 MiB. De sjekker den
faktiske G-verdien før belastning og leser collector-epoken for å bekrefte
at automatisk GC har skjedd under kjøringen. Det gjøres ingen rå skriving
i heap-kontrollblokken. Begge krever eget prøveflagg.

Den positive prøven allokerer og slipper 256 blokker på omtrent 1 MiB hver,
mens en stabil blokk bevares. Den negative beholder blokkene levende og
krever eksakt collector-hardgrensemelding og exit 199 etter automatisk GC.
OS-OOM og times-/døgnlast er fortsatt åpne.

Porten gc-timed bruker samme faktiske grense gjennom minst 60000 ms med
automatisk GC og en bevart levende blokk. Den har 90 sekunders ytre grense
og måler varighet, blokkantall, collector-epoker og RSS. [Ett minutts
resultat](attestations/m2-gc-timed-load-2026-10-31/README.md) kvalifiserer
ikke time-/døgnlast eller lekkasjefrihet.

[Resultater og avgrensning](attestations/m2-gc-soft-oom-2026-10-31/README.md).
