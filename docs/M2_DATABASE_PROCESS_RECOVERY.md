# M2: database etter prosessavbrot

Dato: 2026-10-31. Dette er prosesskrasj/recovery på macOS ARM64, ikkje ei full databasegodkjenning.

## Feil og retting

Tidlegare skreiv alle mutasjonar til WAL også inne i ein transaksjon. `begin` oppretta berre ein angre-logg i minnet. Ein avbroten skrivar kunne difor gjere ikkje-committa rader synlege når ein heilt ny prosess opna databasen.

Motoren skriv no `B` ved transaksjonsstart og `K` før angre-loggen blir fjerna ved commit. Recovery utset replay av innramma postar til ein komplett commit-markør finst. Ei ufullført ramme, inkludert ein halv commit-markør, blir fjerna frå WAL før seinare auto-committa skriving. Gamle WAL-filer utan rammer blir framleis lesne. Checkpoint og ny transaksjonsstart under aktiv transaksjon kastar, slik at ikkje-committa data ikkje kan hamne i eit checkpoint.

Rollback brukar framleis angre-loggen og eit fullstendig checkpoint etter at transaksjonen er avslutta. Commit-markøren blir skriven før angre-loggen blir kasta. Ingen automatisk checkpoint blir utløyst av `_wal`.

## Prosessprøve

`tools/m2_database_process_recovery.no` køyrer eit kvalifisert native prøveprogram som separate OS-barn. Kvar database får unik sti i eit nytt område. Skrivaren set eit klart-signal på disk og blir avslutta av prosessløparens tidsgrense, utan database-close. Ein fersk lesar opnar deretter databasen. To av tilfella køyrer også ein separat append-prosess og endå ein lesar.

Fast matrise, tre rundar av fire tilfelle:

- Avbrot etter mutasjon i open transaksjon: berre den tidlegare committa rada er synleg; ny append og ny recovery fungerer.
- Avbrot etter commit-markør, før checkpoint: begge committa rader er synlege.
- Avbrot under kontinuerleg full checkpoint og nye rader: lesaren får ein konsistent radprefiks med rett verdi for kvar rowid.
- Begge checkpoint-variantar blir avviste under aktiv transaksjon; etter at skriveprosessen avsluttar utan commit er rada framleis usynleg.

Filene `.cp`, `.cp2` og `.wal` blir kopierte etter avbrot og før recovery. I første checkpoint-runde fanst ei tom `.cp2` etter at prosessen vart drepen. Dette fangar ei faktisk avbroten kompakteringsskriving; eksisterande checkpoint/WAL gav ein konsistent prefiks på 1030 rader. Dei andre rundane gav 1054 og 926 rader.

Resultat: 12/12 tilfelle, 48 OS-barn totalt, 39 vanlege exit 0 og ni tilsikta timeout/exit 124. Ingen retries. Skrivargrense 1000 ms, andre barn 60000 ms, 1 GiB og 64 filhandtak. Største rapporterte minnetopp: 69 484 544 byte. Alle aksepterte lesarar hadde tom stderr.

## Kontroll og regresjon

Før-rettinga vart reprodusert med faktisk avbroten kjelde-VM-skrivar og ny lesar. Ein strengare native kontroll brukar same endelege prøveprogram/NCB som positivprøva, men byter berre dei fem endra motorfunksjonane til før-versjonen. Kontrollskrivaren blir drepen med exit 124; den ferske lesaren feilar med `assert_eq feilet: 2 != 1`. Alle fire native bygg har null uløyste builtins og null stubbar.

Fire relevante kjeldeprøver består i begge VM-modusar: ny transaksjonsrecovery, eksisterande angre-logg, checkpoint og motorrecovery. Den utvida nye prøva består separat i begge modusar og dekkjer òg gammal WAL, avvist nested begin, faktisk inkrementelt checkpoint, halv commit-markør, rollback og to committa transaksjonar i same WAL. Feature-check består.

## Grenser

Dette prøver OS-prosessavbrot og filrecovery på ein køyrande vert. Det beviser ikkje straumbrot-, diskfeil- eller fsync-durabilitet. Samtidige skrivande handtak, filsystemfeil under commit/rollback og Linux/Windows er ikkje kvalifiserte her. Ei eldre runtime som ikkje forstår transaksjonsrammene må ikkje opne ein ny WAL medan transaksjonen er open. Testen gjev ikkje låsing eller isolasjon mellom fleire samtidige prosessar.

[Bevis og kjeldeavtrykk](attestations/m2-database-process-recovery-2026-10-31/README.md).
