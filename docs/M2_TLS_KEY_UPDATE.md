# M2 – TLS 1.3 KeyUpdate

Dato: 2026-10-29. Implementert i den ordinære Norscode-sesjonen og koblet til socket-lesebanen. Dette lukker ett konkret TLS-gap, ikke hele TLS-/M2-kvalifiseringen.

Trafikkhemmeligheter utledes med HKDF-Expand-Label og etiketten `traffic upd`. KeyUpdate krypteres under gammel sendenøkkel; neste record bruker ny nøkkel/IV og sekvens 0. Mottak oppdaterer bare mottaksretningen. Dette følger [RFC 8446 §§4.6.3, 5.1 og 7.2](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.6.3).

`key_update(s, request)` returnerer den krypterte handshake-recorden. Etter et autentisert KeyUpdate med request=1 må sesjonen sende request=0 før neste applikasjonsdata; `krypter_app` avviser data mens dette svaret venter. `std.native_gap` sender svaret fra lesebanen og gjør sesjonen terminal ved skrivefeil. Direkte brukere av sesjons-API-et må sende recorden selv.

Post-handshake-parseren aksepterer bare request 0/1 og meldingslengde 1. KeyUpdate må avslutte recorden; etterfølgende handshake-bytes i samme record avvises. Fragmentering kan fullføres med samme gamle nøkkel, men andre recordtyper kan ikke avbryte en ufullstendig handshake. Melding før etablert sesjon, ugyldig lengde/flag og ukjente handshake-meldinger gjør sesjonen terminal. NewSessionTicket beholder eksisterende størrelses- og strukturkontroller.

Tester dekker begge retninger, gjentatte nøkkelbytter, binære applikasjonsdata, nøkkel-/sekvenssamsvar, påkrevd svar, gammel nøkkel etter skifte, ugyldig flag/lengde, feil recordgrense og avbrutt fragmentering. Full sesjonstest gjør også nøkkelbytte etter en autentisert handshake med eksplisitt rå testpin. Kildeportens TLS-utvalg er utvidet fra ni til ti tester.

En separat nybygd macOS ARM64-kandidat for `test_m2_tls_key_update.no` skal gi exit 0, `M2 TLS KeyUpdate OK` med linjeskift og tom stderr. Den native TLS-session-porten bygger den komplette oppdaterte loopback-testen.

Gjenstående: full X.509-kjede med constraints, kryptografisk OCSP, live interop og uavhengig sikkerhetsgjennomgang. Automatisk rekey ved AEAD-bruksgrenser, garantert sletting av tidligere nøkkelmateriale og en komplett plattformmatrise er ikke kvalifisert her. Ingen OpenSSL-fallback eller ekstern kryptomotor er lagt til.

Sekvensgrensa i den signerte 64-bit-profilen er no 2^63−2. Neste verdi,
2^63−1, er ein ubrukt stoppsentinel som kan lagrast utan overflow. Dette er
ein konservativ lokal grense, ikkje støtte for heile TLS sitt uint64-rom.
Record-API-ane avviser negative sekvensar og stoppsentinel før AEAD.
Sesjonen reserverer siste støtta sekvens til KeyUpdate eller close_notify:
krypter_app kastar feil ved grensa utan å endre tilstand. KeyUpdate blir
sendt under siste gamle sekvens og nullstiller deretter trafikkretninga.
Mottakaren kan autentisere same record og nullstille si mottaksretning.
close_notify kan i staden avslutte ved grensa. Mottak med uttømd teljar
gir permanent sesjonsfeil utan plaintext. Grensa gjeld begge record-cipherar;
dagens sesjonsprofil brukar ChaCha. Dette er ikkje automatisk rekey eller
kvalifisering av dei strengare, cipher-spesifikke AEAD-bruksgrensene.

