# Linux x86-64: eksperimentell sikkerhetskopi

CLI SHA-256: `d8b136ef464aa5e1eecd29f22bfd82ba5dc20637a7acdbbc943ea675720647fa`.

Kandidaten er bygget av en separat v2-generatorkopi med closure-liste-ABI, fangbare closure-feil, eksisterende GC-binding og epoch-sekundaliaser. En eksplisitt Linux-binding utelater tre macOS-private pthread-wrappere og avviser gjenværende direkte referanser. Den offentlige tråd-/pool-backenden er ikke kvalifisert av denne eksklusjonen.

Faktisk Linux x86-emulering består fem CLI-/kompilator-/tidskontroller. Kandidaten og dens No-generator bygger deretter to generasjoner med byteidentisk NCB og CLI, uten installerte Python/C/Zig-kompilatorer på de kontrollerte standardstiene. Kildeporten kvalifiseres separat. Dette er ikke aktiv produksjonsintegrasjon, fysisk x86-vert, full runtimegodkjenning eller seedpromotering. Ingen ordinær manifestvelger bruker denne katalogen automatisk.
