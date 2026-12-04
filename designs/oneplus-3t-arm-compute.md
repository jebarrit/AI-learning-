# OnePlus 3T – ARM-databehandler med fjernadministration

**Version:** 0.5 · offentlig designstatus · 28. november 2026  
**Status:** Forberedelse og kildeverifikation. Linux er endnu ikke installeret.

## 1. Formål og afgrænsning

Dette er et selvstændigt teknisk projekt, ikke en fortsættelse, erstatning eller gentagelse af OnePlus 6-forsøgene. Formålet er at etablere en kapabilitet, som de eksisterende OnePlus 6-installationer ikke leverer: en dedikeret, selvstændigt fungerende, fuldt fjernadministrerbar Linux-databehandler til vedvarende drift på tværs af netværk. Enheden betragtes ud fra sine hardwareattributter, ressourcer og kapabiliteter, ikke dens oprindelige produktformål.

Det primære installationskrav er at erstatte Android/OxygenOS som operativsystem med native Linux. Linux skal starte med egen kernel, initramfs, rootfs og init-system, uden Android-userspace, Android-runtime, Termux, Magisk, container eller chroot oven på Android. Android skal ikke indgå som alternativt driftssystem i den planlagte installation. Nødvendig bootkode, hardwarefirmware og kalibreringsdata kan bevares; de er ikke det samme som Android som operativsystem. Målet er et minimalt Linux-system, der kan administreres fuldt ud over et sikret netværk, fungere uden en permanent tilsluttet værtscomputer og senere udføre forskellige databehandlingsopgaver. En lokal Git- og samarbejdstjeneste er en mulig første arbejdsbelastning, ikke en fast definition af enheden.

## 2. Selvstændigt projekt og teknisk afgrænsning mod OnePlus 6

Sammenligningen nedenfor afgrænser formål, design og leverancer. Den beskriver forskelle mellem de dokumenterede installationer og det nye kapabilitetsmål, ikke en generel rangordning af hardware. Det er ikke påvist, at OnePlus 6-hardware principielt er ude af stand til at levere samme funktion efter en anden installation. Den specifikke tekniske begrænsning, der gør en sådan løsning uegnet på OnePlus 6, er endnu ikke dokumenteret.

| Dimension | OnePlus 6: Android-forsøg | OnePlus 6: Mobian-forsøg | OnePlus 3T: dette design |
|---|---|---|---|
| Formål | Trådløs administration og afgrænset databehandling under Android | Native Linux og undersøgelse af hardwarefunktioner | Dedikeret, vedvarende og fuldt fjernadministrerbar Linux-databehandling på tværs af netværk |
| Grundsystem | Android 11, Termux, valgfri Magisk-root | Mobian, Debian 13.1, native Linux | Android erstattes af minimal postmarketOS, foreslået |
| Kernel | Androids eksisterende kernel | 6.12-sdm845 | Enhedsspecifik MSM8996-kernel, 6.12-serien |
| Brugerflade | Android | Phosh | Headless; ingen permanent grafisk brugerflade |
| Administration | SSH som almindelig appbruger, separat root | Linux-opstart og hardwaretest dokumenteret; fjernadministration ikke kvalificeret i den offentlige status | SSH med fuld sudo-adgang for en autoriseret administrator, også over separate netværk |
| Driftskrav | Kortvarige forsøg over lokal Wi-Fi | Opstart uden USB og filintegritet efter genstart | Selvstændig opstart, automatisk netværksgenopkobling og vedvarende drift |
| Status | Afprøvet; langtidsstabilitet åben | Afprøvet; flere hardwarefunktioner fortsat åbne | Design og build-forberedelse; ingen Linux-opstart endnu |

De separate referenceforsøg er dokumenteret i [Android-forsøget](../technical-guides/oneplus-6-android.md) og [Mobian-status](../case-studies/oneplus-6-mobian.md). Deres images, bootprocedurer og SoC-specifikke kernelkonfigurationer må ikke genbruges direkte på OnePlus 3T.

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

## 4. Foreslået teknisk design

