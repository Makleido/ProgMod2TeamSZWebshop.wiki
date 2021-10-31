# Adat struktúra

![ER Diagram](https://github.com/KDMashy/ProgMod2TeamSZWebshop/blob/main/ER-UML/ERDia.png)

* Termék
    * Név - egyedi
    * leírás
    * kép - több lehet
    * ár
    * készleten - számolt
* Partner
    * Adószám - egyedi
    * Partnernév
    * Elérhetőség - több lehet
    * Kapcsolat
    * beszerzés
        * Egységár
        * Mennyiség
        * Számla
        * Beszerzés Dátuma
* Vevő
    * VevőID - egyedi
    * Név
    * Számlázási Cím
    * Cégnév
    * Adószám
    * Törzsvásárló
    * Vásárlás
        * Vásárlás Dátuma
        * Számla
        * Fizetési mód
        * Sorszám - egyedi
        * Mennyiség
        * Egységár
* Szervíz
    * Szervíznév
    * Elérhetőség
* Gyártó
    * Név
    * Weboldal/Elérhetőség
    * Gyártói Garancia
    * GyártóID
* Kategória
    * Alkategória
        * AlkategóriaNév
    * Kategória
        * KategóriaNév