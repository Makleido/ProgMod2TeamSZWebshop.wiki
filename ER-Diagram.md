# (Version: 2)

## [ER Diagram (Version: 2)](https://github.com/KDMashy/ProgMod2TeamSZWebshop/blob/main/ER-UML/ERDia.png)

![ER Duagram](https://github.com/KDMashy/ProgMod2TeamSZWebshop/blob/main/ER-UML/ERDia.png)

| ENTITY | ATTRIBUTE | TYPE | OTHER |
| ------ | --------- | ---- | ----- |
|  |  |  |  |

***

# (Version: 1)

## [ER Diagram (Version: 1)](https://github.com/KDMashy/ProgMod2TeamSZWebshop/blob/main/ER-UML/ERDiaOLD.png)

![ER Diagram](https://github.com/KDMashy/ProgMod2TeamSZWebshop/blob/main/ER-UML/ERDiaOLD.png)

***

| ENTITY | ATTRIBUTE | TYPE | OTHER |
| ------ | --------- | ---- | ----- |
| Termek | Nev | VarChar | egyedi |
|  | Leiras | VarChar |  |
|  | Kep | VarChar | URL cím string |
|  | Ar | Int |  |
|  | Keszleten | Boolean | Számolt |
|  | TermekKategoriaIDs | Int | egyedi |
| Partner | PartnerAdoszam | Int | egyedi |
|  | PartnerNev | VarChar |  |
|  | Elerhetoseg | VarChar | többértékű |
|  | Beszerzes | Int | composite |
| BESZERZES | EgysegAr | Int |  |
|  | Mennyiseg | Int |  |
|  | Szamla | Boolean |  |
|  | BeszerzesDatuma | Date |  |
|  | BeszerzesID | int | egyedi |
| Vevo | VevoID | Int | egyedi |
|  | Nev | VarChar |  |
|  | SzamlazasiCim | Int | composite |
|  | CegNev | VarChar |  |
|  | VevoAdoszam | Int | egyedi |
|  | Torzsvasarlo | Boolean |  |
|  | VasarlasIDs | Int | egyedi |
| SZAMLAZASICIM | IRSzam | Char |  |
|  | Varos | VarChar |  |
|  | UtcaHSzam | VarChar |  |
|  | Egyeb | VarChar |  |
|  | SzamCimID | Int | egyedi |
| VASARLAS | VasarlasDate | Date |  |
|  | Szamla | Boolean |  |
|  | FizetesiMod | VarChar |  |
|  | Sorszam | Int | egyedi |
|  | Mennyiseg | Int |  |
|  | EgysegAr | Int |  
| Szerviz | SzervizNev | VarChar |  |
|  | Elerhetoseg | VarChar |  |
| Gyarto | GyartoNev | VarChar |  |
|  | Weboldal | VarChar |  |
|  | Elerhetoseg | VarChar |  |
|  | GyartoiGarancia | Boolean |  |
| Kategoria | KategoriaID | Int | egyedi |
|  | KategoriaNev | VarChar |  |

***

| [Back to Home](https://github.com/KDMashy/ProgMod2TeamSZWebshop/wiki) |
| ---- |