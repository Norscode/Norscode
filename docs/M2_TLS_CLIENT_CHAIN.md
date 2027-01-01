# Sertifikatkjeder i TLS

`std.tls13_session.ny_klient` støtter `client_cert_chain`: ei ikkje-tom
liste med DER-sertifikat, leaf først og deretter mellomsertifikata i
signaturrekkjefølgje. Rota kan sendast til slutt, men gir aldri tillit hos
mottakaren utan at ho er konfigurert lokalt.

```norscode
la klient = tls.ny_klient({
    "priv": ephemeral_priv,
    "hostname": "example.test",
    "ca_der": server_ca_der,
    "client_cert_chain": [client_leaf_der, client_intermediate_der],
    "client_priv_seed": client_leaf_seed
})
```

`priv` og `client_priv_seed` er 32 byte. Klientsignaturen er avgrensa til
Ed25519. `client_cert_der` kan framleis brukast åleine. Dersom begge
sertifikatopsjonane er oppgitt, må `client_cert_der` vere byteidentisk med
første element i `client_cert_chain`. Ei eksplisitt tom kjede, tomme
sertifikat, ugyldige byteverdiar eller feil nøkkelstorleik blir avvist ved
oppretting. Utan sertifikatopsjonar er klienten utan klientidentitet.

Klienten sender kjeda berre når tenaren ber om klientsertifikat. Alle
CertificateEntry-felt har tomme utvidingar; request_context er tom som i
den støtta handshake-flyten. Den komplette Certificate-meldinga inngår i
transcript før CertificateVerify og Finished. Identitet og seed blir
kopiert ved oppretting. Endring av opsjonslistene etterpå endrar ikkje
den utgåande kjeda.

Serveren har tilsvarande `cert_chain`, med leaf først:

```norscode
la tenar = tls.ny_tenar({
    "priv": ephemeral_priv,
    "cert_chain": [server_leaf_der, server_intermediate_der],
    "priv_seed": server_leaf_seed
})
```

`cert_der` kan framleis brukast åleine, og må matche første oppføring når
begge opsjonane er oppgitt. Serveren kopierer Certificate-melding og
signeringsseed ved oppretting. Utan sertifikatopsjonar kan eksisterande
råpinna testidentitet veljast med `id_seed`. `priv_seed`/`id_seed` er
32-byte Ed25519-seed, medan `priv` er den separate 32-byte ECDHE-nøkkelen.

`ocsp_der` blir sendt som status_request-utviding berre på leaf, også når
kjeda har mellomsertifikat. Responsen kan vere høgst 65527 byte slik at
16-bit utvidingslengder ikkje blir avkorta. Utsending inneber ikkje
kryptografisk OCSP-verifisering; `require_ocsp` feilar framleis stengt.

Byggaren kontrollerer byte og TLS sine 24-bit lengdefelt. Det skjer inga
lokal kjedebygging, omordning eller sertifikat-/nøkkelmatching ved
oppretting; mottakaren validerer desse. Både klient- og server-flight blir delte i records med høgst 16 KiB
plaintext, med eigne
handshake-sekvensnummer. Tenaren samlar fragment på tvers av records og
motta-kall før Certificate/CertificateVerify/Finished blir validerte.
Maksimal utgåande flight og dekryptert samlebuffer er 1 MiB; eksisterande
1 MiB-grense for rå transportbuffer gjeld òg. Del store leveransar i
fleire motta-kall. Klienten har òg 1 MiB-grense for ufullstendige
servermeldingar og dekryptert samlebuffer. ServerHello er framleis ein
eigen plaintext-record før den krypterte server-flighten.

Ved mTLS konfigurerer tenaren `require_client_cert` og `client_ca_der`.
Mottaket kontrollerer clientAuth/KU, full kjede og Finished. Applikasjonen
må sjølv autorisere identiteten i `peer_subject`.

Klienten krev denne rekkjefølgja i den sertifikatbaserte server-flighten:
EncryptedExtensions, valfri CertificateRequest, Certificate,
CertificateVerify, Finished. Kvar melding kan berre kome éin gong.
CertificateRequest etter Certificate og ekstra byte etter Finished blir
avvist. Fragmentering endrar ikkje denne rekkjefølgja. Feil i offentleg
`motta` avsluttar sesjonen og nullstiller `peer_verified`.
Dette er ikkje støtte for PSK-/resumption-flight eller full validering av
innhaldet i alle extension-/CertificateRequest-felt.