AES-128-GCM sitt separate record-API har no ei strengare lokal grense:
2^24 records per nøkkel, med sekvens 0..16777215. Neste sekvens blir avvist
både ved kryptering og dekryptering, også for ein elles autentisk record.
Dette er konservativt under grensa på 2^24.5 fullstore records omtalt i
[RFC 8446 §5.5](https://www.rfc-editor.org/rfc/rfc8446.html#section-5.5).
Alle innhaldstypar tel; grensa er ikkje konfigurerbar oppover. Eksisterande
ChaCha-grense og dagens ChaCha-sesjon/transport er uendra av AES-regelen.
Record-laget er statlaust: kallaren eig nøkkel-epoken og må starte på 0,
auke sekvensen for kvar record og aldri nullstille han med same nøkkel/IV.
Ein ny trafikklyndom gir ny nøkkel/IV og kan starte ein ny epoke på 0.
Dette legg ikkje til AES-forhandling i sesjonen eller automatisk AES-rekey.

krypter_app_med_oppdatering(s,data) er no sendebana for ChaCha-transporten.
Ho returnerer anten ein app-record, eller KeyUpdate(request=0) under gammal
nokkel etterfolgd av app-record under ny nokkel med sekvens 0. Dette skjer
ved den reserverte sekvensgrensa eller naar eit KeyUpdate-svar ventar.
Payload, fase, retning og record-input blir validerte foer nokkelbyttet.
Det eksplisitte krypter_app-API-et held fram med aa avvise ved grensa.
Direkte brukarar av den nye funksjonen maa sende heile den returnerte
straumen i rekkjefolje; funksjonen gjer ikkje nettverks-I/O.

std.native_gap sin vanlege skrivar brukar den nye straumen og eksisterande
loekkje for delvis socket-skriving. Krypteringsfeil eller ufullstendig/
feila sending stengjer sesjonen via felles avbruddsopprydding, sidan lokal
nokkeltilstand kan ha gaatt vidare foer peer fekk recorden. Sendefeil ved
KeyUpdate-svar i lesebana brukar no same opprydding. Payloadstorleik blir
framleis rapportert utan kontroll-recordens byte. Dette er ikkje AES-rekey
eller ekstern TLS-interoperabilitetskvalifisering.

TCP-loopback-proeva er no koeyrd paa macOS ARM64 med eksisterande kvalifisert
runtime: sertifikatbasert handshake over 127.0.0.1, automatisk KeyUpdate begge
vegar, autentisert request=1 med automatisk svar, binare appdata og 16384-byte
payload med 31-byte lesingar. Klientens close_notify bevarer lovleg returdata
fraa serveren. Proeva driv sesjons-API-et og den faktiske _tls_send_app-
hjelparen over TCP; ho kvalifiserer ikkje heile den generiske request-
dispatcheren eller ekstern TLS-interoperabilitet. Sandbox nekta lokal bind;
same port bestod med utvida lokal kjoeretilgang. Sjaa
[attestasjonen](attestations/m2-tls-loopback-key-update-2026-10-31/README.md).

Avgrensa native referanse-interop er no bestått mot lokal OpenSSL 3.6.2:
Norscode som klient og server, med og utan paakravd klientsertifikat,
KeyUpdate med etterfolgjande appdata, og negativ vertsnamnkontroll.
Profilen er TLS 1.3 / ChaCha20-Poly1305 / X25519 / Ed25519. OpenSSL er berre
separat testmotpart, ikkje runtime-fallback eller bygg-/CI-avhengigheit.
Den negative proeva lukkar socketen utan TLS-alert og gir forventet EOF
hos referansen; ho er ikkje bevis for korrekt shutdown. Sjaa
[attestasjonen](attestations/m2-tls-reference-interop-2026-10-31/README.md).

Ved utvalde autentiseringsfeil i handshaken returnerer motta no ei ferdig
kryptert fatal-alert i ut, saman med status feil. Vertsnamn gir
bad_certificate(42), uakseptert kjede certificate_unknown(46), ugyldig
server-CertificateVerify decrypt_error(51), ugyldig klient-Certificate
decode_error(50), og manglande paakravd klientsertifikat
certificate_required(116). Kodane folgjer
[RFC 8446 §6.2](https://www.rfc-editor.org/rfc/rfc8446.html#section-6.2).
Klienten brukar ck_hs medan han ventar paa server-flight. Serveren har
allereie sendt Finished og brukar sk_ap medan han ventar paa klient-Finished.
Sekvensnummeret aukar berre naar kryptering lukkast. Deretter blir sesjonen
terminal med felles opprydding, og gjenteken motta sender ingen ny alert.
Utan rett nokkel/fase eller ledig sekvens blir ingen ukryptert fallback sendt.

Transporten sender eventuell ut og gjer saa shutdown, framleis utan aa lukke
fd-en under handle-eigaren. Sendefeil overstyrer ikkje den opphavlege
avvisninga. Direkte sesjonsbrukarar maa sende ut ogsaa ved status feil.
Dette er ikkje full klassifisering av alle parser-/recordfeil eller generell
fatal-alert-handtering i appfasen.

Handshake-recordfeil har no meir presis klassifisering: feil autentiseringstag
bad_record_mac(20), uventa melding/inner-type unexpected_message(10), record-
overflow(22), ugyldig record-lengd decode_error(50), og ugyldig Finished-MAC
eller klient-CertificateVerify decrypt_error(51). Utvalde Hello-syntaksfeil
gir decode_error(50), manglande kompatibel CH-profil handshake_failure(40),
og feil SH-parametrar eller X25519-deling illegal_parameter(47). Uventa
CertificateEntry-utvidingar gir unsupported_extension(110). Lokale handshake-
buffergrenser og fanga interne unntak gir internal_error(80).

Foer skriveretninga har nokkelmateriale kan start/vent_sh sende plaintext-
alert. Etter akseptert ServerHello blir det aldri gjort plaintext-fallback.
Mottatt alert, baade plaintext og autentisert kryptert, blir avslutta utan
svar-alert. Dette innfoerer ikkje ny user_canceled-/warning-policy.

Record-laget avgrensar no heile dekrypterte TLSInnerPlaintext, inkludert
innhald, type og padding, til 16385 byte for baade ChaCha og AES-GCM.
16386 byte blir avvist utan plaintext og med record_overflow(22), sjølv om
innhaldet etter fjerning av padding er kort. Autentisk all-null eller ugyldig
inner-type gir unexpected_message(10), skilt fraa feil AEAD-tag. Sjaa
[RFC 8446 §§5.4 og 6.2](https://www.rfc-editor.org/rfc/rfc8446.html#section-5.4).
Dette er framleis ikkje full klassifisering av alle samansette parser-
kontrollar, varselpolicy eller fatal-alert-sending i appfasen.

## App-recordfeil og fatal-alert (2026-10-31)

`dekrypter_app` har nå `ut` i resultatet. Ved klassifisert recordfeil inneholder
feltet en fatal-alert kryptert med gjeldende appnøkkel og neste skrivesekvens,
laget før terminal opprydding. Kalleren må forsøke å sende dette outputet også
når status er feil. Feltet er tomt ved mottatt fatal-alert, lukket skriveretning,
gjentatt kall etter feil eller mislykket alertkryptering; ingen plaintext-fallback.
Mottatte alerts vurderes før fragmentbrudd, så en fatal-alert ikke blir besvart
bare fordi en post-handshake-melding var fragmentert.

`motta_app` videresender dette feil-outputet og leverer ingen meldinger fra en
batch med dekrypteringsfeil. Andre feilresultater fra motta_app garanterer ennå
ikke ut-felt. Native transport forsøker alert-sending før shutdown i denne
feilbanen. Dens framing-/EOF-/batch-/user_canceled-behandling og den boolske
post_handshake-feilbanen er fortsatt separate oppgaver.

[Prøver og avgrensninger](attestations/m2-tls-app-alert-2026-10-31/README.md).

## Framing og strukturert post-handshake (2026-10-31)

`motta_app` har nå alltid `ut`, også ved venting og framingfeil. Kalleren skal
forsøke å sende ikke-tomt feil-output før transporten lukkes. Allerede genererte
record-/post-handshake-alerts videresendes uten ny kryptering eller sekvensbruk.
`post_handshake_result` gir strukturert feil og kryptert alert før opprydding;
bruk denne når transporten skal svare. Det boolske post_handshake-grensesnittet
beholder tidligere oppførsel uten wire-output.

Native transport bruker den nye varianten og felles terminal feilopprydding
for record-dekryptering, post-handshake og record-overflow. Dette erstatter
ikke native leserens øvrige EOF-/batch-/user_canceled-håndtering.

[Prøver og avgrensninger](attestations/m2-tls-stream-alert-2026-10-31/README.md).

## Felles native mottak (2026-10-31)

Native-leseren bruker nå motta_app og sesjonens inbuf, også for app-records
bevart etter Finished. En transportbatch godkjennes før data fra batchen legges
i plainbuf. user_canceled avslutter ikke leseretningen. close_notify lukker
leseretningen etter at eventuelle appdata er gjort tilgjengelige; skriving
kan fortsette under normal halvstenging. EOF uten komplett autentisert close
er feil. Read-feil og mislykket automatisk KeyUpdate-svar rydder terminalt.
KeyUpdate-svar sendes først når hele innkommende batch er godkjent.

[Prøver og avgrensninger](attestations/m2-tls-native-receive-2026-10-31/README.md).
