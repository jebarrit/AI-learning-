# OnePlus 3T – tekniske forudsætninger for native Linux

**Version:** 0.5.1 · redaktionel revision 4. december 2026 · designstatus pr. 28. november 2026  
**Status:** Dateret hardware- og kildeundersøgelse; native Linux-opstart var ikke dokumenteret.

## 1. Formål og afgrænsning

Denne tekniske reference sammenfatter hardwareobservationer og kildeundersøgelser for OnePlus 3T. Den kan bruges som udgangspunkt for vurdering af native Linux på ældre ARM64-hardware.

Native Linux adskiller sig fra et Linux-miljø oven på Android ved at starte med egen kernel, initramfs, rootfs og init-system. Nødvendig bootkode, hardwarefirmware og kalibreringsdata er ikke det samme som Android som operativsystem. En headless ARM64-enhed kan eksempelvis anvendes til afgrænsede beregninger eller lokale tjenester, hvis opstart, netværk, administration og driftsstabilitet er kvalificeret.

## 2. Afgrænsning mod andre enheder

OnePlus 6 anvender en anden SoC end OnePlus 3T. Erfaringer fra [Android-forsøget](../technical-guides/oneplus-6-android.md) og [Mobian-forsøget](../case-studies/oneplus-6-mobian.md) giver sammenligningsgrundlag, men deres images, bootprocedurer og SoC-specifikke kernelkonfigurationer kan ikke genbruges direkte. De forskellige forsøgsresultater dokumenterer ikke en generel rangordning af de to enheder.

## 3. Verificeret hardwaregrundlag

| Attribut | Observation |
|---|---|
| Hardwarevariant | OnePlus 3T, A3003 |
| SoC og arkitektur | MSM8996pro (Snapdragon 821), AArch64 |
| CPU | Fire kerner |
| RAM | 6 GB nominelt |
| Lager | 128 GB UFS-variant; eksisterende datapartition rapporterede 113 GiB |
| Kommunikationsmuligheder | USB; Wi-Fi-interface registreret |
| Energi | Integreret batteri; fysisk restkapacitet ikke kvalificeret |
| Udgangspunkt | OxygenOS 9.0.6, Android 9, kernel 3.18.120, låst bootloader |
| Adgang ved forundersøgelse | ADB verificeret |

Observationerne er fra en konkret enhed, ikke et fuldstændigt hardwarebenchmark. Panelvariant og UFS-sektorgeometri er endnu ikke verificeret. Wi-Fi-interfacets tilstedeværelse er ikke bevis for fungerende Linux-Wi-Fi.

## 4. Tekniske referencer