Når klientens `motta` fullfører handshaken, blir komplette records etter
server-Finished lagra framfor eventuell ufullstendig transportrest.
Byt deretter til `motta_app`, som også tek med denne bufferen:

```norscode
la resultat = tls.motta_app(klient, []) // tøm ferdig mottekne records
// seinare: tls.motta_app(klient, nye_transportbyte)
```

Resultatet har `status` (`ok`, `ventande`, `lukka`, `feil`), `feil` og `meldingar`.
Kvar melding har `type` og `plaintext`; type 23 er applikasjonsdata, type
21 er eit godteke varsel (close_notify eller user_canceled). Fatal eller
ugyldig alert stenger sesjonen med feil. Tom input kan brukast for å lese
allereie mottekne records. Ei ufullstendig record blir bevart til neste
kall. `ok` med tom meldingsliste kan tyde at post-handshake er handsama.

NewSessionTicket blir berre godteke hos etablert klient; tenaren avviser
ticket sendt frå klienten. KeyUpdate er tillate i begge retningar. Direkte
`post_handshake` krev etablert sesjon med eksplisitt rolle.

NewSessionTicket og KeyUpdate blir handsama internt av `motta_app`; ikkje
kall `post_handshake` på dei same byta igjen. Ved førespurd KeyUpdate må
kallaren framleis sende svaret via eksisterande `key_update`. Feil stenger
sesjonen og gir ingen meldingar frå den feilande batchen. Rå inputbuffer
er avgrensa til 1 MiB. `dekrypter_app` er framleis eit lågnivå-API for éi
komplett record; bruk éin mottaksstil slik at sekvensnummer ikkje blir
forbrukte to gonger. Serveren bevarer òg app-records i same levering som klient-Finished,
men først etter at eventuell klientkjede og Finished er godkjende. Bruk
`tls.motta_app(tenar, [])` etter fullført handshake for å lese dei.
Ugyldig Finished stenger sesjonen utan å levere appdata.

NewSessionTicket krev ikkje-tom ticket, avgrensa nonce-/ticketfelt og
nøyaktig total utvidingslengde. Kvar utvidingsoppføring må ha komplett
header og body, og same type kan berre finnast éin gong per ticket.
`early_data` (42) må ha nøyaktig fire byte; ukjende utvidingar blir
lengdekontrollerte og ignorerte. Fleire tickets kan bruke same type kvar
for seg. Parseren lagrar ikkje tickets, og godteken early_data-metadata
aktiverer verken resumption eller 0-RTT. Ticket-lifetime-policy er ikkje
lagt til her; alle tickets blir framleis forkasta etter parsing.

`close_notify(s)` returnerer ein kryptert avslutningsrecord som transport-
eigaren må sende. Funksjonen stoppar lokal appskriving og KeyUpdate, men
lesing kan halde fram til motparten sender sitt varsel. Gjenteke kall
gir tom byte-liste. Mottatt close_notify gir `motta_app` status `lukka`:
leseretninga er stengd, medan skriving er tillaten til eige close_notify.
Når begge retningar er stengde, er fasen `avslutta`. Normal avslutning
bevarer peer-identiteten; feil nullstiller `peer_verified`.

Transporteigaren må kalle `transport_slutt(s)` ved EOF. Funksjonen gir
`sann` berre når autentisert close_notify er motteke og sesjonen ikkje
har feila. EOF utan varsel er trunkering og stenger med feil. Ingen
socket blir lesen eller lukka av desse funksjonane. Profilen avviser
byte/records etter motteke close_notify, også etterfølgjande byte i same
batch. Dette er ein streng avslutningsprofil; full alert-interop gjenstår.

Prøver og avgrensingar er dokumenterte i
[attestasjonen](attestations/m2-tls-ticket-extensions-2026-10-31/README.md).
Dette er ikkje ei erklæring om at M2 eller all TLS-støtte er ferdig.

Den første handshaken kontrollerer no lengder og duplikatar i
EncryptedExtensions og CertificateRequest før innhaldet blir lagt til
transcriptet. CertificateRequest må ha tom kontekst og ei korrekt avgrensa
signature_algorithms-liste som tilbyr Ed25519, som er klientens støtta
signaturalgoritme. Certificate krev òg tom kontekst; post-handshake
autentisering er ikkje implementert. Ukjende, velavgrensa utvidingar i
CertificateRequest/NewSessionTicket blir ignorerte. Certificate-kodeken kan
lese ukjende typar, men sesjonen krev samsvar med tilbodet.
EncryptedExtensions har i tillegg den avgrensa svarprofilen nedanfor.

