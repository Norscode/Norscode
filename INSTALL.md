# Installere Norscode

Dette er kortversjonen for å installere Norscode lokalt utan Python- eller C-basert byggeløype.

## Rask installering

På macOS og Linux lastar du ned den signerte runtimebinæren og tilhøyrande
SHA-256-/provenance-attestasjon frå GitHub Releases.
Den prebygde runtimebinæren er bootstrapgrensa; ingen installasjonsskript frå
repositoryet blir køyrt.

Legg deretter installasjonsmappa på `PATH` dersom ho ikkje alt ligg der:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Kontroller installasjonen:

```bash
nc --version
nc doctor
nc verify-seed
```

## Installere frå lokal kjeldekode

Frå repo-rota:

```bash
./bin/nc run tools/install.no
```

Dette brukar `dist/norscode_native` lokalt og installerer via Norscode-eigarlogikken.
På ei ny maskin må den attesterte, prebygde runtimebinæren materialiserast først.
Installert kommando blir:

```bash
~/.local/bin/nc
~/.local/bin/norscode
```

## Installere ferdig releasepakke

Norscode kan også distribuerast som éi enkel releasefil.

Kvar utgåve på GitHub har éi pakke per plattform (`linux-x86_64`, `linux-arm64`,
`macos-arm64`) med ei `.sha256`-fil ved sida av. Pakka er eit vanleg tar-arkiv
med heile Norscode, og treng verken Python, C-kompilator eller andre pakkar.

Første gong:

```bash
mkdir norscode-ny
tar -xf norscode-language-<versjon>-<plattform>.tar -C norscode-ny
./norscode-ny/bin/nc update norscode-language-<versjon>-<plattform>.tar
```

Det installerer til `~/.local/share/norscode`. Legg `~/.local/share/norscode/bin`
i `PATH`, og slett `norscode-ny`. Vel ei anna mappe med `--prefix <mappe>`.

Frå kjeldetreet byggjer du og installerer ei pakke slik:

```bash
./bin/nc package-release 0.1.0
./bin/nc install-release release-artifacts/norscode-language-0.1.0-linux-x86_64.tar
```

Pakker i det eldre formatet går framleis:

```bash
./bin/nc install-release release-artifacts/norscode-language-0.1.0.tar.gz
```

## Oppdatere

```bash
nc update                    # nyaste stabile utgåve
nc update --check            # sjå etter ny utgåve (exit 10 når ho finst)
nc update --version 1.2.3    # ei bestemt utgåve, òg eldre eller førehandsutgåve
nc update --rollback         # byt til den førre utgåva
nc update <pakke.tar>        # utan nett, frå ei fil du alt har
```

Slik held oppdateringa installasjonen trygg:

- Nedlastinga går berre over HTTPS med kontrollert sertifikat, også etter redirect.
- Pakka må stemme med `.sha256`-fila, og med sjekksummen GitHub sjølv oppgjev.
- Den nye utgåva blir pakka ut ved sida av den gamle og prøvekøyrd før ho blir
  aktiv. Bytet er éi atomisk lenkje, så eit straumbrot gjev aldri ei halv utgåve.
- Den førre utgåva blir liggjande for `--rollback`; eldre blir rydda bort.
- Eigne filer blir aldri sletta. Har mappa filer med same namn som Norscode sine og ingen
  installasjon frå før, stansar installasjonen og seier kva som er i vegen. I ei mappe
  med ein eldre installasjon blir slike filer flytta til `tidlegare-filer-<kode>/`.
- Éin installasjon køyrer om gongen. Etter ein avbroten prosess blir låsen overteken
  etter ti minutt, og mellombelse filer blir rydda.

Sjekksummane vernar mot skade og feil på vegen. Dei er ikkje ein signatur: den som
kan publisere utgåver i GitHub-repoet, kan òg publisere ein ny sjekksum.

`nc update` nektar å laste ned når køyretida ikkje kontrollerer TLS-sertifikat.
Det gjeld Linux x86_64-stage0 i kjeldetreet; utgåvepakkane har ei ny køyretid.
CA-lista kjem frå systemet, eller frå `NORSCODE_TLS_CA_FILE`. `NORSCODE_UPDATE_URL`
peikar på eit eige spegl med same JSON-format som GitHub sitt releases-API.

Plattformpakkar blir lagt i `release-artifacts/` når dei blir bygde:

- `Norscode-macos-<versjon>.pkg`
- `Norscode-linux-<versjon>-AppDir.tar.gz`
- `Norscode-linux-<versjon>.AppImage` berre når den valfrie
  `--format appimage-adapter`-vegen blir vald eksplisitt
- `norscode-windows-<versjon>.zip`, når Windows-artefakt finst

## Byggje lokale pakkar

macOS:

```bash
./bin/nc build-macos-app
./bin/nc package-macos-app --format all
```

Linux:

```bash
./bin/nc package-linux-app --format all
```

`all` byggjer berre den Norscode-eigde AppDir-/TAR.GZ-normalflyten. Eit
eksplisitt `--format appimage-adapter` kan bruke plattformverktøyet
`appimagetool`, men dette er aldri ein skjult normalavhengigheit.

Windows-pakke rundt eksisterande `.exe`:

```bash
./bin/nc package-windows-app build/windows/norscode.exe
```

## Normal bruk etter installering

```bash
nc run app.no
nc check app.no
nc startproject mittprosjekt
nc test
nc feature-check app.no
```

Normal installasjon og normal bruk skal gå via `nc`, `norscode`, `dist/norscode_native` og selfhost-runtime. Historiske C- og Python-løyper er ikkje del av normal installasjon.