| Lag | Designvalg |
|---|---|
| Distribution | postmarketOS v26.06, AArch64, enhedsprofil `oneplus-oneplus3t` |
| Boot | Nødvendig hardwarebootkode bevares; Linux starter direkte via enhedsspecifik bootintegration; lk2nd som kandidat |
| Kernel | 6.12.95 som reproduktionsgrundlag, senere vedligeholdt 6.12 LTS-revision til drift |
| Rootfs | Minimal Linux-installation, ext4 som kandidat |
| Init | systemd, hvis valgt image og enhedspakker er kompatible |
| Netværk | Automatisk Wi-Fi og sekundær USB-adgang ved klargøring |
| Fjernadministration | OpenSSH, nøglebaseret autentificering, fuld sudo for autoriseret administrator |
| Adgang på tværs af netværk | Krypteret VPN; konkret løsning ikke valgt |
| Tjenester | Modulære; Git/Forgejo med SQLite er en mulig første belastning |
| Drift | Begrænset logvækst, temperatur- og batteriovervågning, kontrolleret genstart |

Direkte offentlig eksponering af SSH og servertjenester indgår ikke i designet. Netværksadgang og administrative privilegier adskilles fra almindelige opgaver. Der offentliggøres ikke driftskonfigurationer, adgangsnøgler eller faktiske netværksadresser.

## 5. Kildespor og build-status

