# PdfCraft HU

Nem hivatalos magyar lokalizáció a [PdfCraft](https://github.com/storytold/pdfcraft) alapján.

A magyar katalógus a `crates/ui-egui/i18n-hu` mappában található; az eredeti szerzői információk és licencek megmaradtak. A build alapja az upstream 0.23.1. A HU címke külön verzióazonosító.

## Kiadások

A `hu-v*` Git-címke feltöltése elindítja a Windows x64 és Linux amd64 kiadási buildet. A sikeres csomagokat a GitHub Actions az Artifacts és a megfelelő Releases oldalra tölti fel. A kézi, ágról indított futás csak Artifactot készít. Rust-regressziós teszteket a kiadási workflow nem futtat; a csomagoló szkriptek ellenőrzései megmaradtak.

A Windows MSI nincs aláírva. A telepítési azonosítók az upstream alkalmazáséval megegyeznek: nem párhuzamos telepítésre készült. A HU build nem futtatja az upstream önfrissítőt; az ArtCraft Launcher frissítéskezelését ez nem módosítja. A magyar OCR-felismerés nem része ennek a kiadásnak.

## Telepítés Linuxon

A Releases oldalról letöltött `.deb` fájlt a `sudo apt install ./<fájlnév>.deb` paranccsal telepítsük. Az első kiadás előzetes, a teljes funkcionális kompatibilitás nincs igazolva.
