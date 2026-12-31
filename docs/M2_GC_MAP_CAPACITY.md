# M2 – eigd kapasitet ved native kartvekst

ARM64-emitteren lagrar GC-kartets kapasitetsstempel i kart-boksen på offset 24: `(collect_epoch << 32) | capacity`. Boksen eig dette ordet og nullstiller det ved oppretting. Ny kapasitet blir registrert etter kopiering. Innsetjing på staden krev både gjeldande epoke og `count < capacity`.

Etter collect kan markøren ha redusert det bevarte payload-området. Eit eldre stempel tvingar derfor kopiering før neste innsetjing. Eksakte kartprodusentar, inkludert BUILD_MAP, startar utan kapasitetstempel. Bump-allokering utan GC er uendra.

Den gamle vakta i første ubrukte payload-par var ikkje trygg: eit eksakt kart eig ikkje nødvendigvis begge orda. Eit gammalt magiord i padding kunne kombinerast med ein fri-liste-peikar som såg ut som epoke/kapasitet. Ved epoke 192 samsvarte øvre peikarhalvdel med epoken på den observerte macOS ARM64-heapen. Feilaktig innsetjing på staden skadde fri-lista og gav overlappande allokeringar.

`tests/test_gc_map_capacity.no` kontrollerer kartverdiar og portklassifisering. Native-fixture plantar den gamle vaktforma berre i eit eigd reservepar og nullstiller eigarstempelet; vekst må kopiere. Ho kontrollerer også reell reservekapasitet, full blokk, epokeskifte og eksakt kartliteral. Ho skriv ikkje GC-kontrollfelt. Køyr native-porten med `NORSCODE_M2_NATIVE_AREA=gc-map-capacity` og eksplisitt kvalifisert CLI/emitter.

Sjå [før/etter-bevis og kvalifisering](attestations/m2-gc-map-capacity-2026-10-31/README.md). Dette avgrensa macOS ARM64-resultatet lukkar ikkje heile M2, andre plattformer, time-/døgnlast eller det eldre adaptive VM-avviket utan eige årsaksbevis.
