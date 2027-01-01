# M2 – moduloperandar og finally-mål

Oppfølging: [ny full CLI og native kodegenerator](M2_NATIVE_CODEGEN.md) baker nå inn rettelsen, består loaderporten med 21 ugyldige varianter og gjenskaper denne arbeidspakkens native binær byteidentisk via rask byggvei. Beviset nedenfor beskriver den tidligere separate native kilde-VM-prøven.

2026-10-30: ferskt native ARM64-bygg består med `uløyste=0 stubba=0`; kjøring med både rask VM og skyggeheap har exit 0, eksakte markører og tom stderr. Loaderport 5/5, sju hovedprøver, fire skyggeheapprøver, tre kompatibilitetsprøver og to porttester består. Feature-/strict-check for seks filer er grønne. Første bygg nådde ti-minuttersgrensen; en fersk omkjøring med lengre budsjett består. [Attestasjon og rålogger](attestations/m2-module-operands-2026-10-30/README.md).

Forhåndsvalideringen av moduler avviser nå flere felt som tidligere kunne bli tekstkonvertert under kjøring: valgfri moduloperand i `LOAD_GLOBAL`/`STORE_GLOBAL`, valgfri catch-type i `TRY_BEGIN` og de tre målene i `FINALLY_END`. Modul- og catch-operandene må være tekst, men tom tekst er fortsatt tillatt. Finally-mål må være ikke-tom tekst. Lambda-captures må være unike, ikke-tomme tekstnavn.

Den felles kodeverifikatoren kontrollerer nå også at fortsettelsesmålet i `FINALLY_RUN` finnes. Instruksjonen hopper først til aktiv cleanup og bruker dette målet som videre fortsettelse. Tidligere var bare andre hopp-/finally-mål kontrollert.

Den nye modulprøven har sju ugyldige bytekodevarianter. Hver prøves både ved førstegangsinnlasting og reload med korrekt trust-hash. Hele funksjonsregisteret må være byteidentisk etter avvisning, og eksisterende dispatch må fortsatt virke. En gyldig finally-modul lastes deretter, kjører cleanup og returnerer 4; modulens generasjon øker bare ved gyldig reload. Den tidligere preflight-prøven kjøres i samme native-pakke.

Dette er strukturell operand- og målvalidering. Full stack-/kontrollflytanalyse, balansering av try-/cleanup-stakker, alle metadatafelt, ressursgrenser og atomisitet ved JIT/OOM/commit er fortsatt åpne. Native-prøven kompilerer og bruker dagens kilde-VM, ikke den gamle CLI-kandidatens innebygde modul-loader. Ingen ny full CLI eller stage-0-promotering inngår.
