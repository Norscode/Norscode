# M2 – streng typesjekk av kilde-CLI

De 80 eksisterende typediagnostikkene i `selfhost/nc_main.no` er rettet ved å korrigere typeangivelsene. Typekontrollen, uttrykkene og kontrollflyten er uendret.

- `nc_køyr_ncb_json_modus`, `nc_køyr_ncb_verdi` og `nc_køyr_ncb_json` returnerer heltall, i samsvar med VM-ens `køyr_ncb` og CLI-ens exitkodekontrakt.
- `køyre_ncb_funksjon` returnerer `verdi`: en brukerfunksjon kan gi både tekst, tall, lister og responsordbøker.
- NCB, funksjonstabeller og HTTP-records bruker `ordbok<tekst, verdi>`. De inneholder faktisk blandede verdier: funksjonsobjekter, lister, tekst, boolske flagg, numeriske felt og nestede ordbøker. Query-parametere kan være tekst eller lister ved gjentatte nøkler. Stiparametere inneholder også boolske matchmarkører.
- Rene HTTP-headerkart beholder `ordbok<tekst, tekst>`.
- Allow-metodekart bruker `ordbok<tekst, boolsk>`; `sann` er en verdi, ikke et typenavn.

`verdi` er den eksisterende dynamiske verditypen som også brukes i VM-ens NCB-kontrakt. Ingen diagnose er filtrert, typekontroll slått av eller feilport gjort valgfri. Dette gir riktige kontrakter ved de heterogene grensene; det innfører ikke nye strukturelle recordtyper for hvert enkelt HTTP-/NCB-felt.

Både `./bin/nc check --strict selfhost/nc_main.no` og `./bin/nc feature-check selfhost/nc_main.no` består nå. Den installerte stage-0-binæren er fortsatt uendret; en egen native CLI-kandidat og seedpromotering er ikke levert av denne typekorrigeringen. Den tidligere avvisningen av gammel prebuilt-codegen på depshash er heller ikke omgått eller endret.

[Attestasjonen](attestations/m2-cli-types-2026-10-29/README.md) viser 1/1 CLI-verdikontrakttest og 3/3 eksisterende regresjoner uten hopp, samt den opprinnelige native pool-fixturen bygd/kjørt med exit 0 gjennom ordinære kilde-CLI-argumenter. Den større serve-integrasjonen ble avbrutt uten resultat etter rundt ni minutter og er ikke registrert som bestått.
