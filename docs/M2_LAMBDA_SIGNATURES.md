# M2 – standard- og restargumenter for closures

2026-10-30: Kildefronten bevarer nå standard- og restparametere i lambdaer. Slike hjelpefunksjoner merkes `closure_args_list: true` og tar én intern argumentliste. Prologen kontrollerer brukerens aritet, binder posisjonelle parametere, evaluerer manglende standardverdier i deklarasjonsrekkefølge og bygger en fersk restliste. Vanlige lambdaer beholder den eksisterende faste kallkontrakten.

Standarduttrykk kan bruke tidligere parametere og captures. Navn som bare forekommer i en standardverdi, tas nå også med i capture-analysen. Standardverdier evalueres ved hvert kall der argumentet mangler; eksplisitt null behandles som et oppgitt argument. Mutable standardverdier og tomme restlister deles ikke mellom kall.

Kilde-VM og ARM64 `CALL_VALUE`, `ncb_call_fn` med closure-verdi og closure-metodefelt gjenkjenner listekontrakten. Closure-payload beholder 32 byte og tagg 8; feltet ved offset 24 er nå liste-ABI-flagget (1 for listekontrakten, ellers 0). GC følger samme capture-felt og payloadstørrelse som før. Feil bruker-aritet gir `AritetsFeil` fra den genererte prologen.

[Attestasjonen](attestations/m2-lambda-signatures-2026-10-30/README.md) dekker faktisk kildekompilering, kilde-VM og native kjøring med og uten GC, samt eksisterende callback-/feilregresjoner. Denne kildefronten er senere samme dato fulgt av en [ny full CLI-kandidat](M2_CLI_SIGNATURE_CANDIDATE.md), der vanlig compile/run/run-ncb-pure/native-bygg er kvalifisert med den innebygde kompilatoren og VM-en. Installert stage-0 er fortsatt uendret.

Vanlige direkte closure-/metodekall beholder grensen på sju brukerargumenter. x86-generatorens samlede og fragmenterte innganger avviser den nye listekontrakten eksplisitt; x86-støtte gjenstår. Dette er ikke full signaturparitet for navngitte dynamiske funksjoner, alle linker-/OS-veier eller hele M2. Ingen seed eller prebuilt-hash er promotert.
