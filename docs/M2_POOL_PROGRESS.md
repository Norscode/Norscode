# M2 – framdrift frå atomic-kall og ekte trådidentitet

Opt-in-poolbygg skil no atomic-kall i koordinatoren frå atomic-kall i workers. Koordinatorens `std.runtime.shared_atomic_owner.request` validerer request-formatet, pumpar dei opne poolane og kallar deretter den ordinære delte atomic-ABI-en. Strukturelt ugyldige requests utløyser ikkje pumping. Generasjon/aktiv celle blir framleis kontrollert under atomic-låsen.

Pumping skjer før låsen blir teken og bruker eksisterande claim/lease-, kopierings- og fullføringskontrollar i tekstdriveren. Dermed kan submit følgjast av ei atomic-venteløkke utan eit særskilt status/wait-kall for å starte oppgåvene. Dette er kooperativ framdrift i koordinatoren; ingen bakgrunnstråd for scheduler er innført. Workers bruker framleis basis-ABI-en direkte, med privat heap og utan tilgang til koordinatorens adapterkontekst.

Statiske `builtin.thread_current_id()`-kall og uoverstyrte plain-kall med null argument blir bundne til ein ny privat `shared_atomic_os.self_id`-hook. Han kontrollerer arena/magic og bruker den eksisterande OS-importen `pthread_self`; han tek ikkje atomic-låsen. Resultatet blir boksa i den kallande trådens private GC-heap. Ein vanleg brukarfunksjon med same plain-namn blir bevart. Feil aritet blir avvist under binding.

Koordinatorbindinga skjer etter at worker- og koordinatorprogramma er skilde. Owner-wrapperen sitt basiskall blir ikkje skrive om til seg sjølv. Bindingstestane kontrollerer dette, at original NCB blir bevart og at dobbel binding blir avvist.

Dette endrar berre den eksplisitte macOS ARM64-poolruta med AOT-register. Standardbygg, dynamiske callbacks, worker-konfigurasjon, scope/capabilities, parkering/fairness og resten av M2 er framleis opne. Den opphavlege native-pool-fixturen er bevart uendra.

[Attestasjonen](attestations/m2-pool-progress-2026-10-29/README.md) viser 3/3 kildetestar utan hopp, ti filer gjennom feature-check og strict-check, og to godkjende native-kandidatar: opphavleg pool-fixture med exit 0 og atomic/GC-regresjon med exit 12. Standardbygg-porten er køyrd på nytt og gir framleis exit 2 med `NATIV-GAP:thread_pool`.