Den offentlige referenceimplementering [oneplus3t-pmos-server](https://github.com/arttttt/oneplus3t-pmos-server/tree/c759f298dc57ab20abeab7ff65a75efb820f7697) er undersøgt som teknisk reference, ikke som en godkendt installationsprocedure.

| Kilde | Verificeret revision |
|---|---|
| Referenceprojekt | `c759f298dc57ab20abeab7ff65a75efb820f7697` |
| Linux-fork, gren op3t/6.12 | [`4925b4e83993df143d6210fdb117d045a3bdc62e`](https://github.com/arttttt/linux-op3t/tree/4925b4e83993df143d6210fdb117d045a3bdc62e) |
| Linux-fork, gren op3t/6.12-cluster-idle | [`492a5cd37fb962aa47824d565d70ea16e92a10a8`](https://github.com/arttttt/linux-op3t/tree/492a5cd37fb962aa47824d565d70ea16e92a10a8) |
| pmaports, v26.06 | `b72b1699328f7ecb9aa171e29b755d5f02875e76` |

Kernelens Makefile ved begge fork-revisioner angiver version 6.12.95. Det dokumenterer kildens versionsangivelse, ikke en reproduceret binær eller en vellykket opstart.

Ved gennemgang af referenceprojektets [APKBUILD](https://github.com/arttttt/oneplus3t-pmos-server/blob/c759f298dc57ab20abeab7ff65a75efb820f7697/build/aports/linux-op3t/APKBUILD) blev der fundet en uoverensstemmelse mellem pakkeversion (7.2-rc1), kildecommit (6.12.95) og filnavnet i checksum-manifestet. Buildopskriften anvendes derfor ikke uændret. Kernelkonfiguration, patches, moduler, DTB, initramfs og kontrolsummer skal være indbyrdes konsistente før build og installation. Referenceprojektet rapporterer desuden opstartsproblemer med 6.19.5; dette er ikke reproduceret i forsøget.

## 6. Acceptkriterier

- Første native Linux-opstart og verificeret USB-administration; kontrollér kernel, PID 1, monteret rootfs og procesliste for at påvise selvstændig Linux-drift uden Android-runtime.
- Verificér at Android/OxygenOS ikke er et aktivt eller nødvendigt driftssystem. Eventuelle resterende Android-systempartitioner identificeres særskilt; fysisk sletning må ikke forveksles med fjernelse af Androids driftsafhængighed. Slet ikke firmware- eller kalibreringspartitioner uden verificeret teknisk grundlag.
- Stabil Wi-Fi, SSH og fuld administrativ adgang med kontrolleret autentificering.
- Fjernadgang via et andet netværk, herunder automatisk genopkobling efter netværksudfald, uden afhængighed af en permanent tilsluttet klargøringsvært.
- Demonstration af den særskilte kapabilitet med en konkret arbejdsbelastning og dokumenteret sammenligning med de eksisterende OnePlus 6-installationer; eventuelle hardwarebegrænsninger skal påvises særskilt.
- Bevaring af syntetiske testdata og automatisk tjenestestart efter genstart.
- Kontrolleret temperatur, batterihåndtering og lagerintegritet under længerevarende drift.
- Afgrænset databehandlingsopgave med uafhængig resultatverifikation.
- Afprøvet tilbageførsels- og gendannelsesvej før anvendelse af værdifulde data.

En vellykket fjernforbindelse er ikke i sig selv dokumentation for permanent drift eller fjernadgang ved et kernel- eller hardwarestop. Oplåsning og installation kan slette data eller forhindre opstart; dette er ikke en installationsvejledning.

## 7. Status og næste trin

| Arbejdsområde | Status 27. november 2026 |
|---|---|
| Hardwareidentifikation og ADB | Verificeret |
| Formål og målarkitektur | Særskilt projekt; foreløbigt kapabilitetsmål og design fastlagt |
| Specifik teknisk begrænsning på OnePlus 6 | Ikke dokumenteret; må ikke antages |
| Offentlige kildecommits | Identificeret |
| Konsistent kernel-buildopskrift | Åben |
| Panelvariant og lagergeometri | Åben |
| Installationsimage | Ikke bygget |
| Native Linux og fjernadministration | Ikke afprøvet på denne enhed |
| Langtidsdrift | Ikke afprøvet |

Næste trin er at korrigere og verificere buildopskriften og fremstille et minimalt image til første Linux-opstart. Dokumentet opdateres med faktiske resultater efter hver relevant milepæl.

## 8. Hardwarebevarelse uden Android-userspace

Udvidet undersøgelsesmål: bevare størst mulig hardwarefunktionalitet gennem genbrug af producentens firmware, kalibrering og offentlige driverkilde, kombineret med native Linux-drivere. Android HAL-biblioteker er ikke automatisk kompatible med native Linux. En original 3.18-kernel med native rootfs kan være et afgrænset sammenligningsgrundlag, ikke den valgte permanente driftsplatform. Ingen Android-runtime indføres som genvej.

Direkte, læsebaseret undersøgelse af den konkrete enhed viste følgende: Adreno 530-firmwarefiler (a530_pfp, a530_pm4, a530_zap), CPP-kamerafirmware, WLAN-konfigurationsfiler og Android HAL-biblioteker til bl.a. kamera, lyd, GNSS, Bluetooth, NFC, sensorer og strømstyring. Androids sensorservice rapporterede LSM6DS3 accelerometer/gyroskop, MMC3416PJ magnetometer og APDS-9922 lys-/nærhedssensor. Det er et softwareinventar, ikke funktionstest. Nogle firmwareområder kunne ikke læses med de eksisterende ADB-rettigheder; intet er kopieret eller ændret.

Den officielle OnePlus-kernelgren [oneplus/QC8996_P_9.0](https://github.com/OnePlusOSS/android_kernel_oneplus_msm8996/tree/oneplus/QC8996_P_9.0) blev identificeret via Git som commit `3a7c7509843471485bb2585d7bc555cec5bf9770`. Grenens fulde overensstemmelse med den installerede A.86-binær og konkrete driverfiler er endnu ikke efterprøvet. Den anvendes som reference for device tree, strømsekvenser, GPIO, clocks, firmware og driverinterfaces.

| Område | Rapporteret native Linux-status / undersøgelsesvej |
|---|---|
| USB-netværk, opladning, Wi-Fi, Bluetooth, touch, NFC, USB OTG | Dokumenteret fungerende på postmarketOS' enhedsside; skal reproduceres på denne installation |
| Skærm, 3D, lyd | Delvist understøttet ifølge enhedssiden; undersøg DRM/MSM, Mesa Freedreno, ALSA/ASoC og originale firmwaredata |
| GPU-compute | Adreno 530-firmware findes; verificér native compute-API og faktisk beregning. Mesa Turnip understøtter ikke A5xx ifølge driverdokumentationen |
| Kamera | Qualcomm CAMSS understøtter SoC-familien; begge sensorspecifikke drivere, ISP, strømsekvenser og billedpipeline er åbne |
| Sensorer | Undersøg original SLPI-firmware og Qualcomm Sensor Manager/QRTR/IIO; direkte I2C-driver er ikke tilstrækkeligt bevis for den faktiske bustopologi |
| DSP, GNSS, modem, videoaccelerator | Mainline device tree navngiver flere enhedsspecifikke Qualcomm-firmwarefiler; funktion og native userspace skal verificeres særskilt |
| Fingeraftryk, vibration og øvrige perifere funktioner | Uafklaret |

Prioritet: inventar og afhængigheder før ændring; native opstart og derefter individuelle funktionstest. Skeln mellem fundet fil, tilgængelig driver, initialiseret hardware og verificeret funktion. Bevar nødvendige firmware- og kalibreringspartitioner; licenser og distributionsrettigheder skal kontrolleres før eventuel redistribution af proprietære komponenter. Ingen binære firmwarefiler offentliggøres. Ingen hardwarefunktion er endnu verificeret under den planlagte Linux-installation.

Supplerende kilder: [OnePlus OSS](https://github.com/OnePlusOSS/android_kernel_oneplus_msm8996), [mainline device tree](https://linux.googlesource.com/linux/kernel/git/tip/tip/+/refs/heads/perf/urgent/arch/arm64/boot/dts/qcom/msm8996-oneplus3t.dts), [CAMSS](https://docs.kernel.org/6.1/admin-guide/media/qcom_camss.html), [Mesa Freedreno](https://docs.mesa3d.org/drivers/freedreno.html), [Qualcomm Sensor Manager patchserie](https://lists.openwall.net/netdev/2025/07/10/97), [libhybris](https://github.com/libhybris/libhybris/blob/master/README.md) (sammenligningsgrundlag, ikke designvalg).

## 9. Buildmiljø – status 28. november 2026

Et særskilt Linux-baseret buildmiljø er nu installeret, og grundlæggende autentificeret fjernadministration er verificeret. Det skaber et grundlag for næste trin i kilde- og buildarbejdet, men værktøjskæden er endnu ikke kvalificeret til denne enhed.

Den tidligere kildereviewede uoverensstemmelse i buildopskriften skal fortsat håndteres, før et installationsimage kan fremstilles. Der er ikke dokumenteret et færdigt image eller native Linux-opstart på OnePlus 3T i denne opdatering. Hardwarefirmware og kalibreringsdata skal beskyttes under det videre arbejde; kildeidentifikation og buildstatus er ikke bevis for hardwarefunktion.

Se [Buildmiljø – reproducerbar softwareudvikling](../case-studies/build-environment.md) for den generelle fremgangsmåde.

## Kilder

- [postmarketOS: OnePlus 3T](https://wiki.postmarketos.org/wiki/OnePlus_3T_(oneplus-oneplus3t))
- [postmarketOS v26.06](https://postmarketos.org/blog/2026/06/21/v26.06-release/)
- [Offentlig OnePlus 3T-serverreference](https://github.com/arttttt/oneplus3t-pmos-server)
- [Kernel.org](https://www.kernel.org/)
- [Forgejo – installationsdokumentation](https://forgejo.org/docs/latest/admin/installation/binary/)
- [IP & Document Management](../methods/ip-and-document-management.md)

### Ændringshistorik

| Version | Dato | Ændring |
|---|---|---|
| 0.1 | 2026-11-27 | Formål, sammenligning med tidligere forsøg, verificeret hardware, teknisk design og buildstatus. |
| 0.2 | 2026-11-27 | Præciseret selvstændigt projekt, særskilt kapabilitetsmål og forskel mellem dokumenteret installationsbegrænsning og uprøvet hardwarebegrænsning. |
| 0.3 | 2026-11-27 | Native Linux som erstatning for Android; ingen Android-baseret driftsplatform. Tilføjet eksplicit accepttest og afgrænsning mod nødvendig hardwarefirmware. |
| 0.4 | 2026-11-27 | Direkte hardware-/firmwareinventar, original kernelkilde og undersøgelsesplan for maksimal native hardwareunderstøttelse. |
| 0.5 | 2026-11-28 | Tilføjet buildmiljøets etableringsmilepæl og afgrænsning mod faktisk ARM64-build og installation. |