[postmarketOS' enhedsside](https://wiki.postmarketos.org/wiki/OnePlus_3T_%28oneplus-oneplus3t%29) og de nedenfor angivne kernelkilder beskriver mulige udgangspunkter for native Linux. En enhedsprofil, en bootloader, en kernel og et rootfs udgør forskellige afhængigheder; kompatibilitet og faktisk opstart kan ikke sluttes af kildefund alene.

## 5. Kildespor og build-status

Den offentlige referenceimplementering [oneplus3t-pmos-server](https://github.com/arttttt/oneplus3t-pmos-server/tree/c759f298dc57ab20abeab7ff65a75efb820f7697) er undersøgt som teknisk reference, ikke som en godkendt installationsprocedure.

| Kilde | Verificeret revision |
|---|---|
| Referenceprojekt | `c759f298dc57ab20abeab7ff65a75efb820f7697` |
| Linux-fork, gren op3t/6.12 | [`4925b4e83993df143d6210fdb117d045a3bdc62e`](https://github.com/arttttt/linux-op3t/tree/4925b4e83993df143d6210fdb117d045a3bdc62e) |
| Linux-fork, gren op3t/6.12-cluster-idle | [`492a5cd37fb962aa47824d565d70ea16e92a10a8`](https://github.com/arttttt/linux-op3t/tree/492a5cd37fb962aa47824d565d70ea16e92a10a8) |
| pmaports, v26.06 | `b72b1699328f7ecb9aa171e29b755d5f02875e76` |

Kernelens Makefile ved begge fork-revisioner angiver version 6.12.95. Det dokumenterer kildens versionsangivelse, ikke en reproduceret binær eller en vellykket opstart.

Ved gennemgang af referenceprojektets [APKBUILD](https://github.com/arttttt/oneplus3t-pmos-server/blob/c759f298dc57ab20abeab7ff65a75efb820f7697/build/aports/linux-op3t/APKBUILD) blev der fundet en uoverensstemmelse mellem pakkeversion (7.2-rc1), kildecommit (6.12.95) og filnavnet i checksum-manifestet. Uoverensstemmelsen er en grund til at kontrollere buildopskriften før brug. Kernelkonfiguration, patches, moduler, DTB, initramfs og kontrolsummer skal være indbyrdes konsistente før build og installation. Referenceprojektet rapporterer desuden opstartsproblemer med 6.19.5; dette er ikke reproduceret i forsøget.

## 6. Generelle tekniske kontrolpunkter

Ved afprøvning af native Linux på en telefon kan kernel, PID 1, monteret rootfs og procesliste bruges til at skelne selvstændig Linux-drift fra et miljø oven på Android. En fungerende boot, USB-forbindelse, Wi-Fi, SSH og en vedvarende tjeneste er forskellige funktioner og bør ikke forveksles. Temperatur, batteri, lagerintegritet og gendannelse er særskilte driftsforhold. En vellykket fjernforbindelse er ikke dokumentation for permanent drift.

Oplåsning og installation kan slette data eller forhindre opstart. Firmware- og kalibreringspartitioner må ikke slettes uden sikkert teknisk grundlag. Dette er ikke en installationsvejledning.

## 7. Dateret status

| Arbejdsområde | Status 27. november 2026 |
|---|---|
| Hardwareidentifikation og ADB | Verificeret |
| Offentlige kildecommits | Identificeret |
| Konsistent kernel-buildopskrift | Åben |
| Panelvariant og lagergeometri | Åben |
| Installationsimage | Ikke bygget |
| Native Linux og fjernadministration | Ikke afprøvet på denne enhed |
| Langtidsdrift | Ikke afprøvet |

En konsistent buildopskrift og et afprøvet installationsimage var ikke dokumenteret på dette tidspunkt.

## 8. Hardwarebevarelse uden Android-userspace

Genbrug af producentens firmware, kalibrering og offentlige driverkilde kan understøtte bevarelse af hardwarefunktionalitet sammen med native Linux-drivere. Android HAL-biblioteker er ikke automatisk kompatible med native Linux. En original 3.18-kernel med native rootfs kan være et afgrænset sammenligningsgrundlag, ikke dokumentation for en kvalificeret native driftsplatform.

Direkte, læsebaseret undersøgelse af den konkrete enhed viste følgende: Adreno 530-firmwarefiler (a530_pfp, a530_pm4, a530_zap), CPP-kamerafirmware, WLAN-konfigurationsfiler og Android HAL-biblioteker til bl.a. kamera, lyd, GNSS, Bluetooth, NFC, sensorer og strømstyring. Androids sensorservice rapporterede LSM6DS3 accelerometer/gyroskop, MMC3416PJ magnetometer og APDS-9922 lys-/nærhedssensor. Det er et softwareinventar, ikke funktionstest. Nogle firmwareområder kunne ikke læses med de eksisterende ADB-rettigheder; intet er kopieret eller ændret.

Den officielle OnePlus-kernelgren [oneplus/QC8996_P_9.0](https://github.com/OnePlusOSS/android_kernel_oneplus_msm8996/tree/oneplus/QC8996_P_9.0) blev identificeret via Git som commit `3a7c7509843471485bb2585d7bc555cec5bf9770`. Grenens fulde overensstemmelse med den installerede A.86-binær og konkrete driverfiler er endnu ikke efterprøvet. Den anvendes som reference for device tree, strømsekvenser, GPIO, clocks, firmware og driverinterfaces.

| Område | Rapporteret native Linux-status / undersøgelsesvej |
|---|---|
| USB-netværk, opladning, Wi-Fi, Bluetooth, touch, NFC, USB OTG | Dokumenteret fungerende på postmarketOS' enhedsside; ikke reproduceret i det beskrevne forsøg |
| Skærm, 3D, lyd | Delvist understøttet ifølge enhedssiden; undersøg DRM/MSM, Mesa Freedreno, ALSA/ASoC og originale firmwaredata |
| GPU-compute | Adreno 530-firmware findes; verificér native compute-API og faktisk beregning. Mesa Turnip understøtter ikke A5xx ifølge driverdokumentationen |
| Kamera | Qualcomm CAMSS understøtter SoC-familien; begge sensorspecifikke drivere, ISP, strømsekvenser og billedpipeline er åbne |
| Sensorer | Undersøg original SLPI-firmware og Qualcomm Sensor Manager/QRTR/IIO; direkte I2C-driver er ikke tilstrækkeligt bevis for den faktiske bustopologi |
| DSP, GNSS, modem, videoaccelerator | Mainline device tree navngiver flere enhedsspecifikke Qualcomm-firmwarefiler; funktion og native userspace skal verificeres særskilt |
| Fingeraftryk, vibration og øvrige perifere funktioner | Uafklaret |

Inventar og afhængigheder, native opstart og individuelle funktionstest er forskellige evidensniveauer. Skeln mellem fundet fil, tilgængelig driver, initialiseret hardware og verificeret funktion. Bevar nødvendige firmware- og kalibreringspartitioner; licenser og distributionsrettigheder skal kontrolleres før eventuel redistribution af proprietære komponenter. Ingen binære firmwarefiler offentliggøres. Ingen hardwarefunktion er endnu verificeret under native Linux i det beskrevne forsøg.

Supplerende kilder: [OnePlus OSS](https://github.com/OnePlusOSS/android_kernel_oneplus_msm8996), [mainline device tree](https://linux.googlesource.com/linux/kernel/git/tip/tip/+/refs/heads/perf/urgent/arch/arm64/boot/dts/qcom/msm8996-oneplus3t.dts), [CAMSS](https://docs.kernel.org/6.1/admin-guide/media/qcom_camss.html), [Mesa Freedreno](https://docs.mesa3d.org/drivers/freedreno.html), [Qualcomm Sensor Manager patchserie](https://lists.openwall.net/netdev/2025/07/10/97), [libhybris](https://github.com/libhybris/libhybris/blob/master/README.md) (sammenligningsgrundlag, ikke designvalg).

## 9. Buildmiljø – status 28. november 2026

Et særskilt Linux-baseret buildmiljø er nu installeret, og grundlæggende autentificeret fjernadministration er verificeret. Værktøjskæden var endnu ikke kvalificeret til denne enhed.

Den tidligere kildereviewede uoverensstemmelse i buildopskriften var ikke afklaret ved denne milepæl. Der er ikke dokumenteret et færdigt image eller native Linux-opstart på OnePlus 3T i denne opdatering. Kildeidentifikation og buildstatus er ikke bevis for hardwarefunktion.

Se [Buildmiljø – reproducerbar softwareudvikling](../case-studies/build-environment.md) for den generelle fremgangsmåde.

## Kilder

- [postmarketOS: OnePlus 3T](https://wiki.postmarketos.org/wiki/OnePlus_3T_(oneplus-oneplus3t))
- [postmarketOS v26.06](https://postmarketos.org/blog/2026/06/21/v26.06-release/)
- [Offentlig OnePlus 3T-serverreference](https://github.com/arttttt/oneplus3t-pmos-server)
- [Kernel.org](https://www.kernel.org/)
- [IP & Document Management](../methods/ip-and-document-management.md)

### Ændringshistorik

| Version | Dato | Ændring |
|---|---|---|
| 0.1 | 2026-11-27 | Formål, sammenligning med tidligere forsøg, verificeret hardware, teknisk design og buildstatus. |
| 0.2 | 2026-11-27 | Præcisering af tekniske begrænsninger og evidens. |
| 0.3 | 2026-11-27 | Afgrænsning af native Linux og nødvendig hardwarefirmware. |
| 0.4 | 2026-11-27 | Hardware-/firmwareinventar og originale kernelkilder. |
| 0.5 | 2026-11-28 | Tilføjet buildmiljøets etableringsmilepæl og afgrænsning mod faktisk ARM64-build og installation. |
| 0.5.1 | 2026-12-04 | Redaktionel præcisering af teknisk design og dateret status. Ingen ny test. |
