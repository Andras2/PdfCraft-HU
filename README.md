# PdfCraft HU – magyar kiadás

**Nyílt forráskódú PDF-olvasó és -szerkesztő, magyar kezelőfelülettel.**

[Letöltések és kiadások](https://github.com/Andras2/PdfCraft-HU/releases) · [Fordítási állapot](https://github.com/Andras2/PdfCraft-HU/actions) · [Hibajelentés](https://github.com/Andras2/PdfCraft-HU/issues) · [Eredeti projekt](https://github.com/storytold/pdfcraft)

> A PdfCraft HU az eredeti [PdfCraft](https://github.com/storytold/pdfcraft) nem hivatalos, önállóan karbantartott magyar kiadása. Nem az ArtCraft csapat hivatalos terjesztése. A magyar változat az eredeti nyílt forráskódra, annak funkcióira és licenceire épül. Elsősorban magyar nyelvű oktatási és intézményi Windows–Lubuntu környezethez készült.

**A kiadás alapja:** PdfCraft 0.23.1. A magyar változat kiadásait a `hu-v*` Git-címkék azonosítják. Az alkalmazásban látható eredeti verziószám ettől eltérhet. A ténylegesen letölthető csomagok és aktuális magyar verziók a Releases oldalon találhatók.

## Tartalom

- [A program bemutatása](#a-program-bemutatása)
- [A magyar kiadás újdonságai](#a-magyar-kiadás-újdonságai)
- [Funkciók és fájlformátumok](#funkciók-és-fájlformátumok)
- [Letöltés és telepítés](#letöltés-és-telepítés)
- [Frissítés és intézményi telepítés](#frissítés-és-intézményi-telepítés)
- [Fejlesztőknek és karbantartóknak](#fejlesztőknek-és-karbantartóknak)
- [Fejlesztési állapot és korlátok](#fejlesztési-állapot-és-korlátok)
- [A magyar irodai csomag](#a-magyar-irodai-csomag)
- [Licenc és közreműködők](#licenc-és-közreműködők)

## A program bemutatása

A PdfCraft az ArtCraft csapat Rust nyelven fejlesztett PDF-alkalmazása. Megnyitásra, olvasásra, keresésre, megjegyzések készítésére, űrlapok kitöltésére, dokumentumok egyesítésére és oldalak rendezésére egyaránt használható. A magyar kiadás célja a hétköznapi és intézményi PDF-munkafolyamatok magyar nyelvű támogatása.

Az eredeti alkalmazás natív Rust kódbázisra és egui felületre épül, az alapvető dokumentumkezelés helyben történik. Az eredeti projekt más operációs rendszereket és webes futtatást is támogat; a magyar kiadás itt jelenleg csak Windows x64 és Linux amd64 csomagokat biztosít.

![PDF-megjelenítés az eredeti PdfCraft felületén](docs/images/pdfcraft-viewer.png)

*PDF-megjelenítés az eredeti PdfCraft felületén.*

![Oldalak szervezése](docs/images/pdfcraft-organize.png)

*Oldalak szervezése.*

További eredeti képernyőképek: [Interaktív PDF-űrlap](docs/images/pdfcraft-forms.png) · [OCR-eredmények ellenőrzése (nem magyar felismerési teszt)](docs/images/pdfcraft-ocr-verify.png).

*A fenti képek az eredeti forráskód dokumentációjából származnak. Nem a magyar felület tesztképei.*

## A magyar kiadás újdonságai

- A központi magyar nyelvi katalógus megőrzése és kiegészítése a hiányzó menüpontokkal, párbeszédablakokkal és funkciófeliratokkal.
- Magyar kezelőfelület a dokumentumolvasás, oldalszervezés, megjegyzések, űrlapok, beállítások, nyomtatás és további eszközök területén.
- A szkennelési és OCR-eszközök feliratai is magyarítva vannak. **A magyar OCR-felismerés nem része ennek a kiadásnak.** A magyar nyelvű szkennelt szöveg felismerését a kezelőfelület fordítása önmagában nem biztosítja.
- A HU build alapértelmezett felületnyelve magyar; a beállításokban más támogatott nyelv is választható.

A PDF-dokumentumok belső szövege, a fájlnevek, az egyéni mezőnevek és egyes külső motoroktól érkező üzenetek eredeti nyelvükön maradhatnak.

## Funkciók és fájlformátumok

Az alábbiak az eredeti alkalmazás dokumentált képességei. A magyarítás nem jelent új motorimplementációt és nem garantálja valamennyi funkció teljes kompatibilitását.

| Terület | Funkciók |
|---|---|
| Olvasás | Folyamatos, egyoldalas és kétoldalas nézet, nagyítás, nézetforgatás, teljes képernyő, világos és sötét téma |
| Keresés | Szövegkeresés, kijelölés, másolás, találatok közötti navigáció, olvasási sorrend |
| Navigáció | Könyvjelzők, oldalcímkék, bélyegképek, több dokumentumfül |
| Oldalszervezés | Oldalak forgatása, törlése, áthelyezése, üres vagy másik PDF-ből származó oldalak beszúrása |
| Fájlműveletek | PDF-ek egyesítése, kijelölt oldalak kinyerése, dokumentumok felosztása |
| Megjegyzések | Kiemelések, jegyzetek, alakzatok, szabadkézi jelölések, válaszok és megjegyzésszálak |
| Űrlapok | Interaktív mezők, jelölőnégyzetek, listák, mezőértékek kezelése, alapszintű aláírási funkciók |
| Rétegek és mellékletek | Opcionális tartalom láthatósága, csatolt fájlok megnyitása és mentése |
| Védelem | Jelszavas PDF-ek, dokumentumjogosultságok, titkosítás, tartalomkitakarás és tisztítás |
| Szkennelés és OCR | Kép-előkészítés, szövegfelismerés támogatott nyelveken, felismerési eredmények ellenőrzése és javítása |
| Nyomtatás | Nyomtatási beállítások és dokumentumtulajdonságok |

### Oldalak szervezése és mentés

Az oldalszervező nézetben egy vagy több oldal kiválasztható és átrendezhető. Az egyesítés, kinyerés és felosztás célja a hivatkozások, könyvjelzők, űrlapok és rétegek megőrzése. A program visszavonási előzményeket és automatikus helyreállítást használ. A szokásos mentés növekményes, azaz az eredeti fájl bájtjaihoz fűzi hozzá a módosításokat; szükség esetén teljes újraírást végez. A fájlírás ideiglenes fájl használatával történik. Fontos vagy aláírt dokumentumokon mindig másolaton dolgozzunk.

### Szkennelés és szövegfelismerés

A beépített OCR az elérhető modellekkel működik. Az eredeti program támogat külső Tesseract-motort is, az eredmények egyesítésének lehetőségével. A felismerés előtt forgatás, ferdeségjavítás és zajcsökkentés választható. Az OCR-ellenőrző nézetben a felismert szavak megbízhatóság szerint jelölhetők és korrigálhatók a dokumentumba írás előtt. A jelen magyar csomagban a magyar felismerés nem igazolt támogatás.

### Biztonság és dokumentumhűség

Az eredeti motor a PDF-szabvány többféle titkosítását kezeli, a régebbi RC4-től az AES-256-ig, figyelembe véve a dokumentumhoz tartozó engedélyeket. A dokumentumtulajdonságok között a cím, szerző, kulcsszavak, beágyazott betűkészletek és biztonsági információk is megtekinthetők. A megjelenítés célja a különféle írásrendszerek és grafikus elemek hű kezelése. Az aláírások, kitakarások és összetett PDF-ek helyességét kritikus munkafolyamatban külön ellenőrizzük.

## Letöltés és telepítés

A magyar telepítőket kizárólag a [PdfCraft HU Releases](https://github.com/Andras2/PdfCraft-HU/releases) oldalról töltsük le. Privát tároló esetén GitHub-bejelentkezés és hozzáférési jogosultság szükséges. A `0.x` kiadások előzetes kiadások lehetnek; nem feltétlenül jelennek meg a GitHub „Latest” jelölésével. Mindig ellenőrizzük a megfelelő `hu-v*` címkét és a letölthető fájlokat.

| Rendszer | Formátum | Használat |
|---|---|---|
| Windows x64 | `.msi` | Rendszerre telepíthető csomag |
| Windows x64 | `.zip` | Kicsomagolható, hordozható változat |
| Linux amd64 (x86_64) | `.deb` | Natív Debian/Ubuntu/Lubuntu telepítés |
| Linux amd64 (x86_64) | `.tar.gz` | Kicsomagolható Linux-változat |

A csomagok csak a sikeres fordítás után jelennek meg. A fájlnév tartalmazhat HU címkét, eredeti verziót vagy forráscommit-azonosítót is. A Windows MSI nincs digitálisan aláírva; a Windows biztonsági figyelmeztetést jeleníthet meg. A telepítés előtt ellenőrizzük a forrást és az ellenőrzőösszeget.

### Windows

Töltsük le az MSI-t, majd indítsuk a Windows telepítőt. Korlátozott intézményi fiók helyett rendszergazda végezze a telepítést. A ZIP-változatnál csomagoljuk ki az összes fájlt egy külön könyvtárba, és onnan indítsuk az alkalmazást.

### Lubuntu, Ubuntu, Debian

Töltsük le a DEB-fájlt, majd a letöltés helyén rendszergazdai jogosultsággal telepítsük:

```bash
sudo apt install ./LETOLTOTT_CSOMAG.deb
```

A `LETOLTOTT_CSOMAG.deb` helyére a tényleges fájlnév kerül. A csomag a normál rendszeralkalmazások közé kerül, így a tanári profilból is elindítható. A tanári fióknak nem kell terminál- vagy telepítési jogosultság. A csomagok a kiadási workflow Ubuntu 22.04-es környezetében készülnek; a pontos disztribúció- és függőségi kompatibilitást a célgépen ellenőrizni kell.

### Ellenőrzőösszegek

A kiadáshoz tartozó platformonkénti `SHA256SUMS-*.txt` fájlok segítségével ellenőrizhetők a csomagok. Az összes hivatkozott fájlt ugyanabba a mappába töltsük le; Linuxon például:

```bash
sha256sum -c SHA256SUMS-linux.txt
```

Windowson a fájl SHA-256 értéke a PowerShell `Get-FileHash -Algorithm SHA256` parancsával ellenőrizhető. Az összeget az adott kiadás ellenőrzőlistájában szereplő értékkel hasonlítsuk össze. Az ellenőrzőösszeg nem helyettesíti a megbízható letöltési forrást vagy a digitális aláírást.

## Frissítés és intézményi telepítés

- A HU build az eredeti alkalmazás önfrissítőjét nem használja. Új verzióhoz erről a tárolóról töltsük le a megfelelő csomagot.
- A natív DEB és MSI az eredeti alkalmazás telepítési azonosítóit használja. Nem párhuzamos telepítésre készült; az eredeti csomag vagy az ArtCraft Launcher frissítése felülírhatja, illetve másik példányt indíthat.
- Az ArtCraft Launcher által korábban telepített Flatpak-változatok felhasználónként is települhetnek. Minden érintett profilban ellenőrizzük és távolítsuk el a régi változatot, különben a menüből akár az angol eredeti indulhat el.
- A telepítést és frissítést az IT-rendszergazda végezze. A felhasználók dokumentumait és beállításait meg kell őrizni; eltávolítás előtt a helyreállítási adatokról is készítsünk mentést.
- A már elmentett felhasználói nyelvi beállítás felülírhatja az alapértelmezést. Ha a program nem magyarul indul, ellenőrizzük a nyelvválasztót és a tényleges indított példányt.

Linuxos ellenőrzési példák rendszergazdáknak:

```bash
dpkg -l | grep -i pdfcraft
flatpak list --system --app
sudo -H -u Tanar flatpak list --user --app
```

A `Tanar` a példában szereplő fióknév; a tényleges felhasználónév kis- és nagybetűre érzékeny. A Flatpak parancsok csak akkor alkalmazhatók, ha a Flatpak telepítve van. A natív csomag ellenőrzése és az esetleges régi Flatpak eltávolítása külön művelet.

## Fejlesztőknek és karbantartóknak

A kiadási munkafolyamat rögzített `craft-i18n` és `craft-fonts` revíziókat használ, valamint letölti a csomaghoz szükséges OCR-modelleket. A `PDFCRAFT_HU_DISTRIBUTION=1` fordítási változó jelöli a magyar kiadást.

Az eredeti projekt parancssori eszközének példái:

```bash
pdfcraft-cli info form.pdf
pdfcraft-cli text paper.pdf --page 3
pdfcraft-cli combine report.pdf appendix.pdf --out combined.pdf
pdfcraft-cli extract report.pdf --pages 1,3,5-8 --out highlights.pdf
pdfcraft-cli split report.pdf --every 10 --out-dir parts/
```

A PDF-motor rétegei külön Rust-könyvtárakban találhatók: objektumkezelés, adatfolyam-szűrők, titkosítás, oldalszervezés, megjegyzések, űrlapok, megjelenítés és automatizálás. A CLI, Rust API és az önkéntesen engedélyezhető MCP-kiszolgáló fejlesztői eszközök. A kezelőfelület vezérlőcsatornája alapértelmezésben nincs bekapcsolva. A normál PDF-használathoz ezek nem szükségesek.

A naplózásról, környezeti változókról és helyi fordításról a [fejlesztői dokumentáció](docs/development.md) ad részletes tájékoztatást.

### Automatikus GitHub-kiadások

A `.github/workflows/hu-build.yml` munkafolyamat a `hu-v*` címkékhez készíti a magyar kiadásokat. A Windows és Linux fordítása külön fut, platformonként legfeljebb 240 percig. A sikeres csomagokhoz forráscommit-azonosító és SHA-256 ellenőrzőösszegek készülnek. A publikáló feladat a sikeres platform csomagjait tölti a Releases oldalra; az egyik platform hibája esetén előfordulhat részleges kiadás.

A Rust regressziós tesztek a kiadási workflow-ban szándékosan nem futnak; a csomagolás és a fájlok ellenőrzése továbbra is része a folyamatnak. A sikeres build nem azonos a teljes működési és kompatibilitási teszttel.

Új bináris kiadás esetén először a forrásmódosításokat commitoljuk és a `main` ágra feltöltjük, majd az ehhez a commithoz tartozó új `hu-v*` címkét töltjük fel. Kézi kiadási futtatásnál is a megfelelő címkét válasszuk. A kizárólag README-t érintő módosításokhoz nincs szükség új címkére vagy újrafordításra.

### További dokumentáció

- [Fejlesztési ütemterv](ROADMAP.md)
- [Ismert hiányosságok](docs/gaps.md)
- [Fejlesztői dokumentáció](docs/development.md)
- [Lokalizáció](docs/localization.md)
- [Lokalizációs lefedettség](docs/localization-parity.md)
- [Funkciók lefedettsége](docs/target-app-parity.md)
- [MCP](docs/mcp.md)
- [Az eredeti teljes angol README](https://github.com/storytold/pdfcraft#readme)

## Fejlesztési állapot és korlátok

A PdfCraft eredeti projektje alfa állapotú. A meglévő szöveg összetett szerkesztése, az irodai dokumentumok PDF-re alakítása, az elrendezést megőrző DOCX-export, a speciális aláírás-ellenőrzés, a PDF/X és PDF/UA, a teljes XFA-támogatás és egyes professzionális nyomtatási munkafolyamatok még korlátozottak vagy fejlesztés alatt állnak. A PDF-ek kezelése nem igazolt minden létező dokumentumtípuson. A magyar OCR hiánya külön korlát.

Az intézményi használat előtt ajánlott a valós oktatási dokumentumokon, a használt betűkészletekkel, Windows és Lubuntu alatt is ellenőrizni a megnyitást, szerkesztést, mentést és nyomtatást. A fontos állományokról készítsünk biztonsági másolatot.

## A magyar irodai csomag

| Alkalmazás | Feladat | Tároló |
|---|---|---|
| WordCraft HU | Szövegszerkesztés | [WordCraft-HU](https://github.com/Andras2/WordCraft-HU) |
| GridCraft HU | Táblázatkezelés | [GridCraft-HU](https://github.com/Andras2/GridCraft-HU) |
| DeckCraft HU | Bemutatókészítés | [DeckCraft-HU](https://github.com/Andras2/DeckCraft-HU) |
| PdfCraft HU | PDF-kezelés és -szerkesztés | [PdfCraft-HU](https://github.com/Andras2/PdfCraft-HU) |

A négy alkalmazás külön telepíthető, nem igényli az ArtCraft Launchert. A magyar kiadások állapota és verziója tárolónként eltérhet.

## Licenc és közreműködők

Az eredeti PdfCraft kettős licenc alatt érhető el: [MIT](LICENSE-MIT) vagy [Apache-2.0](LICENSE-APACHE). Copyright (c) 2026 ArtCraft Team és a PdfCraft közreműködői. A kötelező szerzői és licenctájékoztatók a [NOTICE](NOTICE) fájlban találhatók; az egyes eszközök, képek és betűkészletek saját licencét a [jóváírások](ATTRIBUTION.md) ismertetik.

A magyar fordítás alapja a [craft-i18n](https://github.com/storytold/craft-i18n) eredeti magyar katalógusa és a közös magyar katalógus; a további kiegészítések AI-segített módosítások. Az eredeti jóváírások és nyelvi licencek a `crates/ui-egui/i18n-hu/` könyvtárban találhatók. A beágyazott betűkészletek és OCR-modellek külön licencfeltételeit is figyelembe kell venni.

A magyar kiadás karbantartói tárolója: [Andras2/PdfCraft-HU](https://github.com/Andras2/PdfCraft-HU). Az eredeti fejlesztők és fordítók munkáját ez a kiadás nem sajátítja ki. Az ArtCraft márkanév és logók külön védjegyfeltételek alá tartoznak; a [márkalicenc](docs/brand/LICENSE-brand.txt) nem engedélyezi a módosított változatok számára az eredeti logók használatát. Ez a README ezért nem jelenít meg ArtCraft-márkalogót.

A magyar főoldal az eredeti forrásdokumentáció alapján készült, a felhasználói funkciókat magyarul összefoglalva. A részletes, eredeti fejlesztői dokumentáció és az egyéb platformok útmutatói továbbra is az [upstream projektben](https://github.com/storytold/pdfcraft) olvashatók.
