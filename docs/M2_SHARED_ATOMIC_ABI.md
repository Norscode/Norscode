# M2 – delt atomic-ABI i opt-in poolbygg

`builtin.atomic_operation` og `std.runtime.atomic` er koblet til den delte int64-kjernen i den eksplisitte macOS ARM64-poolbyggeveien. Bindingen skjer før worker- og koordinatorprogrammene skilles. Den ordinære atomic-wrapperens feilbehandling beholdes. En brukerfunksjon med navnet `atomic_operation` overstyres ikke.

Backend er `norscode-shared-int64`, ABI er `norscode-atomic-v1`. Direkte builtin-kall uten ABI-felt støttes; feil eksplisitt ABI avvises. Verdier må være int64, uten tekst-/boolsk-konvertering. Operasjonene er create, load, store, exchange, fetch_add, compare_exchange, fence og destroy.

Handtak er kanonisk tekst `ncat1:<slot>:<generation>`; ingen adresse eller NcVal krysser worker-grensen. Parseren avviser fortegn, innledende nuller, ukjente versjoner, overflyt og ugyldige grenser. Kjernen validerer aktiv celle og generasjon under lås. Handtak er prosesslokale identifikatorer, ikke sikkerhetskapabiliteter eller persistente referanser mellom programkjøringer.

Alle operasjoner bruker kjernens OS-trådeide lås og gir minst sekvensiell konsistens. ABI-en validerer likevel forespurt minneordning: load avviser release/acq_rel, store avviser acquire/acq_rel. CAS-failure må være relaxed, acquire når success tillater acquire, eller seq_cst når success er seq_cst. Release success tillater bare relaxed failure. Fence tar og slipper samme lås. `consume` er ikke del av denne ABI-en.

32 samtidige celler, versjons-/generasjonsgrenser, int64-wrap og opprydding etter joins følger [kjernens kontrakt](M2_SHARED_ATOMIC_CORE.md). Oppbrukt versjon og arena returnerer feilstatus; CAS-miss returnerer ok med success=usann og uendret versjon.

Et senere steg har lagt til [koordinator-pumping fra atomic-kall og thread_current_id](M2_POOL_PROGRESS.md). Den opprinnelige pool-fixturen består nå i opt-in-ruten. Standardbygg-porten og øvrige M2-sluttkrav er fortsatt åpne. Ingen seed er promotert.

[Attestasjonen](attestations/m2-shared-atomic-abi-2026-10-29/README.md) viser 2/2 kildetester uten hopp, feature-check for sju filer og to godkjente native-programmer: den delte ABI-prøven med exit 12 og eksisterende multicallback-poolregresjon med exit 9.
