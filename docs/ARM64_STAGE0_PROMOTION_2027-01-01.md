# ARM64-stage0: promotering 2027-01-01

Linux- og macOS-stage0 for ARM64 er bytte ut etter godkjenning frå eigaren i PR #284.

| Mål | Byte | Ny SHA-256 | Førre SHA-256 (rollback) |
| --- | ---: | --- | --- |
| Linux ARM64 | 32 503 156 | `8ed183c1d394452a08b54b08e72a179ed287f970c6ecf3dcc4d82528bff27277` | `fc7dfd79dbfb824e100d0bc8b6a0c74d3881211e73b94f3418774a72226c0038` |
| macOS ARM64 | 32 945 689 | `aecaefe5eedbde7caa68ad9fb7e5818a0a099b9325a71d4c11bae60d1e909245` | `a5d7ac91fd51559ff3c6dd926d66f6aac55e6aac60bb667ee77e72565916a978` |

## Bevis

- [ARM64-køyring 53153568916](https://github.com/Norscode/Norscode/actions/runs/53153568916) på
  `bbee42a5` bygde same kandidatar. Det lokale bygget gav same SHA-256.
- Alle seks seed-testskår bestod på ekte Linux ARM64 og macOS ARM64: 260 bestått, 0 feila,
  6 plattformhopp. Runtime-gap-porten var grøn i alle seks.
- Dei to byte-paritetsjobbane feila på same køyring, sidan stage0 då var ulik kandidatane. Dei må
  vere grøne på promoteringscommiten før PR-en kan flettast.

## Andre byte same dag

Kjeldekoda blei retta etter den fyrste promoteringa (JSON, indeksering, nettenar, `nc update`), så
stage0 er bytt éin gong til etter same godkjenning.

| Mål | Byte | Ny SHA-256 | Førre SHA-256 (rollback) |
| --- | ---: | --- | --- |
| Linux ARM64 | 32 434 372 | `86250337e6021a13a9f0958e1794914fd383d0ca72fef8a1d19f51c803d35ca1` | `8ed183c1d394452a08b54b08e72a179ed287f970c6ecf3dcc4d82528bff27277` |
| macOS ARM64 | 32 879 641 | `eda560fd5d0a9d952b3f0674214441f0bd7779432b62b98e1e4124355283f822` | `aecaefe5eedbde7caa68ad9fb7e5818a0a099b9325a71d4c11bae60d1e909245` |

- [ARM64-køyring 53197260815](https://github.com/Norscode/Norscode/actions/runs/53197260815) på
  `3babd5a3` bygde same kandidatar som det lokale bygget.
- Alle seks seed-testskår bestod på ekte Linux ARM64 og macOS ARM64 i den køyringa.

## Framgangsmåte

Bytet er gjort med `tools/runtime_promotion_core.no`, køyrd på den førre ARM64-stage0 (qemu).
Linux x86-64-stage0 går tom for GC-heap (1 GiB) når verktøyet les fleire filer av denne storleiken
i éin prosess. Byte-lista doblar seg òg frå 2^25 byte (33 554 432), så ein ARM64-stage0 over den
grensa kan ikkje lesast med `fil_les_binær` på Linux x86-64-stage0.

Rollback-kopiane ligg i `bootstrap/stage0/rollback/` og er pinna i
`tools/active_surface_allowlist.txt`.
