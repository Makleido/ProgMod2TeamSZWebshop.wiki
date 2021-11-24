# (Version: 2)

## [Class Diagram](https://github.com/KDMashy/ProgMod2TeamSZWebshop/blob/main/ER-UML/WebShopClassV2Dia.drawio.png)

![Class Diagram](https://github.com/KDMashy/ProgMod2TeamSZWebshop/blob/main/ER-UML/WebShopClassV2Dia.drawio.png)

***

| CLASS | ATTRIBUTE | TYPE | +-# | DESCRIPTION |
| ----- | --------- | ---- | --- | ----------- |
| Vevő | VID | Integer | # | Vevő azonosító |
|  | Name | String | - | Egy unique felhasználó név |
|  | Password | String | - | titkosított string |
|  | Cim | String | - | Vevő címe |
|  | Adoszam | String | - | Adószám |
|  | TorzsVasarlo | Boolean | - | Ha törzsvásárló, akkor az |
|  | getVevoAdatok | method | + | Vásárló profilja |
|  | register | method | + | Vásárló regisztrálása |
|  | login | method | + | Vásárló és admin bejelentkezés |
| Admin | Name | String | - | Admin felhasználónév |
|  | Password | String | - | Admin jelszava |
|  | Code | String | - | Esetleges biztonsági intézkedés szükség esetén |
|  | createSzerviz | method | - | Szervíz egyed létrehouása |
|  | createGyarto | method | - | Gyártó egyed létrehozása |
|  | createPartner | method | - | Partner egyed létrehozása |
|  | createTermek | method | - | Termék egyed létrehozása |
| Kategoria | KatID | Integer | # | Kategória azonosító |
|  | KatName | String | - | Kategória neve |
|  | getKatAdatok | method | + | Kategória adatainak lekérése |
| Szerviz | SZID | Integer | - | Szerviz azonosító |
|  | Name | String | - | Szervíz neve |
|  | Elerhetoseg | String | - | Szervíz elérhetőségei |
|  | getSzervizAdatok | method | + | Szerviz adatainak lekérése |
| Gyarto | GyID | Integer | # | Gyártó azonosító |
|  | Name | String | - | Gyártó neve |
|  | Elérhetőség | String | - | Gyártó elérhetősége |
|  | GyartoiGarancia | Boolean | - | Gyártó vállal e garanciát |
|  | getGyartoAdatok | method | + | Gyártó adatainak lekérése |
| Partner | PID | Integer | # | Partner azonosító |
|  | Name | String | - | Partner neve |
|  | Adoszam | String | - | Partner adószáma |
|  | Elerhetoseg | String | - | Partner elérhetősége |
|  | getPartnerAdatok | method | + | Partner adatainak lekérése |
| Termek | TID | Integer | # | Termék azonosító |
|  | Name | String | - | Termék neve |
|  | Desc | String | - | Termék leírása |
|  | Price | Integer | - | Termék ára |
|  | Stock | Boolean | - | Termék raktáron van-e |
|  | Img | String | - | Termék képének url-je |
|  | getTermekAdatok | method | + | Termék adatainak lekérése |
| Vasarlas | Sorszam | Integer | # | Számla azonosítója |
|  | VevoNev | String | - | Vásárló neve |
|  | Fizmod | Integer | - | Fizetési mód |
|  | EladasiDatum | String | - | Eladási dátum |
|  | Szamla | Boolean | - | Számla van-e |
|  | Osszeg | Integer | - | Vásárolt termékek árának összege |
|  | EGYEB | String | - | Tételek listázása |
| (vevo) | Cim adatok |  |  |  |
|  | Irszam | String | - | Iránítószám |
|  | Varos | String | - | Város/falu |
|  | UtcaHSzam | String | - | lakcim |
|  | Vasarlas | method | + | Termékek vásárlása |

***

# (Version: 1)

## [Class Diagram](https://github.com/KDMashy/ProgMod2TeamSZWebshop/blob/main/ER-UML/WebShopClassDiaEredetiJavított.drawio.png)

![Class Diagram](https://github.com/KDMashy/ProgMod2TeamSZWebshop/blob/main/ER-UML/WebShopClassDiaEredetiJavított.drawio.png)

***

Minden Private, ami public/protected, jelezve van, illetve amit admin hoz létre, mindegyiknek az adatait elérik a felhasználók, kivéve a beszerzési adatokat

| CLASS | ATTRIBUTE | TYPE | +-# | DESCRIPTION |
| ----- | --------- | ---- | --- | ----------- |
| Vevo |  |  |  | Rendelkezik Register és Login Felülettel, Login után külön Admin login teszi elérhetővé az Admin felületet, Adatait csak a profilján, adott személy kérheti le, kivéve VID |
|  | VID | Integer | Protected |  |
|  | Vname | String | Private |  |
|  | VPassword | String | Private |  |
|  | Cim | String | Private |  |
|  | CegNev | String | Private |  |
|  | Adoszam | Integer | Private |  |
|  | TorzsVasarlo | Boolean | Private |  |
|  | getCim() | Method | Public | Cím lekérése |
|  | getCegName() | Method | Public | Cég nevvének lekérése |
|  | isTorzsVasarlo() | Method | Public | Törzsvásárló-e |
|  | Register() | Method | Public | Regisztráció folyamata |
|  | Login() | Method | Public | Bejelentkezés folyamata |
| Admin |  |  |  | Adminisztrátor,Külön admin loginon kell jelszó és kód is az adminnak, ő kérheti le a megrendelések adatait, illetve regisztrálhatja azokat |
|  | AdminPassword | String | Private |  |
|  | AdminName | String | Private |  |
|  | AdminCode | Integer | Private |  |
|  | createSzerviz() | Method | Private | Szervízek hozzáadása |
|  | createGyarto() | Method | Private | Gyártók hozzáadása |
|  | createTermek() | Method | Private | Termékek hozzáadása |
|  | createPartner() | Method | Private | Partnerek hozzáadása |
|  | getBeszerzes() | Method | Private | Beszerzési adatok lekérése |
|  | getAdottBeszerzes() | Method | Private | Adott termék beszerzési adatainak lekérése |
|  | adminLogin() | Method | Public | Admin bejelentkezés |
| Partner |  |  |  | Partner egyedet létrehozni csak admin tud |
|  | PartnerID | Integer | Protected |  |
|  | PartnerName | String | Protected |  |
|  | PartnerAdoszam | Integer | Protected |  |
|  | PartnerElerhetoseg | String | Protected |  |
|  | PartnerKapcsolat | String | Protected |  |
|  | BeszerzesiTermekID | Integer | Protected |  |
|  | BeszerzesiTermekNev | String | Protected |  |
|  | BeszerzesiAr | Integer | Protected |  |
|  | BeszerzesiSzamla | Boolean | Protected |  |
|  | BeszerzesiMennyiseg | Integer | Protected |  |
|  | BeszerzesiDate | Date | Protected |  |
| Gyarto |  |  |  | Gyártó egyedet csak admin hozhat létre |
|  | GyartoID | Integer | Protected |  |
|  | GyartoName | String | Protected |  |
|  | Website | String | Protected |  |
|  | GyartoiGarancia | Boolean | Protected |  |
| Termek |  |  |  | Termék egyedet admin hozhat létre |
|  | TermekID | Integer | Private |  |
|  | TermekImg | String | Protected |  |
|  | TermekName | String | Protected |  |
|  | TermekDesc | String | Protected |  |
|  | TermekIsStock | Boolean | Protected |  |
| Szerviz |  |  |  | Szervíz egyedet admin hozhat létre |
|  | SzervizID | Integer | Private |  |
|  | SzervizName | String | Protected |  |
|  | SzervizElerhetoseg | String | Protected |  |
| Kategoria |  |  |  | Nemhozhatja létre semmi, egyedei meghatározottak, termékek szűrésére használjuk |
|  | KategoriaID | Integer | Private |  |
|  | KategoriaName | String | Protected |  |
| Szamla |  |  |  | Egy vásárlást csak vevő, vagy nagyobb ranggal rendelkező indíthat, ehhez be kell jelentkezni |
|  | Sorszam| Integer | Private |  |
|  | FizetesiMod | String | Private |  |
|  | EladasiDate | Date | Private |  |
|  | Osszeg | Integer | Private |  |

***

| [Back to Home](https://github.com/KDMashy/ProgMod2TeamSZWebshop/wiki) |
| ---- |