Hello-mottaket krev no nøyaktig body-lengd, session_id på høgst 32 byte,
korrekt legacy-versjon/kompresjon, komplette utvidingar utan duplikatar og
konsistente key_share-lengder. X25519-nøklar må vere 32 byte. Sesjonslaget
krev at ClientHello tilbyr TLS 1.3, ChaCha20, X25519 og Ed25519, som den
noverande serverprofilen brukar. Klienten avviser ServerHello som vel
annan suite/versjon eller ekkoar ein session_id han ikkje sende. Den reine
kodek-parseren kan framleis lese andre suite-verdiar for inspeksjon; denne
aksepten inneber ikkje støtte i sesjonslaget. HelloRetryRequest og
fragmentert Hello er ikkje implementerte i denne profilen.

SNI-kodeken krev no nøyaktig ServerNameList-lengd og eitt ikkje-tomt
host_name. Den lokale DNS-profilen støttar ASCII-bokstavar, tal og bindestrek,
med 1–63 teikn per label og høgst 253 totalt; tomme labelar, bindestrek i
kanten, kontrollteikn, avsluttande punktum og IP-litteralar blir avviste.
A-labelar kan sendast som ASCII, men Unicode-/IDNA-konvertering blir ikkje
utført. Byggaren avviser ugyldige DNS-namn og IP-tekst; for gyldig IPv4/IPv6
utelèt han SNI. Sesjonens hostname blir framleis brukt til sertifikatkontroll.
ServerHello godtek berre supported_versions og key_share i denne profilen;
PSK og andre ikkje-tilbydde eller ukjende SH-utvidingar blir avviste.
Sjå [RFC 6066 §3](https://www.rfc-editor.org/rfc/rfc6066.html#section-3) og
[RFC 8446 §4.2](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.2).

ChangeCipherSpec blir berre ignorert som ein ukryptert record med nøyaktig
éin byte, verdien 1, etter sendt/motteke ClientHello og før motpartens
Finished. Klienten handterer dette i vent_sh/vent_flight, serveren etter
ClientHello og i vent_cfin. CCS inngår ikkje i transcriptet og brukar ikkje
krypterte sekvensnummer. Komplette records etter ClientHello i same levering
blir kontrollerte i staden for å forsvinne; berre gyldig CCS er tillate i den
fasen. Ugyldig body, for tidleg CCS og kryptert CCS blir avviste. Records
etter Finished blir som før bevarte for motta_app, som avviser CCS når dei
blir konsumerte. Dette er kompatibilitetsmottak; sendaren legg ikkje til CCS.
Grunnlag: [RFC 8446 §5](https://www.rfc-editor.org/rfc/rfc8446.html#section-5).

Record-framing brukar no separate grenser: høgst 16 384 byte for ukryptert
innhald og 16 640 byte for kryptert record-body. Ukjende ytre typar, tom
ukryptert handshake og kryptert body under 17 byte blir avviste frå komplett
header, før resten blir samla inn. ChaCha20 og AES-GCM brukar same kontroll
av dekryptert innhald: tom handshake/alert blir avvist også med padding,
medan tomme appdata framleis er gyldige og brukar eitt sekvensnummer.
Begge sendarane avviser òg tom handshake/alert. Dette kjem i tillegg til
sesjonens eksisterande fase-, alert- og fragmentkontroll.
Grunnlag: [RFC 8446 §§5.1–5.4](https://www.rfc-editor.org/rfc/rfc8446.html#section-5.1).

Kjende utvidingstypar frå TLS 1.3-tabellen blir no kontrollerte mot
meldingskontekst i EncryptedExtensions, CertificateRequest, Certificate og
NewSessionTicket. CertificateRequest.signature_algorithms_cert får òg
vektorlengdekontroll. Dette er ikkje full validering av kvar utvidingsbody.
EncryptedExtensions-sesjonsprofilen godtek berre tom server_name-kvittering
når SNI faktisk var med i ClientHello, og ei korrekt avgrensa ikkje-tom
supported_groups-liste. Andre svar, også ukjende typar, blir avviste fordi
denne klienten ikkje tilbyr dei. Det aktiverer ikkje ALPN, PSK eller 0-RTT.
Full semantikk for dei andre CertificateRequest-utvidingane er framleis
open. CertificateEntry-tilbodskontrollen er skildra nedanfor.
Grunnlag: [RFC 8446 §4.2](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.2).

ClientHello ber no eksplisitt om OCSP-status med ein status_request-vektor,
og sesjonen registrerer tilbodet frå den faktiske meldinga. Serveren sender
konfigurert OCSP-stapling berre når ClientHello har ei strukturelt gyldig
OCSP-forespørsel; elles sender han same kjede utan stapling. Respondent-ID-
og request_extensions-vektorane blir lengdekontrollerte, utan ny DER-policy.
Klientmottaket krev at kvar CertificateEntry-utviding vart tilbydd: dagens
profil tilbyr berre status_request. Serverens CertificateRequest tilbyr
ikkje CertificateEntry-utvidingar, så serveren avviser slike i klientkjeda,
inkludert ukjende typar. Den generelle Certificate-parseren bevarer typane
for denne kontrollen. OCSP er framleis metadata, ikkje ny revokasjonstillit;
require_ocsp avsluttar framleis med eksplisitt feil fordi kryptografisk
OCSP-verifisering manglar. Ingen SCT eller andre nye sertifikattilbod blir
aktiverte.

CertificateRequest kontrollerer no at status_request/SCT er tomme, og at
certificate_authorities/oid_filters har komplette ytre og indre vektorar.
CA-namna er framleis hint; denne kontrollen gjer ikkje full DN-/OID-DER-
validering. Ikkje-tomme OID-filter kan ikkje handhevast av dagens klient;
då blir identiteten halden tilbake. Tom filterliste endrar ikkje utvalet.
Klientkjeda blir kontrollert mot signature_algorithms_cert, eller
signature_algorithms når førstnemnde manglar. Den avgrensa profilen kjenner
Ed25519, RSA-PKCS1-SHA256 og ECDSA-SHA256 som sertifikatsignaturar; andre
signaturar gjer kjeda ueigna. Siste sjølvutstedte sertifikat og den gamle
32-byte pin-profilen har eksplisitte unntak. Klientens CertificateVerify er
framleis Ed25519.
Når klienten manglar ei eigna kjede, sender han tom Certificate og deretter
Finished, utan CertificateVerify. Mottakaren kan framleis krevje identitet:
dagens require_client_cert-server avviser tom klientkjede med eksplisitt
feil. Tom serverkjede blir avvist før CertificateVerify. Dette gir ikkje
valfri mTLS-policy hos serveren.

Motta, post_handshake, motta_app og feil under etablert dekrypter_app brukar
no same avbruddsveg: fase feil, peer_verified usann, tomme inbuf/hs_buf/
postbuf, stengd lesing/skriving og inga ventande KeyUpdate-plikte. Dette er
logisk opprydding, ikkje minnezeroisering av trafikklyndomar. dekrypter_app
fangar òg interne unntak og returnerer feil utan plaintext. Førehandskontroll
av normal read_closed/ikkje-etablert fase bevarer eksisterande tilstand;
normal halvstenging skal ikkje bli ein fatal feil berre ved eit leseforsøk.
transport_slutt krev både normal sluttfase/autentisert close og tomme
mottaksbufferar for å melde rein avslutning. Ventande byte gir trunkerings-
feil og same opprydding. Tomme appdata og vanleg halvstenging er uendra.

start krev no kjend rolle, fase start, tomt transcript og opne retningar.
Klienten sender ClientHello berre frå ei ubrukt sesjon; serveren returnerer
som før ingen startbyte medan han ventar på ClientHello. Avvist start kastar
feil før tilstanden blir endra. Gjenteken start kan dermed ikkje skrive
over handshake, etablert sesjon, halvstenging eller permanent feil.
Konstruktørane kopierer no ephemeral privatnøkkel og tillits-/CRL-/OCSP-
bytefelt som vart haldne som innreferansar. Seinare endring av innlistene
endrar ikkje den oppretta sesjonen. Dei eksisterande identitetskopiane blir
behaldne; dette er ikkje ei uforanderleg innpakking av sjølve sesjonsordboka.

Record-API-ane for ChaCha20-Poly1305 og AES-128-GCM krev no heiltalsbyte
0–255 i nøkkel, IV, plaintext og heile innkomande record. Boolsk verdi,
tekst og tal utanfor området blir avvist før AEAD. Sendar kastar feil;
mottakar returnerer feil utan plaintext. Bytebuffer som record er framleis
støtta. Avvist appskriving brukar ikkje eit sekvensnummer. Dette innfører
ikkje ny policy for nøkkelbrukstid eller maksimal sekvensteller.
