# Pool-bygg: dynamiske kilder og bevarte NCB-input

Pool-emitteren kompilerer både brukerprogrammet og `selfhost/native_execution/worker_pool_runtime.no` til separate NCB JSON-bunter. Runtime-importøren blir nå eksplisitt inkludert i native-portens kildeøyeblikksbilde, med transitiv `bruk`-lukking. `bin/nc`, som utfører disse kompileringene, inngår også.

Med `NORSCODE_POOL_EVIDENCE=1` oppretter emitteren `<output>.pool-evidence`. En eksisterende bevismappe avvises for å hindre sammenblanding av løp. Mappen inneholder:

- før/etter-hash for brukerimporter, runtime-importer, emitterimporter og installert kompilator;
- de to faktiske NCB JSON-inputene, egne SHA-256-filer og rå prosessresultater fra kompileringene;
- sluttverdict med `complete`, `source_stable` og `outcome` (`built` eller `rejected`). Et påbegynt løp har først `incomplete`.

Inputene kopieres før parsing, fletting og kodegenerering. De tilfeldige temporærfilene ryddes fortsatt, mens beviskopiene beholdes også ved forventet stubbavvisning eller annen etterfølgende feil. Feil før begge kompileringene er ferdige kan gi ufullstendig bevis; dette blir ikke godkjent. Kompilatorfeil må fortsatt leses fra de ytre råloggene. Sluttkontrollen avviser kildedrift eller manglende input og lar ikke et vellykket bygg alene gi grønt prosessresultat.

Den gjeldende CLI-en starter pool-emitteren uten miljøarv. Native-porten skriver derfor også `<output>.pool-evidence-request` med eksakt innhold `norscode-pool-evidence-v1` og linjeskift før byggstart. Emitteren leser forespørselen ved den allerede eksplisitte output-stien; ukjent innhold gir feil. Dette kvalifiserer bevisfangsten gjennom eksisterende CLI uten ny binær eller stage-0-promotering. Miljøflagget kan fortsatt brukes ved direkte emitterkjøring.

Native-porten aktiverer fangsten og krever gyldig pool-bevis for de fire reelle pool-byggene. Bevisets før-snapshot må være en identisk delmengde av portens før-snapshot. Begge NCB-kopier må stemme med sine hashfiler og ha vellykket kompilatorstatus. Negative stubbkontroller må ha `rejected`; positive bygg må ha `built`. `NORSCODE_M2_NATIVE_AREA=pool` velger disse fire kontraktene uten å endre registerets 64 kontrakter. `pool-state` og `pool-values` er ordinære native-bygg og inngår ikke i dette utvalget.

Manifestet markerer kravet med `pool_evidence=required-v1`. Den separate No-oppsummereren validerer dette igjen; gamle manifester beholder sitt opprinnelige, svakere bevisomfang. Manglende eller manipulert pool-bevis avvises selv om tabellen og sluttverdict er grønne.

Dette dekker den identifiserte dynamiske pool-importøren og gjør NCB-inputene tilgjengelige for diagnose. Det er ikke kontinuerlig filovervåking, signert attestasjon, bevis mot endring fulgt av gjenoppretting mellom sjekkpunktene eller en full kald bootstrap. Bygg med feil kan etterlate en outputfil; bare godkjent prosessstatus og bevis tillater videre kjøring. Ingen stage-0-promotering inngår.

[Kvalifisering og råbevis](attestations/m2-pool-provenance-2026-10-31/README.md).
