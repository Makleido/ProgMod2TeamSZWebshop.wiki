# UML Class Diagram

![Class Diagram](https://github.com/KDMashy/ProgMod2TeamSZWebshop/blob/main/ER-UML/WebShopClassDiaEredetiJavított.drawio.png)

Minden Private, ami public/protected, jelezve van

* Vevő
    * VID - protected
    * Vname : String
    * VPassword : String
    * Cím : String
    * CegNev : String
    * VAdoSzam: Integer
    * TörzsVasarlo : Boolean

Rendelkezik Register és Login Felülettel, Login után külön Admin login teszi elérhetővé az Admin felületet
Adatait csak a profilján, adott személy kérheti le, kivéve VID

* Admin
    * AdminPassw : String
    * AdminName : String
    * AdminCode : String

Külön admin loginon kell jelszó és kód is az adminnak, ő kérheti le a megrendelések adatait, illetve regisztrálhatja azokat

* Partner
    * PartnerName : String
    * Adoszam : Integer
    * PElerhetoseg : String (több lehet)
    * Kapcsolat : String (Több lehet)
    * Beszerzes - protected
        * bAr : Integer
        * bAmount : Integer
        * bSzamla : Boolean
        * bDate : String

Partner egyedet létrehozni csak admin tud

* Gyarto
    * GyartoID - protected
    * GyartoName : String
    * Website : String (lényegében elérhetőség is)
    * GyartoiGarancia : Boolean (Vállalnak e)

Gyártó egyedet csak admin hozhat létre

* Termek
    * img : String (több egyed, elérést adunk meg a képekhez)
    * Name : String
    * Description : String
    * Stock : Boolean
    * ID - protected

Termék egyedet admin hozhat létre

* Szerviz
    * szervizName : String
    * SzElerhetoseg : String

Szervíz egyedet admin hozhat létre

* Kategória
    * KatID - protected
    * KategoriaName : String
    * AlKategoriaName : String

Nemhozhatja létre semmi, egyedei meghatározottak, termékek szüűrésére használjuk

* Vasarlas
    * fizetesiMod : String
    * szamla : Boolean
    * eladasiDate: String
    * amount : Integer
    * sorszam : Integer
    * egysegAr : Integer

Egy vásárlást csak vevő, vagy nagyobb ranggal rendelkező indíthat, ehhez be kell jelentkezni