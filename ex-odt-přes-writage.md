Pravidla pro validaci SIP**, verze 45**

**Obsah**

[**Přehled změn 7**](#__RefHeading___Toc33973_584926172)

**1** [**Kontrola, zda je posuzovaný SIP adresář nebo ZIP 8**](#__RefHeading___Toc49791_1687973178)

**2** [**Kontrola, zda lze ZIP rozbalit 8**](#__RefHeading___Toc11906_1604854354)

**3** [**Kontrola, zda ZIP obsahuje právě jeden adresář 8**](#__RefHeading___Toc6501_2978758429)

**4** [**Kontrola, zda SIP obsahuje soubor mets.xml 9**](#__RefHeading___Toc14361_189178154)

**5** [**Kontrola, zda SIP obsahuje mimo podadresář komponenty jiný soubor než mets.xml 9**](#__RefHeading___Toc14364_189178154)

**6** [**Kontrola zda SIP obsahuje pouze jeden podadresář a zda se jmenuje komponenty 9**](#__RefHeading___Toc13524_336557719)

**7** [**Zjištění verze NSeSSS dle XML 9**](#__RefHeading___Toc14311_2978758429)

**8** [**Načtení XML 10**](#__RefHeading___Toc14315_2978758429)

**9** [**Kontrola, zda není použit BOM (Byte Order Mark) 11**](#__RefHeading___Toc68421_439631637)

**10** [**Kontrola, zda je deklarováno kódování (znaková sada) xml dokumentu v UTF-8 11**](#__RefHeading___Toc14317_2978758429)

**11** [**Kontrola, zda XML obsahuje právě jeden kořenový element \<mets:mets\> 11**](#__RefHeading___Toc14319_2978758429)

**12** [**Element \<mets:mets\> kontroly přítomnosti atributů a jejich hodnot 13**](#__RefHeading___Toc14321_2978758429)

12.1 [Kontrola atributu xsi:schemaLocation 13](#__RefHeading___Toc14323_2978758429)

12.2 [Kontrola atributu xmlns:nsesss 13](#__RefHeading___Toc14325_2978758429)

12.3 [Kontrola atributu xmlns:mets 15](#__RefHeading___Toc14327_2978758429)

12.4 [Kontrola atributu xmlns:xsi 15](#__RefHeading___Toc14329_2978758429)

12.5 [Kontrola atributu xmlns:tp 15](#__RefHeading___Toc18691_2978758429)

12.6 [Kontrola atributu xmlns:xlink 16](#__RefHeading___Toc18693_2978758429)

12.7 [Kontrola atributu LABEL 17](#__RefHeading___Toc18695_2978758429)

12.8 [Kontrola atributu OBJID 17](#__RefHeading___Toc18697_2978758429)

**13** [**Kontrola zda potomci elementu\<mets:mets\>, kromě elementu \<nssess:jineudaje\> neobsahují atribut xmlns 18**](#__RefHeading___Toc14331_2978758429)

**14** [**Kontrola validity xml dokumentu proti schématům mets.xsd a nsesss.xsd 18**](#__RefHeading___Toc14333_2978758429)

14.1 [Ověření validity 18](#__RefHeading___Toc53725_1795861371)

**15** [**Kontroly podle pravidel uvedených v příloze č. 2, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající 19**](#__RefHeading___Toc14335_2978758429)

15.1 [Kontrola zda element \<mets:mets\> obsahuje dceřiný element \<mets:metsHdr\> 19](#__RefHeading___Toc14337_2978758429)

15.2 [Kontrola atributů v \<mets:metsHdr\> 19](#__RefHeading___Toc18699_2978758429)

15.2.1 [Kontrola atributu LASTMODDATE, zda je v elementu \<mets:metsHdr\> uveden. 19](#__RefHeading___Toc19696_1687973178)

15.2.2 [Kontrola atributu CREATEDATE, zda je v elementu \<mets:metsHdr\> uveden. 19](#__RefHeading___Toc19698_1687973178)

15.3 [Kontrola atributu TYPE, že jeho hodnota je „ORGANIZATION“ nebo „INDIVIDUAL“ 20](#__RefHeading___Toc68423_439631637)

15.4 [Kontrola atributu ROLE, že jeho hodnota je „CREATOR“ 20](#__RefHeading___Toc68425_439631637)

15.5 [Kontrola, zda element \<mets:metsHdr\> obsahuje právě jeden dceřiný element \<mets:agent\> s atributy TYPE=“ORGANIZATION“ a ROLE=“CREATOR“ 20](#__RefHeading___Toc19700_1687973178)

15.6 [Kontrola, zda element \<mets:metsHdr\> obsahuje dceřiný element \<mets:agent\> s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“ 21](#__RefHeading___Toc36395_584926172)

15.7 [Kontrola atributu ID, zda je v elementu \<mets:agent\> uveden a jeho hodnota není prázdný řetězec 21](#__RefHeading___Toc19702_1687973178)

15.8 [Kontrola, zda element \<mets:name\> obsahuje hodnotu 22](#__RefHeading___Toc68427_439631637)

**16** [**Kontroly logických chyb obsahu xml dokumentu 23**](#__RefHeading___Toc14339_2978758429)

16.1 [Kontrola, zda element \<mets:mets\> obsahuje právě jeden dceřiný element \<mets:dmdSec\> 23](#__RefHeading___Toc33975_584926172)

16.2 [Kontrola, zda element \<mets:dmdSec\> obsahuje právě jeden dceřiný element \<mets:mdWrap\> 23](#__RefHeading___Toc33977_584926172)

16.3 [Element \<mets:mdWrap\> - kontrola přítomnosti atributů a jejich hodnot 23](#__RefHeading___Toc33979_584926172)

16.3.1 [Kontrola atributu MDTYPEVERSION, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "3.0" 23](#__RefHeading___Toc33981_584926172)

16.3.2 [Kontrola atributu OTHERMDTYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "NSESSS" 24](#__RefHeading___Toc27166_2721303823)

16.3.3 [Kontrola atributu MDTYPE, zda je jeho hodnota "OTHER" 24](#__RefHeading___Toc27168_2721303823)

16.3.4 [Kontrola atributu MIMETYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "text/xml" 24](#__RefHeading___Toc28643_2721303823)

16.4 [Kontrola, zda element \<mets:mdWrap\> obsahuje právě jeden dceřiný element \<mets:xmlData\> 25](#__RefHeading___Toc28645_2721303823)

16.5 [vyřazen 25](#__RefHeading___Toc68429_439631637)

16.6 [Kontrola, zda element \<mets:xmlData\> obsahuje pouze elementy \<nsesss:Dokument\> nebo \<nsesss:Spis\> nebo \<nsesss:Dil\> 25](#__RefHeading___Toc53727_1795861371)

**17** [**Kontrola, zda element \<mets:mets\> obsahuje alespoň jeden dceřiný element \<mets:amdSec\> 26**](#__RefHeading___Toc21293_2706622409)

17.1 [Kontrola, zda je atribut ID TAGu \<mets:amdSec\> vyplněn 26](#__RefHeading___Toc21295_2706622409)

17.2 [Kontrola, zda element \<mets:amdSec\> obsahuje právě jeden dceřiný element \<mets:digiprovMD\> 26](#__RefHeading___Toc21297_2706622409)

17.3 [Kontrola, zda element \<mets:digiprovMD\> obsahuje právě jeden dceřiný element \<mets:mdWrap\> 27](#__RefHeading___Toc21301_2706622409)

17.3.1 [Kontrola atributu MDTYPEVERSION, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "1.0" 27](#__RefHeading___Toc21303_2706622409)

17.3.2 [Kontrola atributu OTHERMDTYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "TP" 27](#__RefHeading___Toc21305_2706622409)

17.3.3 [Kontrola atributu MDTYPE, zda je jeho hodnota "OTHER" 28](#__RefHeading___Toc21307_2706622409)

17.3.4 [Kontrola atributu MIMETYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "text/xml" 28](#__RefHeading___Toc21309_2706622409)

17.4 [Kontrola, zda je obsažen transakční protokol 29](#__RefHeading___Toc21311_2706622409)

**18** [**Kontrola, zda se v \<mets:mets\> vyskytuje element \<mets:fileSec\> 29**](#__RefHeading___Toc68431_439631637)

18.1 [Kontrola, zda element \<mets:fileGrp\> obsahuje alespoň jeden element \<mets:file\> 30](#__RefHeading___Toc17060_4091241178)

18.1.1 [Kontrola atributu ID elementu \<mets:file\> 30](#__RefHeading___Toc17062_4091241178)

18.1.2 [Kontrola atributu DMDID elementu \<mets:file\> 31](#__RefHeading___Toc17064_4091241178)

18.1.3 [Kontrola atributu MIMETYPE elementu \<mets:file\> 31](#__RefHeading___Toc17066_4091241178)

18.1.4 [Kontrola atributu CHECKSUMTYPE elementu \<mets:file\> 32](#__RefHeading___Toc68433_439631637)

18.1.5 [Kontrola atributu CHECKSUM elementu \<mets:file\> 32](#__RefHeading___Toc17070_4091241178)

18.1.6 [Kontrola atributu SIZE elementu \<mets:file\> 33](#__RefHeading___Toc17072_4091241178)

18.1.7 [Kontrola atributu CREATED elementu \<mets:file\> 33](#__RefHeading___Toc17074_4091241178)

18.2 [Kontrola, zda element \<mets:file\> obsahuje právě jeden dceřinný element \<mets:FLocat\> 33](#__RefHeading___Toc17076_4091241178)

18.2.1 [Kontrola atributu xlink:type 34](#__RefHeading___Toc17078_4091241178)

18.2.2 [Kontrola atributu xlink:href 34](#__RefHeading___Toc17080_4091241178)

18.2.3 [Kontrola atributu LOCTYPE 34](#__RefHeading___Toc17082_4091241178)

18.3 [Kontrola, zda soubor uvedený v atributu xlink:href elementu FLocat existuje 35](#__RefHeading___Toc17084_4091241178)

18.4 [Kontrola, zda je na soubor v adresáři komponenty odkazováno v atributu xlink:href některého z elementů \<mets:FLocat\> 35](#__RefHeading___Toc17086_4091241178)

18.5 [Ověření kontrolních součtů souborů 35](#__RefHeading___Toc17088_4091241178)

18.6 [Ověření, zda je velikost souboru shodná s hodnotou v atributu SIZE 35](#__RefHeading___Toc17090_4091241178)

18.7 [Ověření, zda formát souboru odpovídá mimetype 36](#__RefHeading___Toc17092_4091241178)

**19** [**Kontrola, zda element \<mets:mets\> obsahuje právě jeden dceřiný element \<mets:structMap\> 36**](#__RefHeading___Toc33983_584926172)

19.1 [Kontrola, zda je v elementu \<mets:div\> obsažen atribut DMDID 36](#__RefHeading___Toc21322_2706622409)

19.2 [Kontrola, zda je v elementu \<mets:div\> obsažen atribut ADMID a jeho hodnoty 37](#__RefHeading___Toc21324_2706622409)

19.3 [Kontrola, zda je v elementu \<mets:div\> obsažen atribut Type a obsahuje přípustnou hodnotu "spisový plán", "věcná skupina", "typový spis", "součást", "dil", "spis", "dokument", "komponenta" 37](#__RefHeading___Toc17048_4091241178)

19.4 [Kontrola, zda se ve structMap vyskytuje element \<mets:fprt\> 38](#__RefHeading___Toc17050_4091241178)

19.5 [Kontrola, zda mateřskou entitou elementu \<mets:fprt\> je element \<mets:div\> s atributem Type=“komponenta“ 38](#__RefHeading___Toc17052_4091241178)

19.6 [Kontrola atributu FILEID v elementu \<mets:fptr\> 39](#__RefHeading___Toc17054_4091241178)

**20** [**Kontrola, zda zanoření elementů v sekci \<mets:structMap\> odpovídá NS. Spisový plán má více věcných skupin. Věcné skupiny maj spisy nebo typové spisy nebo dokumenty. Typové spisy mají díly. Spisy a díly mají dokumenty. Dokumenty mají bin. komponenty 40**](#__RefHeading___Toc21313_2706622409)

**21** [**Kontrola, zda element \<nsesss:Dokument\>, jehož předkem je element \<nsesss:Spis\> nebo \<nsesss:Dil\> neobsahuje v sekci \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\> 43**](#__RefHeading___Toc68435_439631637)

**22** [**Porovnání zda část spisového plánu od entity spisový plán po entitu dokument uvedená v sekci \<mets:structMap\> se shoduje s částí spisového plánu uvedeného ve jmenném prostoru nsesss v sekci \<mets:dmdSec\> 43**](#__RefHeading___Toc68437_439631637)

**23** [**Vyřazeno 45**](#__RefHeading___Toc68439_439631637)

**24** [**Kontrola, zda přiložený soubor uvedený v sekci \<mets:file\> patří do stejné nsesss:Komponenta jako jeho obraz uveden ve strukturální mapě v tagu \<mets:div\> 45**](#__RefHeading___Toc53729_1795861371)

**25** [**Testy obsahu 46**](#__RefHeading___Toc19712_1687973178)

25.1 [Kontrola duplicity identifikátorů (včetně zdroje) 46](#__RefHeading___Toc1829_1121532968)

25.2 [Kontrola vyplnění identifikátorů 46](#__RefHeading___Toc1831_1121532968)

25.3 [Kontrola vyplnění zdroje u \<nsesss:Identifikator\> 47](#__RefHeading___Toc18701_2978758429)

25.4 [Kontrola vyplnění množství u analogových dokumentů 47](#__RefHeading___Toc18703_2978758429)

25.4.1 [Kontrola vyplnění elementu \<nsesss:VytvoreneMnozstvi\> u vlastního dokumentu 47](#__RefHeading___Toc18705_2978758429)

25.4.2 [Kontrola vyplnění elementu \<nsesss:OdeslaneMnozstvi\>, \<nsesss:DatumOdeslání a \<nsesss:Prijemce\> 48](#__RefHeading___Toc18707_2978758429)

25.4.3 [Kontrola vyplnění elementu \<nsesss:DoruceneMnozstvi\> u doručeného dokumentu 49](#__RefHeading___Toc18709_2978758429)

25.4.4 [Kontrola vyplnění elementu \<nsesss:Mnozstvi\> 49](#__RefHeading___Toc18711_2978758429)

25.5 [Kontrola ukládací jednotky u analogových dokumentů 50](#__RefHeading___Toc19714_1687973178)

25.6 [Dokument bez komponent musí být označen jako analogový 50](#__RefHeading___Toc1835_1121532968)

25.7 [Seskupení obsahující analogový dokument musí mít element \<nsesss:AnalogovyDokument\> s hodnotou ano 50](#__RefHeading___Toc1837_1121532968)

25.8 [Kontrola komponent u digitálního dokumentu 51](#__RefHeading___Toc68443_439631637)

25.9 [Kontrola, zda je uveden obsah vyřízení při vyřízení jiným způsobem 52](#__RefHeading___Toc19716_1687973178)

25.10 [Kontrola, zda je uvedeno odůvodnění při vyřízení jiným způsobem 53](#__RefHeading___Toc53731_1795861371)

**26** [**Kontroly související se skartační lhůtou 53**](#__RefHeading___Toc19720_1687973178)

26.1 [Kontrola, zda je u základní entity uveden tag \<nsesss:DataceVyrazeni\> 53](#__RefHeading___Toc53733_1795861371)

26.2 [Kontrola, zda je správně uveden rok skartační operace Dokumentu 54](#__RefHeading___Toc19722_1687973178)

26.3 [Kontrola, zda je správně uveden rok skartační operace Dílu nebo Spisu 54](#__RefHeading___Toc19724_1687973178)

26.4 [Kontrola, zda nastal rok skartační operace základní entity 55](#__RefHeading___Toc19726_1687973178)

**27** [**Kontroly související se skartačním řízením 56**](#__RefHeading___Toc53735_1795861371)

27.1 [Kontrola, zda jsou vyřešeny konflikty skartačních režimů – skartační znaky 56](#__RefHeading___Toc19728_1687973178)

27.2 [Kontrola, zda mateřská entita obsahuje skartační režim 56](#__RefHeading___Toc19730_1687973178)

27.3 [Kontrola, zda dokument jako základní entita obsahuje element Vyřízení 57](#__RefHeading___Toc19732_1687973178)

27.4 [Kontrola souslednosti data otevření a uzavření entity 57](#__RefHeading___Toc19734_1687973178)

27.5 [Kontrola použití elementu SkartacniRizeni u základní entity 58](#__RefHeading___Toc19736_1687973178)

27.6 [Kontrola souladu datace elementu SkartacniRizeni vs. RokSkartacniOperace 59](#__RefHeading___Toc19738_1687973178)

27.7 [Kontrola roku skartačního řízení 60](#__RefHeading___Toc19740_1687973178)

27.8 [Kontrola časových údajů Určeného časového období 60](#__RefHeading___Toc19742_1687973178)

27.8.1 [Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:DatumDo\>, potom je jeho hodnota větší než \<nsesss:DatumOd\>. 60](#__RefHeading___Toc63821_3243952077)

27.8.2 [Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:MesicDo\>, potom je jeho hodnota větší než \<nsesss:MesicOd\>. 61](#__RefHeading___Toc63823_3243952077)

27.8.3 [Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:RokDo\>, potom je jeho hodnota větší než \<nsesss:RokOd\>. 61](#__RefHeading___Toc63825_3243952077)

27.9 [vyřazen 62](#__RefHeading___Toc19744_1687973178)

27.10 [Kontrola, zda je Dokument jako základní entita zatříděn 62](#__RefHeading___Toc19746_1687973178)

27.11 [Kontrola vyplnění příjemce u odeslaného dokumentu 63](#__RefHeading___Toc19748_1687973178)

27.11.1 [Pokud existuje element \<nsesss:Vyrizeni\> a obsahuje dětský element \<nsesss:DatumOdeslani\>, pak současně obsahuje i element \<nsesss:Prijemce\>. 63](#__RefHeading___Toc63827_3243952077)

27.11.2 [Pokud existuje element \<nsesss:Vyrizeni\> a obsahuje dětský element \<nsesss:Prijemce\>, je uveden i element \<nsesss:DatumOdeslani\>. 63](#__RefHeading___Toc63829_3243952077)

27.12 [Kontrola souladu datace spouštěcí události a vyřízení dokumentu 64](#__RefHeading___Toc19750_1687973178)

27.13 [Kontrola souladu spouštěcí události a data vyřízení nebo datum uzavření spisu 65](#__RefHeading___Toc19752_1687973178)

27.14 [Kontrola souladu spouštěcí události a data uzavření dílu 66](#__RefHeading___Toc19754_1687973178)

27.15 [Kontrola ověření autentizačních prvků 67](#__RefHeading___Toc19756_1687973178)

27.15.1 [Kontrola přítomnosti strojového zápisu času opatření komponenty (počítačového souboru) elektronickým podpisem, elektronickou značkou nebo časovým razítkem. 67](#__RefHeading___Toc63831_3243952077)

27.15.2 [Kontrola přítomnosti strojový zápis času ověření elektronického podpisu, elektronické značky nebo časového razítka. 67](#__RefHeading___Toc63833_3243952077)

27.15.3 [Kontrola přítomnosti strojového zápisu času, k němuž je vztaženo posuzování platnosti elektronického podpisu, elektronické značky nebo časového razítka. 67](#__RefHeading___Toc63835_3243952077)

27.15.4 [Kontrola souladu rozsahu platnosti certifikátu elektronického podpisu, elektronické značky nebo časového razítka. 68](#__RefHeading___Toc63837_3243952077)

27.16 [Kontrola vyplnění IČ 68](#__RefHeading___Toc19758_1687973178)

27.17 [Kontrola vyplnění hodnot názvu 69](#__RefHeading___Toc19760_1687973178)

27.18 [Upozornění na použití prvku neevidence 69](#__RefHeading___Toc19762_1687973178)

27.19 [Kontrola, zda jsou vyřešeny konflikty skartačních režimů – skartační lhůty 70](#__RefHeading___Toc19764_1687973178)

27.20 [Kontrola spisových znaků v seskupení 70](#__RefHeading___Toc19766_1687973178)

**28** [**Kontrola spisového znaku 71**](#__RefHeading___Toc199151_1622069679)

28.1 [Kontrola vyplnění jednoduchého spisového znaku u věcných skupin 71](#__RefHeading___Toc199153_1622069679)

28.2 [Kontrola plně určeného spisového znaku u věcné skupiny 72](#__RefHeading___Toc199155_1622069679)

28.2.1 [Kontrola spisového znaku u nejvýše postavené věcné skupiny 72](#__RefHeading___Toc26936_4049285487)

28.2.2 [Kontrola spisového znaku dceřinné věcné skupiny 72](#__RefHeading___Toc26938_4049285487)

28.3 [Kontrola struktury spisového znaku u součásti 73](#__RefHeading___Toc199157_1622069679)

28.4 [Kontrola spisového znaku u typového spisu 73](#__RefHeading___Toc199159_1622069679)

28.5 [Kontrola spisového znaku u základní entity 74](#__RefHeading___Toc199161_1622069679)

28.6 [Kontrola souladu věcných skupin u entit propojených pevným křížovým odkazem - zrušen 74](#__RefHeading___Toc199163_1622069679)

28.7 [Kontrola existence křížového odkazu 74](#__RefHeading___Toc26423_2995305414)

28.8 [Kontrola spisového znaku entit spojených křížovým odkazem 75](#__RefHeading___Toc26425_2995305414)

**29** [**Kontrola komponent 76**](#__RefHeading___Toc31671_2037256604)

29.1 [Pořadí komponent 76](#__RefHeading___Toc31673_2037256604)

29.2 [Pořadí a verze komponenty 77](#__RefHeading___Toc31675_2037256604)

29.3 [Pořadí a druh komponenty 77](#__RefHeading___Toc31677_2037256604)

29.4 [Forma uchování a identifikace Výstupních datových formátů 78](#__RefHeading___Toc31679_2037256604)

29.4.1 [Kontejner ZFO v SIPU 79](#__RefHeading___Toc15437_141662595)

29.4.2 [Kontrola formy uchování 80](#__RefHeading___Toc14090_141662595)

**30** [**Validace pro potřeby skartačního řízení 81**](#__RefHeading___Toc31655_2721303823)

**31** [**SIP je validní 81**](#__RefHeading___Toc63839_3243952077)

**32** [**Konec 81**](#__RefHeading___Toc19768_1687973178)

**Přehled změn**

| **verze** | **datum** | **popis změn**                                                         |
|-----------|-----------|------------------------------------------------------------------------|
| 45        |           | Výchozí podoba nové verze určené pro validaci SIP podle NSeSSS verze 4 |
| ‍45_04     |           | Zaneseny podněty P. Nimrichtrové                                       |

**1Kontrola, zda je posuzovaný SIP adresář nebo ZIP**

Kontroluje se, zda má posuzovaný SIP podobu adresáře nebo je zabalen metodou ZIP.

| *výsledek*                     | *stav*    | *kód stavu* | *vypsané hlášení*                                    | *následující krok* |
|--------------------------------|-----------|-------------|------------------------------------------------------|--------------------|
| Posuzovaný SIP je adresář      | v pořádku |             |                                                      | 5                  |
| Posuzovaný SIP je ZIP          | v pořádku |             |                                                      | 2                  |
| Posuzovaný SIP má jinou podobu | chyba     | 400110      | Předložený SIP nemá podobu adresáře nebo ZIP balíku. | 33                 |

**2Kontrola, zda lze ZIP rozbalit**

Kontroluje se, zda je došlý soubor typu zip. Zároveň se kontroluje, zda přípona souboru odpovídá formátu.

| *výsledek*                 | *stav*    | *kód stavu* | *vypsané hlášení*                  | *následující krok* |
|----------------------------|-----------|-------------|------------------------------------|--------------------|
| ZIP se podařilo rozbalit   | v pořádku |             |                                    | 3                  |
| ZIP se nepodařilo rozbalit | chyba     | 400120      | Soubor ZIP se nepodařilo rozbalit. | 33                 |

**3Kontrola, zda ZIP obsahuje právě jeden adresář**

| *výsledek*                                                                                           | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                     | *následující krok* |
|------------------------------------------------------------------------------------------------------|-----------|-------------|-------------------------------------------------------------------------------------------------------|--------------------|
| Zip po rozbalení obsahuje v kořeni právě jeden adresář, jehož jméno je shodné s názvem ZIP souboru   | v pořádku |             |                                                                                                       | 4                  |
| Zip po rozbalení neobsahuje právě jeden adresář                                                      | chyba     | 400130      | Obsah zip souboru není v jediném adresáři.                                                            | 33                 |
| Zip po rozbalení obsahuje v kořeni právě jeden adresář, jehož jméno není shodné s názvem ZIP souboru | chyba     | 400140      | Jméno root adresáře v zip souboru musí být shodné se jménem zip souboru až na extenzi. Není tomu tak. | 33                 |

**4Kontrola délky názvu SIP**

Kontrola názvu SIP - nepřítomnosti nečeských znaků v názvech SIP + maximální délka názvu 64 znaků – NSESSS 9.2.12

| *výsledek*                                                    | *stav*    | *kód stavu* | *vypsané hlášení*                                                 | *následující krok* |
|---------------------------------------------------------------|-----------|-------------|-------------------------------------------------------------------|--------------------|
| Název je kratší než 65 znaků a neobsahuje znaky s diakritikou | v pořádku |             |                                                                   | 5                  |
| Název je delší než 64 znaků                                   | chyba     | ???         | Délka názvu SIP je delší než povolených 64 znaků (NSeSSS 9.2.12). | 33                 |
| Zip obsahuje znaky s diakritikou                              | chyba     | ???         | Jméno názvu SIP obsahuje nepovolené znaky.                        | 33                 |

**5Kontrola, zda SIP obsahuje soubor mets.xml**

| *výsledek*              | *stav*    | *kód stavu* | *vypsané hlášení*                                  | *následující krok* |
|-------------------------|-----------|-------------|----------------------------------------------------|--------------------|
| SIP obsahuje mets.xml   | v pořádku |             |                                                    | 6                  |
| SIP neobsahuje mets.xml | chyba     | 400150      | Soubor mets.xml na očekávaném místě nebyl nalezen. | 33                 |

**6Kontrola, zda SIP obsahuje mimo podadresář komponenty jiný soubor než mets.xml**

| *výsledek*                                                         | *stav*    | *kód stavu* | *vypsané hlášení*                                                    | *následující krok* |
|--------------------------------------------------------------------|-----------|-------------|----------------------------------------------------------------------|--------------------|
| SIP neobsahuje mimo podadresář komponenty jiný soubor než mets.xml | v pořádku |             |                                                                      | 7                  |
| SIP obsahuje mimo podadresář komponenty jiný soubor než mets.xml   | chyba     | 400160      | Na adresářové úrovni souboru mets.xml je jiný soubor nežli mets.xml. | 33                 |

**7Kontrola zda SIP obsahuje pouze jeden podadresář a zda se jmenuje komponenty**

| *výsledek*                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                                       | *následující krok* |
|------------------------------------------------|-----------|-------------|-------------------------------------------------------------------------|--------------------|
| SIP neobsahuje žádný podadresář                | v pořádku |             |                                                                         | 8                  |
| SIP obsahuje právě jeden podadresář komponenty | v pořádku |             |                                                                         | 8                  |
| SIP obsahuje jiný podadresář než komponenty    | chyba     | 400170      | Na adresářové úrovni souboru mets.xml je jiný adresář nežli komponenty. | 33                 |

**8Zjištění verze NSeSSS dle XML**

Zjišťuje se, zda je zaslaný SIP vytvořený dle verze 2 či verze 3 NSeSSS. Zjišťuje se výskyt řetězce xmlns:nsesss=“http://www.mvcr.cz/nsesss/v1“, xmlns:nsesss=“http://www.mvcr.cz/nsesss/v2“ nebo xmlns:nsesss=“http://www.mvcr.cz/nsesss/v3“ v elementu \<mets:mets\>.

| *výsledek*                                                                                                                                                                                                           | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                                                                  | *následující krok*                                  |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------|
|                                                                                                                                                                                                                      | chyba     | 400400      | Nepodařilo se načíst mets.xml jako textový soubor.                                                                                                                 | 33                                                  |
|                                                                                                                                                                                                                      | chyba     | 400410      | mets.xml neobsahuje element \<mets:mets\>.                                                                                                                         | 33                                                  |
| XML obsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v1“                                                                                                                                                     | chyba     | 400420      | SIP je vytvořen dle verze 1 NSESSS, což není přípustné.                                                                                                            | 33                                                  |
| XML obsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v2“                                                                                                                                                     | chyba     | 400430      | SIP je vytvořen dle verze 2 NSeSSS (VMV 64/2012), což není přípustné. Od 4. 7. 2018 musí být SIP tvořen dle aktuální verze NSeSSS (V nebo VMV 57/2017)MV 42/2023). | 33                                                  |
| XML obsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v3“                                                                                                                                                     | v pořádku | 400440      |                                                                                                                                                                    | Kontroly pokračují podle pravidel podle VMV 57/2017 |
| XML obsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v4“                                                                                                                                                     | v pořádku |             |                                                                                                                                                                    |                                                     |
| XML neobsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v1“, xmlns:nsesss=“http://www.mvcr.cz/nsesss/v2“, xmlns:nsesss=“http://www.mvcr.cz/nsesss/v3“ ani řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v4“ | chyba     | 400450      | Nepodařilo se zjistit verzi NSeSSS                                                                                                                                 | 33                                                  |

**9Načtení XML**

Spolu s načtením dojde k validaci proti XSD. Pokud je ve schemaLocaction správný odkaz, použijí se soubory z lokálního disku. V opačném případě se pokusí načíst soubory z odkazů.

| *výsledek*                                             | *stav*    | *kód stavu* | *vypsané hlášení*                                       | *následující krok* |
|--------------------------------------------------------|-----------|-------------|---------------------------------------------------------|--------------------|
| XML načteno                                            | v pořádku |             |                                                         | 10                 |
| Timeout při načítání                                   | chyba     | 400330      | Time out při čtení xml souboru.                         | 33                 |
| XML se nepodařilo načíst z důvodu chybné struktury XML | chyba     | 400320      | Nepodařilo se načíst xml z důvodu chybné struktury xml. | 33                 |
| Nepodařilo se načíst XML                               | chyba     | 300310      | Nepodařilo se načíst XML                                | 33                 |

**10Kontrola, zda není použit BOM (Byte Order Mark)**

Dle NSeSSS (požadavek 11.2.7) je znakovou sadou souboru XML Unicode/UCS v kódování UTF 8 bez BOM (Byte order mark). Ověřuje se, zda soubor nezačíná skvencí bytů 0xEF 0xBB 0xBF (UTF-8), 0xFE 0xFF (UTF-16 big endian) nebo 0xFF 0xFE (UTF-16 little endian).

| *výsledek*    | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                                | *následující krok* |
|---------------|-----------|-------------|----------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Nenalezen BOM | v pořádku |             |                                                                                                                                  | 11                 |
| Nalezen BOM   | chyba     | 400410      | Nalezen BOM (Byte Order Mark). Dle NSeSSS (požadavek 11.2.7) je znakovou sadou souboru XML Unicode/UCS v kódování UTF 8 bez BOM. | 33                 |

**11Kontrola, zda je deklarováno kódování (znaková sada) xml dokumentu v UTF-8**

| *výsledek*                             | *stav*    | *kód stavu* | *vypsané hlášení*                                       | *následující krok* |
|----------------------------------------|-----------|-------------|---------------------------------------------------------|--------------------|
| Deklarováno kódování UTF-8             | v pořádku |             |                                                         | 12                 |
| Deklarováno je jiné kódování než UTF-8 | chyba     | 400420      | V dokumentu je deklarována jiná znaková sada než utf-8. | 33                 |

**12Kontrola, zda XML obsahuje právě jeden kořenový element \<mets:mets\>**

| *výsledek*                                    | *stav*    | *kód stavu* | *vypsané hlášení*                        | *následující krok* |
|-----------------------------------------------|-----------|-------------|------------------------------------------|--------------------|
| XML obsahuje kořenový element \<mets:mets\>   | v pořádku |             |                                          | 13                 |
| XML neobsahuje kořenový element \<mets:mets\> | chyba     | 410010      | SIP XML neobsahuje element \<mets:mets\> | 33                 |

**13Element \<mets:mets\> kontroly přítomnosti atributů a jejich hodnot**

Kapitola obsahuje testy atributů elementu \<mets:mets\>. Kompletní testování může skončit dvěma výsledky a zahajuje se testem 13.1 Kontrola atributu xsi:schemaLocation.

**13.1Kontrola atributu xsi:schemaLocation**

Dle přílohy č. 3 má být hodnota atributu:

"<http://www.loc.gov/METS/> <http://www.loc.gov/standards/mets/mets.xsd>

<http://www.mvcr.cz/nsesss/v4> <https://www.mvcr.cz/nsesss/v4/nsesss.xsd>

http://www.mvcr.cz/nsesss/2023/log https://www.mvcr.cz/nsesss/v4/nsesss-TrP.xsd“

| *výsledek*                                   | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                                                                                                                                                                                                                      | *následující krok* |
|----------------------------------------------|-----------|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| SchemaLocation odpovídá výše uvedeným zněním | v pořádku |             |                                                                                                                                                                                                                                                                                                                        | 13.2               |
| SchemaLocation se liší.                      | chyba     | 410030      | Atribut xsi:schemaLocation je v elementu \<mets:mets\> uveden, ale jeho hodnota není rovna "http://www.loc.gov/METS/ http://www.loc.gov/standards/mets/mets.xsd http://www.mvcr.cz/nsesss/v4 https://www.mvcr.cz/nsesss/v4/nsesss.xsd http://www.mvcr.cz/nsesss/2023/log https://www.mvcr.cz/nsesss/v4/nsesss-TrP.xsd“ | 33                 |
| SchemaLocation není uvedeno                  | chyba     | 410020      | Atribut xsi:schemaLocation není v elementu \<mets:mets\> uveden                                                                                                                                                                                                                                                        | 33                 |

**13.2Kontrola atributu xmlns:nsesss**

Atribut má mít hodnotu "http://www.mvcr.cz/nsesss/v3".

| *výsledek*                                        | *stav*    | *kód stavu* | *vypsané hlášení*                                                               | *následující krok* |
|---------------------------------------------------|-----------|-------------|---------------------------------------------------------------------------------|--------------------|
| Atribut má hodnotu "http://www.mvcr.cz/nsesss/v3" | v pořádku |             |                                                                                 | 13.3               |
| Atribut má jinou hodnotu                          | chyba     | 410050      | Atribut xmlns:nsesss je uveden, ale nemá hodnotu "http://www.mvcr.cz/nsesss/v4" | 33                 |
| Atribut není uveden                               | chyba     | 410040      | Atribut xmlns:nsesss není v elementu \<mets:mets\> uveden.                      | 33                 |

**13.3Kontrola atributu xmlns:mets**

Atribut má mít hodnotu "http://www.loc.gov/METS/".

| *výsledek*                                    | *stav*    | *kód stavu* | *vypsané hlášení*                                                         | *následující krok* |
|-----------------------------------------------|-----------|-------------|---------------------------------------------------------------------------|--------------------|
| Atribut má hodnotu "http://www.loc.gov/METS/" | v pořádku |             |                                                                           | 13.4               |
| Atribut má jinou hodnotu                      | chyba     | 410070      | Atribut xmlns:mets je uveden, ale nemá hodnotu "http://www.loc.gov/METS/" | 33                 |
| Atribut není uveden                           | chyba     | 410060      | Atribut xmlns:mets není v elementu \<mets:mets\> uveden.                  | 33                 |

**13.4Kontrola atributu xmlns:xsi**

Atribut má mít hodnotu "http://www.w3.org/2001/XMLSchema-instance".

| *výsledek*                                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                                                         | *následující krok*            |
|----------------------------------------------------------------|-----------|-------------|-------------------------------------------------------------------------------------------|-------------------------------|
| Atribut má hodnotu "http://www.w3.org/2001/XMLSchema-instance" | v pořádku |             |                                                                                           | Chyba: zdroj odkazu nenalezen |
| Atribut má jinou hodnotu                                       | chyba     | 410090      | Atribut xmlns:xsi je uveden, ale nemá hodnotu "http://www.w3.org/2001/XMLSchema-instance" | 33                            |
| Atribut není uveden                                            | chyba     | 410080      | Atribut xmlns:xsi není v elementu \<mets:mets\> uveden.                                   |                               |

**13.5Kontrola atributu xmlns:tp**

Atribut má mít hodnotu "http://nsess.public.cz/erms_trans/v_01_01".

| *výsledek*                                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                                                 | *následující krok* |
|----------------------------------------------------------------|-----------|-------------|-----------------------------------------------------------------------------------|--------------------|
| Atribut má hodnotu "http://www.w3.org/2001/XMLSchema-instance" | v pořádku |             |                                                                                   | 13.6               |
| Atribut má jinou hodnotu                                       | chyba     | 410150      | Atribut xmlns:tp je uveden, ale nemá hodnotu "http://www.mvcr.cz/nsesss/2023/log" | 33                 |
| Atribut není uveden                                            | chyba     | 410140      | Atribut xmlns:tp není v elementu \<mets:mets\> uveden.                            | 33                 |

**13.6Kontrola atributu xmlns:xlink**

Atribut má mít hodnotu "http://www.w3.org/1999/xlink".

| *výsledek*                                        | *stav*    | *kód stavu* | *vypsané hlášení*                                                              | *následující krok* |
|---------------------------------------------------|-----------|-------------|--------------------------------------------------------------------------------|--------------------|
| Atribut má hodnotu "http://www.w3.org/1999/xlink" | v pořádku |             |                                                                                | 13.7               |
| Atribut má jinou hodnotu                          | chyba     | 410110      | Atribut xmlns:xlink je uveden, ale nemá hodnotu "http://www.w3.org/1999/xlink" | 33                 |
| Atribut není uveden                               | chyba     | 410100      | Atribut xmlns:xlink není v elementu \<mets:mets\> uveden.                      | 33                 |

**13.7Kontrola atributu LABEL**

Atribut má mít hodnotu „Datový balíček pro provedení skartačního řízení" nebo "Datový balíček pro předávání dokumentů a jejich metadat do archivu" .

| *výsledek*                                                                                                         | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                                                                     | *následující krok* |
|--------------------------------------------------------------------------------------------------------------------|-----------|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Atribut má hodnotu "Datový balíček pro předávání dokumentů a jejich metadat do archivu"                            | v pořádku |             |                                                                                                                                                                       | 13.8               |
| Atribut má hodnotu „Datový balíček pro provedení skartačního řízení" a jedná o posouzení SIPu pro skartační řízení | v pořádku |             |                                                                                                                                                                       | 13.8               |
| Atribut má hodnotu „Datový balíček pro provedení skartačního řízení" a jedná se o předání do archivu               | chyba     | 410180      | SIP je kontrolován jako SIP pro předání do archivu, podle hodnoty atributu LABEL je to skartační SIP (LABEL="Datový balíček pro provedení skartačního řízení").       | 33                 |
| Atribut má jinou hodnotu                                                                                           | chyba     | 410170      | Atribut LABEL je uveden, ale nemá hodnotu „Datový balíček pro provedení skartačního řízení" nebo "Datový balíček pro předávání dokumentů a jejich metadat do archivu" | 33                 |
| Atribut není uveden                                                                                                | chyba     | 410160      | Atribut LABEL není v elementu \<mets:mets\> uveden.                                                                                                                   | 33                 |

**13.8Kontrola atributu OBJID**

OBJID identifikuje balíček SIP. Jde o jedinečný identifikátor balíčku v rámci původce. Jeho konstrukce není předepsána.

| *výsledek*                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                     | *následující krok* |
|------------------------------------------------|-----------|-------------|-------------------------------------------------------|--------------------|
| Atribut je uveden a jeho hodnota není prázdná  | v pořádku |             |                                                       | 14                 |
| Atribut je uveden, ale jeho hodnota je prázdná | chyba     | 410210      | Atribut OBJID je uveden, ale jeho hodnota je prázdná. | 33                 |
| Atribut není uveden                            | chyba     | 410200      | Atribut OBJID není v elementu \<mets:mets\> uveden.   | 33                 |

**14Kontrola zda potomci elementu\<mets:mets\>, kromě elementu \<nssess:jineudaje\> neobsahují atribut xmlns**

| *výsledek*                                                                                                | *stav*    | *kód stavu* | *vypsané hlášení*                                      | *následující krok* |
|-----------------------------------------------------------------------------------------------------------|-----------|-------------|--------------------------------------------------------|--------------------|
| Potomci elementu \<mets:mets\>, kromě elementu \<nssess:jineudaje\>, neobsahují atribut xmlns             | v pořádku |             |                                                        | 15                 |
| Alespoň jeden potomek elementu \<mets:mets\>, kromě elementu \<nssess:jineudaje\>, obsahuje atribut xmlns | chyba     | 410500      | Element *jmenoElementu* nesmí obsahovat atribut xmlns. | 33                 |

**15Kontrola validity xml dokumentu proti schématům mets.xsd a nsesss.xsd**

| *výsledek*                                                                          | *stav*     | *kód stavu* | *vypsané hlášení*                                                                   | *následující krok* |
|-------------------------------------------------------------------------------------|------------|-------------|-------------------------------------------------------------------------------------|--------------------|
| XML dokument je validní vůči xsd schématům                                          | v pořádku  |             |                                                                                     | 16                 |
| XML dokument není validní vůči xsd schématům                                        | chyba      | 417010      | Text hlášení poskytne Microsoft validátor a liší se případ od případu.              |                    |
| Upozornění během validace XML dokumentu vůči xsd schématům                          | upozornění | 417015      | Text hlášení poskytne Microsoft validátor a liší se případ od případu.              |                    |
| Digitální podpis XML dokument není validní vůči xsd schématům                       | chyba      | 417030      | Text hlášení poskytne Microsoft validátor a liší se případ od případu.              |                    |
| Upozornění během validace digitálního podpisu XML dokumentu vůči xsd schématům      | upozornění | 417040      | Text hlášení poskytne Microsoft validátor a liší se případ od případu.              | 33                 |
| Time out při kontrole v alidity xml dokumentu proti schématům mets.xsd a nsesss.xsd | chyba      | 417020      | Time out při kontrole v alidity xml dokumentu proti schématům mets.xsd a nsesss.xsd | 33                 |

**17Kontroly podle pravidel uvedených v příloze č. 2, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající**

Kapitola obsahuje podle pravidel uvedených v příloze č. 3, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající. Kompletní testování může skončit dvěma výsledky a zahajuje se testem 16.1 Kontrola zda element \<mets:mets\> obsahuje dceřiný element \<mets:metsHdr\>.

**17.1Kontrola zda element \<mets:mets\> obsahuje dceřiný element \<mets:metsHdr\>**

| *výsledek*                    | *stav*    | *kód stavu* | *vypsané hlášení*                                                | *následující krok* |
|-------------------------------|-----------|-------------|------------------------------------------------------------------|--------------------|
| \<mets:metsHdr\> je obsažen   | v pořádku |             |                                                                  | 16.2.1             |
| \<mets:metsHdr\> není obsažen | chyba     | 420010      | Element\<mets:mets\>neobsahuje dceřiný element \<mets:metsHdr\>. | 33                 |

**17.2Kontrola atributů v \<mets:metsHdr\>**

17.2.1Kontrola atributu LASTMODDATE, zda je v elementu \<mets:metsHdr\> uveden.

| *výsledek*                                                                                      | *stav*    | *kód stavu* | *vypsané hlášení*                                            | *následující krok* |
|-------------------------------------------------------------------------------------------------|-----------|-------------|--------------------------------------------------------------|--------------------|
| Atribut LASTMODDATE je v elementu \<mets:metsHdr\> uveden a datum je validní dle normy ISO 8601 | v pořádku |             |                                                              | 16.2.2             |
| Atribut LASTMODDATE není v elementu \<mets:metsHdr\> uveden.                                    | chyba     | 421010      | Atribut LASTMODDATE není v elementu \<mets:metsHdr\> uveden. | 33                 |

17.2.2Kontrola atributu CREATEDATE, zda je v elementu \<mets:metsHdr\> uveden.

| *výsledek*                                                                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                           | *následující krok* |
|------------------------------------------------------------------------------------------------|-----------|-------------|-------------------------------------------------------------|--------------------|
| Atribut CREATEDATE je v elementu \<mets:metsHdr\> uveden a datum je validní dle normy ISO 8601 | v pořádku |             |                                                             | 16.3               |
| Atribut CREATEDATE není v elementu \<mets:metsHdr\> uveden.                                    | chyba     | 421030      | Atribut CREATEDATE není v elementu \<mets:metsHdr\> uveden. | 33                 |

**17.3Kontrola atributu TYPE, že jeho hodnota je „ORGANIZATION“ nebo „INDIVIDUAL“**

| *výsledek*                                                                                 | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                    | *následující krok* |
|--------------------------------------------------------------------------------------------|-----------|-------------|------------------------------------------------------------------------------------------------------|--------------------|
| V elementu \<mets:agent\> je hodnota atributu TYPE rovna „ORGANIZATION“ nebo „INDIVIDUAL“. | v pořádku |             |                                                                                                      | 16.4               |
| V elementu \<mets:agent\> hodnota atributu TYPE není „ORGANIZATION“ nebo „INDIVIDUAL“.     | chyba     | 422030      | V elementu \<mets:agent\> není hodnota atributu TYPE rovna ani „ORGANIZATION“ ani nebo „INDIVIDUAL“. | 33                 |

**17.4Kontrola atributu ROLE, že jeho hodnota je „CREATOR“**

| *výsledek*                                                            | *stav*    | *kód stavu* | *vypsané hlášení*                                                     | *následující krok* |
|-----------------------------------------------------------------------|-----------|-------------|-----------------------------------------------------------------------|--------------------|
| V elementu \<mets:agent\> je hodnota atributu ROLE rovna „CREATOR“.   | v pořádku |             |                                                                       | 16.5               |
| V elementu \<mets:agent\> hodnota atributu ROLE není rovna „CREATOR“. | chyba     | 422040      | V elementu \<mets:agent\> hodnota atributu ROLE není rovna „CREATOR“. | 33                 |

**17.5Kontrola, zda element \<mets:metsHdr\> obsahuje právě jeden dceřiný element \<mets:agent\> s atributy TYPE=“ORGANIZATION“ a ROLE=“CREATOR“**

| *výsledek*                                                                                                      | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                               | *následující krok* |
|-----------------------------------------------------------------------------------------------------------------|-----------|-------------|-----------------------------------------------------------------------------------------------------------------|--------------------|
| Element \<mets:metsHdr\> obsahuje dceřiný element \<mets:agent\> s atributy TYPE=“ORGANIZATION a ROLE=CREATOR   | v pořádku |             |                                                                                                                 | 16.6               |
| Element \<mets:metsHdr\> neobsahuje dceřiný element \<mets:agent\> s atributy TYPE=“ORGANIZATION a ROLE=CREATOR | chyba     | 422010      | Element \<mets:metsHdr\> neobsahuje dceřiný element \<mets:agent\> s atributy TYPE=“ORGANIZATION a ROLE=CREATOR | 33                 |

**17.6Kontrola, zda element \<mets:metsHdr\> obsahuje dceřiný element \<mets:agent\> s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“**

| *výsledek*                                                                                                         | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                | *následující krok* |
|--------------------------------------------------------------------------------------------------------------------|-----------|-------------|------------------------------------------------------------------------------------------------------------------|--------------------|
| Element \<mets:metsHdr\> obsahuje dceřiný element \<mets:agent\> s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“     | v pořádku |             |                                                                                                                  | 16.7               |
| Element \<mets:metsHdr\> neobsahuje dceřiný element \<mets:agent\> s atributy TYPE=“ORGANIZATION“ a ROLE=“CREATOR“ | chyba     | 422020      | Element \<mets:metsHdr\> neobsahuje dceřiný element \<mets:agent\> s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“ | 33                 |

**17.7Kontrola atributu ID, zda je v elementu \<mets:agent\> uveden a jeho hodnota není prázdný řetězec**

| *výsledek*                                        | *stav*    | *kód stavu* | *vypsané hlášení*                                 | *následující krok* |
|---------------------------------------------------|-----------|-------------|---------------------------------------------------|--------------------|
| Atribut ID je v elementu \<mets:agent\> uveden    | v pořádku |             |                                                   | 16.8               |
| Atribut ID není v elementu \<mets:agent\> uveden. | chyba     | 422000      | V elementu \<mets:agent\> není uveden atribut ID. | 33                 |

**17.8Kontrola, zda element \<mets:name\> obsahuje hodnotu**

Element \<mets:name\> je dle NSeSSS povinný a jako takový by měl obsahovat neprázdnou hodnotu.

| *výsledek*                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                 | *následující krok* |
|------------------------------------------------|-----------|-------------|---------------------------------------------------|--------------------|
| Obsah elementu \<mets:name\> obsahuje hodnotu. | v pořádku |             |                                                   | 17.1               |
| Obsah elementu \<mets:name\> je prázdný        | chyba     | ????????    | Elementu \<mets:name\> obsahuje prázdnou hodnotu. | 33                 |

**18Kontroly logických chyb obsahu xml dokumentu**

Kapitola obsahuje kontroly podle pravidel uvedených v příloze č. 3, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající. Kompletní testování může skončit dvěma výsledky a zahajuje se testem 17.1

**18.1Kontrola, zda element \<mets:mets\> obsahuje právě jeden dceřiný element \<mets:dmdSec\>**

| *výsledek*                                                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                                              | *následující krok* |
|--------------------------------------------------------------------------------|-----------|-------------|--------------------------------------------------------------------------------|--------------------|
| Element \<mets:mets\> obsahuje jeden dceřiný element \<mets:dmdSec\>           | v pořádku |             |                                                                                | 17.2               |
| Element \<mets:mets\> neobsahuje dceřiný element \<mets:dmdSec\>.              | chyba     | 423010      | Element \<mets:mets\> neobsahuje dceřiný element \<mets:dmdSec\>.              | 33                 |
| Element \<mets:mets\> obsahuje více než jeden dceřiný element \<mets:dmdSec\>. | chyba     | 423020      | Element \<mets:mets\> obsahuje více než jeden dceřiný element \<mets:dmdSec\>. | 33                 |

**18.2Kontrola, zda element \<mets:dmdSec\> obsahuje právě jeden dceřiný element \<mets:mdWrap\>**

| *výsledek*                                                             | *stav*    | *kód stavu* | *vypsané hlášení*                                                   | *následující krok* |
|------------------------------------------------------------------------|-----------|-------------|---------------------------------------------------------------------|--------------------|
| Element \<mets:dmdSec\> obsahuje jeden dceřiný element \<mets:mdWrap\> | v pořádku |             |                                                                     | 17.3.1             |
| Element \<mets:dmdSec\> neobsahuje dceřiný element \<mets:mdWrap\>.    | chyba     | 424010      | Element \<mets:dmdSec\> neobsahuje dceřiný element \<mets:mdWrap\>. | 33                 |

**18.3Element \<mets:mdWrap\> - kontrola přítomnosti atributů a jejich hodnot**

18.3.1Kontrola atributu MDTYPEVERSION, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "3.0"

| výsledek                                                                                       | stav      | kód stavu | vypsané hlášení                                                                                | následující krok |
|------------------------------------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------------------|------------------|
| Atribut MDTYPEVERSION je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "3.0"             | v pořádku |           |                                                                                                | 17.3.2           |
| Atribut MDTYPEVERSION není v elementu \<mets:mdWrap\> uveden.                                  | chyba     | 424020    | Atribut MDTYPEVERSION není v elementu \<mets:mdWrap\> uveden.                                  | 33               |
| Atribut MDTYPEVERSION je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "3.0". | chyba     | 424030    | Atribut MDTYPEVERSION je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "3.0". | 33               |

18.3.2Kontrola atributu OTHERMDTYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "NSESSS"

| výsledek                                                                                        | stav      | kód stavu | vypsané hlášení                                                                                 | následující krok |
|-------------------------------------------------------------------------------------------------|-----------|-----------|-------------------------------------------------------------------------------------------------|------------------|
| Atribut OTHERMDTYPE je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "NSESSS"             | v pořádku |           |                                                                                                 | 17.3.3           |
| Atribut OTHERMDTYPE není v elementu \<mets:mdWrap\> uveden.                                     | chyba     | 424040    | Atribut OTHERMDTYPE není v elementu \<mets:mdWrap\> uveden.                                     | 33               |
| Atribut OTHERMDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "NSESSS". | chyba     | 424050    | Atribut OTHERMDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "NSESSS". | 33               |

18.3.3Kontrola atributu MDTYPE, zda je jeho hodnota "OTHER"

| výsledek                                                                                  | stav      | kód stavu | vypsané hlášení                                                                           | následující krok |
|-------------------------------------------------------------------------------------------|-----------|-----------|-------------------------------------------------------------------------------------------|------------------|
| Atribut MDTYPE je v elementu \<mets:mdWrap\> uveden a jeho hodna je "OTHER"               | v pořádku |           |                                                                                           | 17.3.4           |
| Atribut MDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "OTHER". | chyba     | 424070    | Atribut MDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "OTHER". | 33               |

18.3.4Kontrola atributu MIMETYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "text/xml"

| výsledek                                                                                       | stav      | kód stavu | vypsané hlášení                                                                                | následující krok |
|------------------------------------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------------------|------------------|
| Atribut MIMETYPE je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "text/xml"             | v pořádku |           |                                                                                                | 17.4             |
| Atribut MIMETYPE není v elementu \<mets:mdWrap\> uveden.                                       | chyba     | 424080    | Atribut MIMETYPE není v elementu \<mets:mdWrap\> uveden.                                       | 33               |
| Atribut MIMETYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "text/xml". | chyba     | 424090    | Atribut MIMETYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "text/xml". | 33               |

**18.4Kontrola, zda element \<mets:mdWrap\> obsahuje právě jeden dceřiný element \<mets:xmlData\>**

| výsledek                                                                 | stav      | kód stavu | vypsané hlášení                                                      | následující krok |
|--------------------------------------------------------------------------|-----------|-----------|----------------------------------------------------------------------|------------------|
| Element \<mets:mdWrap\> obsahuje jeden dceřiný element \<mets:xmlData\>. | v pořádku |           |                                                                      | 17.6             |
| Element \<mets:mdWrap\> neobsahuje dceřiný element \<mets:xmlData\>.     | chyba     | 425010    | Element \<mets:mdWrap\> neobsahuje dceřiný element \<mets:xmlData\>. | 33               |

**18.5 vyřazen**

**18.6Kontrola, zda element \<mets:xmlData\> obsahuje pouze elementy \<nsesss:Dokument\> nebo \<nsesss:Spis\> nebo \<nsesss:Dil\>**

| Výsledek                                                                                                                              | stav      | kód stavu | vypsané hlášení                                                                                                                    | následující krok |
|---------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Element \<mets:xmlData\> neobsahuje jiný typ dceřiného elementu, než je \<nsesss:Dokument\> nebo \<nsesss:Spis\> nebo \<nsesss:Dil\>. | v pořádku |           |                                                                                                                                    | 18               |
| Element \<mets:xmlData\> obsahuje jiný typ elementu, než je element typu \<nsesss:Dokument\>, \<nsesss:Spis\> nebo \<nsesss:Dil\>.    | chyba     | 425020    | Element \<mets:xmlData\> obsahuje jiný typ elementu, než je element typu \<nsesss:Dokument\>, \<nsesss:Spis\> nebo \<nsesss:Dil\>. | 33               |

**19Kontrola, zda element \<mets:mets\> obsahuje alespoň jeden dceřiný element \<mets:amdSec\>**

| Výsledek                                                                      | stav      | kód stavu | vypsané hlášení                                                   | následující krok |
|-------------------------------------------------------------------------------|-----------|-----------|-------------------------------------------------------------------|------------------|
| Element \<mets:mets\> obsahuje alespoň jeden dceřiný element \<mets:amdSec\>. | v pořádku |           |                                                                   | 18.1             |
| Element \<mets:mets\> neobsahuje dceřiný element \<mets:amdSec\>.             | chyba     | 430010    | Element \<mets:mets\> neobsahuje dceřiný element \<mets:amdSec\>. | 33               |

**19.1Kontrola, zda je atribut ID TAGu \<mets:amdSec\> vyplněn**

| Výsledek                                      | stav      | kód stavu | vypsané hlášení                               | následující krok |
|-----------------------------------------------|-----------|-----------|-----------------------------------------------|------------------|
| Atribut ID TAGu \<mets:amdSec\> je vyplněn.   | v pořádku |           |                                               | 18.2             |
| Atribut ID TAGu \<mets:amdSec\> není vyplněn. | chyba     | 430020    | Atribut ID TAGu \<mets:amdSec\> není vyplněn. | 33               |

**19.2Kontrola, zda element \<mets:amdSec\> obsahuje právě jeden dceřiný element \<mets:digiprovMD\>**

| *výsledek*                                                                           | *stav*    | *kód stavu* | *vypsané hlášení*                                                                    | *následující krok* |
|--------------------------------------------------------------------------------------|-----------|-------------|--------------------------------------------------------------------------------------|--------------------|
| Element \<mets:amdSec\> obsahuje dceřiný element \<mets:digiprovMD\>.                | v pořádku |             |                                                                                      | 18.3               |
| Element \<mets:amdSec\> neobsahuje dceřiný element \<mets:digiprovMD\>.              | chyba     | 431010      | Element \<mets:amdSec\> neobsahuje dceřiný element \<mets:digiprovMD\>.              | 33                 |
| Element \<mets:amdSec\> obsahuje více než jeden dceřiný element \<mets:digiprovMD\>. | chyba     | 431020      | Element \<mets:amdSec\> obsahuje více než jeden dceřiný element \<mets:digiprovMD\>. | 33                 |

**19.3Kontrola, zda element \<mets:digiprovMD\> obsahuje právě jeden dceřiný element \<mets:mdWrap\>**

| *výsledek*                                                                   | *stav*    | *kód stavu* | *vypsané hlášení*                                                        | *následující krok* |
|------------------------------------------------------------------------------|-----------|-------------|--------------------------------------------------------------------------|--------------------|
| Element \<mets:digiprovMD\> obsahuje jeden dceřiný element \<mets:mdWrap\>.  | v pořádku |             |                                                                          | 18.3.1             |
| Element \<mets:digiprovMD\> neobsahuje dceřiný element \<mets:mdWrap\>.      | chyba     | 432010      | Element \<mets:digiprovMD\> neobsahuje dceřiný element \<mets:mdWrap\>.  | 33                 |

19.3.1Kontrola atributu MDTYPEVERSION, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "1.0"

| *výsledek*                                                                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                                                              | *následující krok* |
|------------------------------------------------------------------------------------------------|-----------|-------------|------------------------------------------------------------------------------------------------|--------------------|
| Atribut MDTYPEVERSION je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "1.0".            | v pořádku |             |                                                                                                | 18.3.2             |
| Atribut MDTYPEVERSION není v elementu \<mets:mdWrap\> uveden.                                  | chyba     | 432030      | Atribut MDTYPEVERSION není v elementu \<mets:mdWrap\> uveden.                                  | 33                 |
| Atribut MDTYPEVERSION je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "1.0". | chyba     | 432040      | Atribut MDTYPEVERSION je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "1.0". | 33                 |

19.3.2Kontrola atributu OTHERMDTYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "TP"

| Výsledek                                                                                     | stav      | kód stavu | vypsané hlášení                                                                              | následující krok |
|----------------------------------------------------------------------------------------------|-----------|-----------|----------------------------------------------------------------------------------------------|------------------|
| Atribut OTHERMDTYPE je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "TP".             | v pořádku |           |                                                                                              | 18.3.3           |
| Atribut OTHERMDTYPE není v elementu \<mets:mdWrap\> uveden.                                  | chyba     | 432050    | Atribut OTHERMDTYPE není v elementu \<mets:mdWrap\> uveden.                                  | 33               |
| Atribut OTHERMDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "TP".  | chyba     | 432060    | Atribut OTHERMDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "TP".  | 33               |

19.3.3Kontrola atributu MDTYPE, zda je jeho hodnota "OTHER"

| Výsledek                                                                                  | stav      | kód stavu | vypsané hlášení                                                                           | následující krok |
|-------------------------------------------------------------------------------------------|-----------|-----------|-------------------------------------------------------------------------------------------|------------------|
| Atribut MDTYPE je v elementu \<mets:mdWrap\> uveden a jeho hodna je "OTHER".              | v pořádku |           |                                                                                           | 18.3.4           |
| Atribut MDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "OTHER". | chyba     | 432080    | Atribut MDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "OTHER". | 33               |

19.3.4Kontrola atributu MIMETYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "text/xml"

| Výsledek                                                                                       | stav      | kód stavu | vypsané hlášení                                                                                | následující krok |
|------------------------------------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------------------|------------------|
| Atribut MIMETYPE je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "text/xml".            | v pořádku |           |                                                                                                | 18.4             |
| Atribut MIMETYPE není v elementu \<mets:mdWrap\> uveden.                                       | chyba     | 432090    | Atribut MIMETYPE není v elementu \<mets:mdWrap\> uveden.                                       | 33               |
| Atribut MIMETYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "text/xml". | chyba     | 432100    | Atribut MIMETYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "text/xml". | 33               |

**19.4Kontrola, zda je obsažen transakční protokol**

| Výsledek                                                                                                                                                         | stav      | kód stavu | vypsané hlášení                                                                                                                 | následující krok |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|---------------------------------------------------------------------------------------------------------------------------------|------------------|
| Element \<mets:digiprovMD\> obsahuje v hierarchii dětských elementů \<mets:mdWrap\>, \<mets:xmlData\> právě jeden dětský element \<tp:TransakcniLogObjektu\>.    | v pořádku |           |                                                                                                                                 | 19               |
| Element \<mets:digiprovMD\> neobsahuje v hierarchii dětských elementů \<mets:mdWrap\>, \<mets:xmlData\> právě jeden dětský element \<tp:TransakcniLogObjektu\>.  | chyba     | 432110    | Element \<tp:TransakcniLogObjektu\> není v hierarchii dětských elementů \<mets:mdWrap\>, \<mets:xmlData\> obsažen právě jednou. | 33               |

**20Kontrola, zda se v \<mets:mets\> vyskytuje element \<mets:fileSec\>**

| výsledek                                                                                                                                                 | stav      | kód stavu | vypsané hlášení                                    | následující krok |
|----------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|----------------------------------------------------|------------------|
| V \<mets:mets\> je uveden \<mets:fileSec\>                                                                                                               | v pořádku |           |                                                    | 19.1             |
| V \<mets:mets\> není uveden \<mets:fileSec\> a jedná se o kontrolu pro skartační řízení                                                                  | v pořádku |           |                                                    | 20               |
| V \<mets:mets\> není uveden \<mets:fileSec\> a jedná se o kontrolu pro předání do archivu a SIP neobsahuje digitální dokument ani \<nsesss:Komponenta\>. | v pořádku |           |                                                    | 20               |
| V \<mets:mets\> není uveden \<mets:fileSec\> a jedná se o kontrolu pro předání do archivu a SIP obsahuje digitální dokument.                             | chyba     | 441000    | Element \<mets:mets\> neobsahuje \<mets:fileSec\>. | 33               |
| V \<mets:mets\> není uveden \<mets:fileSec\> a jedná se o kontrolu pro předání do archivu, SIP obsahuje analogový dokument a \<nsesss:Komponenta\>.      | chyba     | 441005    | Element \<mets:mets\> neobsahuje \<mets:fileSec\>. | 33               |

**20.1Kontrola, zda element \<mets:fileGrp\> obsahuje alespoň jeden element \<mets:file\>**

| Výsledek                                                                              | stav      | kód stavu | vypsané hlášení | následující krok |
|---------------------------------------------------------------------------------------|-----------|-----------|-----------------|------------------|
| Element \<mets:fileGrp\> obsahuje element \<mets:file\>.                              | v pořádku |           |                 | 19.1.1           |
| Element \<mets:fileGrp\> musí obsahovat alespoň jeden dceřiný element \<mets:file\>.  | chyba     | 441010    |                 | 33               |

20.1.1Kontrola atributu ID elementu \<mets:file\>

| výsledek                                                                                                                          | stav      | kód stavu | vypsané hlášení                                                                              | následující krok |
|-----------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|----------------------------------------------------------------------------------------------|------------------|
| Atribut ID je v elementu \<mets:file\> uveden a jeho hodnota odpovídá hodnotě atributu FILEID v elementu \<mets:fptr\>.           | v pořádku |           |                                                                                              | 19.1.2           |
| Atribut ID je v elementu \<mets:file\> uveden a jeho hodnota neodpovídá žádné hodnotě atributu FILEID v elementech\<mets:fptr\>.  | chyba     | 441015    | Atribut ID elementu \<mets:file\> neodpovídá žádnému atributu FILEID elementů \<mets:fptr\>. | 33               |

20.1.2Kontrola atributu DMDID elementu \<mets:file\>

Hodnotě atributu DMDID právě jednoho elementu \<mets:file\> musí odpovídat hodnota atributu ID právě jednoho elementu \<nsesss:Komponenta\>.

| výsledek                                                                                                                           | stav      | kód stavu | vypsané hlášení                                                                                                          | následující krok |
|------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|--------------------------------------------------------------------------------------------------------------------------|------------------|
| Atribut DMDID je v elementu \<mets:file\> uveden a jeho hodnota odpovídá hodnotě atributu ID v elementu \<nsesss:Komponenta\>.     | v pořádku |           |                                                                                                                          | 19.1.3           |
| Atribut DMDID je v elementu \<mets:file\> uveden a jeho hodnota neodpovídá hodnotě atributu ID v elementech\<nsesss:Komponenta\>.  | chyba     | 441050    | Atribut DMDID elementu \<mets:file\> neodpovídá žádnému z atributu ID elementů \<nsesss:Komponenta\>.                    | 33               |
| Atribut DMDID několika elementů \<mets:file\> je rovno stejné hodnotě ID \<nsesss:Komponenta\>.                                    | chyba     | 441055    | Atributy DMDID = ... několika elementů \<mets:file\> jsou rovny hodnotě ID = ... jediného elementu \<nsesss:Komponenta\> | 33               |
| Atribut DMDID není v elementu \<mets:file\> uveden nebo je prázdný.                                                                | chyba     | 441040    | Atribut DMDID není v elementu \<mets:file\> uveden nebo je prázdný.                                                      | 33               |

20.1.3Kontrola atributu MIMETYPE elementu \<mets:file\>

Použitý mimetype musí být registrován IANA (http://www.iana.org/assignments/media-types/media-types.xhtml), obsažen ve formátovém registru PRONOM (<https://www.nationalarchives.gov.uk/PRONOM/Default.aspx>) nebo uveden v následujícím výčtu: application/dbase, application/x-shockwave-flash, application/vnd.etsi.asic-e+zip, application/vnd.etsi.asic-s+zip, application/vnd.ms-outlook, audio/x-wav, message/rfc822, video/mpeg, video/x-msvideo.

| výsledek                                                                                          | stav      | kód stavu | vypsané hlášení                                                                                                                                                                                                                | následující krok |
|---------------------------------------------------------------------------------------------------|-----------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Atribut MIMETYPE je v elementu \<mets:file\> uveden a jeho hodnota odpovídá povoleným hodnotám.   | v pořádku |           |                                                                                                                                                                                                                                | 19.1.4           |
| Atribut MIMETYPE je v elementu \<mets:file\> uveden a jeho hodnota neodpovídá povoleným hodnotám  | chyba     | 441030    | Atribut MIMETYPE elementu \<mets:file\> neodpovídá žádnému ze záznamů v registru IANA (http://www.iana.org/assignments/media-types/media-types.xhtml) nebo PRONOM (<https://www.nationalarchives.gov.uk/PRONOM/Default.aspx>). | 33               |
| Atribut MIMETYPE není v elementu \<mets:file\> uveden.                                            | chyba     | 441020    | Atribut MIMETYPE není v elementu \<mets:file\> uveden.                                                                                                                                                                         | 33               |

20.1.4Kontrola atributu CHECKSUMTYPE elementu \<mets:file\>

Povoleny jsou pouze hodnoty SHA-256 a SHA-512.

| výsledek                                                                                                       | stav      | kód stavu | vypsané hlášení                                                                                                 | následující krok |
|----------------------------------------------------------------------------------------------------------------|-----------|-----------|-----------------------------------------------------------------------------------------------------------------|------------------|
| Atribut CHECKSUMTYPE je v elementu \<mets:file\> uveden a jeho hodnota je SHA-256 nebo SHA-512.                | v pořádku |           |                                                                                                                 | 19.1.5           |
| Atribut CHECKSUMTYPE je v elementu \<mets:file\> uveden a jeho hodnota neodpovídá hodnotě SHA-256 nebo SHA-512 | chyba     | 441070    | Atribut CHECKSUMTYPE je v elementu \<mets:file\> uveden a jeho hodnota neodpovídá hodnotě SHA-256 nebo SHA-512. | 33               |
| Atribut CHECKSUMTYPE není v elementu \<mets:file\> uveden.                                                     | chyba     | 441060    | Atribut CHECKSUMTYPE není v elementu \<mets:file\> uveden.                                                      | 33               |

20.1.5Kontrola atributu CHECKSUM elementu \<mets:file\>

| výsledek                                               | stav      | kód stavu | vypsané hlášení                                        | následující krok |
|--------------------------------------------------------|-----------|-----------|--------------------------------------------------------|------------------|
| Atribut CHECKSUM je v elementu \<mets:file\> uveden    | v pořádku |           |                                                        | 19.1.6           |
| Atribut CHECKSUM není v elementu \<mets:file\> uveden. | chyba     | 441080    | Atribut CHECKSUM není v elementu \<mets:file\> uveden. | 33               |

20.1.6Kontrola atributu SIZE elementu \<mets:file\>

| výsledek                                           | stav      | kód stavu | vypsané hlášení                                    | následující krok |
|----------------------------------------------------|-----------|-----------|----------------------------------------------------|------------------|
| Atribut SIZE je v elementu \<mets:file\> uveden    | v pořádku |           |                                                    | 19.1.7           |
| Atribut SIZE není v elementu \<mets:file\> uveden. | chyba     | 441100    | Atribut SIZE není v elementu \<mets:file\> uveden. | 33               |

20.1.7Kontrola atributu CREATED elementu \<mets:file\>

| výsledek                                              | stav      | kód stavu | vypsané hlášení                                       | následující krok |
|-------------------------------------------------------|-----------|-----------|-------------------------------------------------------|------------------|
| Atribut CREATED je v elementu \<mets:file\> uveden    | v pořádku |           |                                                       | 19.2             |
| Atribut CREATED není v elementu \<mets:file\> uveden. | chyba     | 441120    | Atribut CREATED není v elementu \<mets:file\> uveden. | 33               |

**20.2Kontrola, zda element \<mets:file\> obsahuje právě jeden dceřinný element \<mets:FLocat\>**

Element \<mets:file\> musí obsahovat právě jeden dceřinný element a tím musí být \<mets:FLocat\>.

| výsledek                                                                    | stav      | kód stavu | vypsané hlášení                                                             | následující krok |
|-----------------------------------------------------------------------------|-----------|-----------|-----------------------------------------------------------------------------|------------------|
| Element \<mets:file\> obsahuje právě jeden element \<mets:FLocat\>          | v pořádku |           |                                                                             | 19.2.1           |
| Element \<mets:file\> obsahuje více než jeden jeden element \<mets:FLocat\> | chyba     | 442010    | Element \<mets:file\> obsahuje více než jeden jeden element \<mets:FLocat\> | 33               |
| Element \<mets:file\> neobsahuje element \<mets:FLocat\>                    | chyba     | 442030    | Element \<mets:file\> neobsahuje element \<mets:FLocat\>                    | 33               |

20.2.1Kontrola atributu xlink:type

| výsledek                                             | stav      | kód stavu | vypsané hlášení                                         | následující krok |
|------------------------------------------------------|-----------|-----------|---------------------------------------------------------|------------------|
| Atribut xlink:type je uveden a má hodnotu „simple“   | v pořádku |           |                                                         | 19.2.2           |
| Atribut xlink:type je uveden a nemá hodnotu „simple“ | chyba     | 443030    | Atribut xlink:type je uveden, ale nemá hodnotu „simple“ | 33               |
| Atribut xlink:type není uveden.                      | chyba     | 443020    | Atribut xlink:type není uveden.                         | 33               |

20.2.2Kontrola atributu xlink:href

Ověřuje se, zda je atribut uveden, zda obsahuje hodnotu a zda neobsahuje znaky "[" a "]"

| výsledek                                                          | stav      | kód stavu | vypsané hlášení                                                                                                                  | následující krok |
|-------------------------------------------------------------------|-----------|-----------|----------------------------------------------------------------------------------------------------------------------------------|------------------|
| Atribut xlink:href je uveden                                      | v pořádku |           |                                                                                                                                  | 19.2.3           |
| Atribut xlink:href je uveden a je prázdný                         | chyba     | 443050    | Atribut xlink:href je uveden, ale je prázdný                                                                                     | 33               |
| Atribut xlink:href není uveden.                                   | chyba     | 443040    | Atribut xlink:href není uveden.                                                                                                  | 33               |
| Atribut xlink:href obsahuje nevhodné znaky *znak* (například "[") | chyba     | 443055    | Atribut xlink:href obsahuje nevhodné znaky *znak* (například "["). Je třeba je nahradit "procentuálním" zápisem (např. [ = %5B ) | 33               |

20.2.3Kontrola atributu LOCTYPE

| výsledek                                       | stav      | kód stavu | vypsané hlášení                                   | následující krok |
|------------------------------------------------|-----------|-----------|---------------------------------------------------|------------------|
| Atribut LOCTYPE je uveden a má hodnotu „URL“   | v pořádku |           |                                                   | 19.3             |
| Atribut LOCTYPE je uveden a nemá hodnotu „URL“ | chyba     | 443010    | Atribut LOCTYPE je uveden, ale nemá hodnotu “URL“ | 33               |

**20.3Kontrola, zda soubor uvedený v atributu xlink:href elementu FLocat existuje**

| výsledek          | stav      | kód stavu | vypsané hlášení                                                   | následující krok |
|-------------------|-----------|-----------|-------------------------------------------------------------------|------------------|
| Soubor existuje   | v pořádku |           |                                                                   | 19.4             |
| Soubor neexistuje | chyba     | 443060    | Soubor … uvedený v atributu xlink:href elementu FLocat neexistuje | 33               |

**20.4Kontrola, zda je na soubor v adresáři komponenty odkazováno v atributu xlink:href některého z elementů \<mets:FLocat\>**

| výsledek                   | stav      | kód stavu | vypsané hlášení                                                                          | následující krok |
|----------------------------|-----------|-----------|------------------------------------------------------------------------------------------|------------------|
| Na soubor je odkazováno    | v pořádku |           |                                                                                          | 19.5             |
| Na soubor neexistuje odkaz | chyba     | 443070    | Na soubor … v adresáři komponenty není odkazováno z atributu xlink:href elementu FLocat. | 33               |

**20.5Ověření kontrolních součtů souborů**

Kontrolní součet uvedený v atributu CHECKSUM se porovná s kontrolním součtem spočítaným metodou uvedenou v atributu CHECKSUMTYPE.

| výsledek                     | stav      | kód stavu | vypsané hlášení              | následující krok |
|------------------------------|-----------|-----------|------------------------------|------------------|
| Kontrolní součty souhlasí.   | v pořádku |           |                              | 19.6             |
| Kontrolní součty nesouhlasí. | chyba     | 444020    | Kontrolní součty nesouhlasí. | 33               |

**20.6Ověření, zda je velikost souboru shodná s hodnotou v atributu SIZE**

| výsledek                  | stav      | kód stavu | vypsané hlášení                                                                      | následující krok |
|---------------------------|-----------|-----------|--------------------------------------------------------------------------------------|------------------|
| Velikost souboru souhlasí | v pořádku |           |                                                                                      | 19.7             |
| Velikost souboru se liší. | chyba     | 444010    | Velikost souboru … v adresáři komponenty neodpovídá hodnotě uvedené v atributu SIZE. | 33               |

**20.7Ověření, zda formát souboru odpovídá mimetype**

Pomocí DROID se ověří, zda formát souboru odpovídá mimetype uvedené v atributu MIMETYPE.

| výsledek                  | stav      | kód stavu | vypsané hlášení                                                                          | následující krok |
|---------------------------|-----------|-----------|------------------------------------------------------------------------------------------|------------------|
| Mimetype souboru souhlasí | v pořádku |           |                                                                                          | 20               |
| Mimetype souboru se liší. | chyba     | 444030    | Mimetype souboru … v adresáři komponenty neodpovídá hodnotě uvedené v atributu MIMETYPE. | 33               |

**21Kontrola, zda element \<mets:mets\> obsahuje právě jeden dceřiný element \<mets:structMap\>**

| výsledek                                                                          | stav      | kód stavu | vypsané hlášení                                                                   | následující krok |
|-----------------------------------------------------------------------------------|-----------|-----------|-----------------------------------------------------------------------------------|------------------|
| Element \<mets:mets\> obsahuje právě jeden dceřiný element \<mets:structMap\>.    | v pořádku |           |                                                                                   | 20.1             |
| Element \<mets:mets\> obsahuje více než jeden dceřiný element \<mets:structMap\>. | chyba     | 451010    | Element \<mets:mets\> obsahuje více než jeden dceřiný element \<mets:structMap\>. | 33               |

**21.1Kontrola, zda je v elementu \<mets:div\> obsažen atribut DMDID**

Element \<mets:div\> musí obsahovat atribut DMDID. Hodnota DMDID musí odkazovat na existující element v části \<mets:dmdSec\> s atributem ID.

| výsledek                                                                                             | stav      | kód stavu | vypsané hlášení                                                                                        | následující krok |
|------------------------------------------------------------------------------------------------------|-----------|-----------|--------------------------------------------------------------------------------------------------------|------------------|
| V elementu \<mets:div\> je obsažen atribut DMDID                                                     | v pořádku |           |                                                                                                        | 20.2             |
| Hodnota atributu DMDID elementu \<mets:div\> není rovna ID nějakého objektu v části \<mets:dmdSec\>. | chyba     | 451015    | Hodnota atribut DMDID elementu \<mets:div\> není rovna ID nějakého objektu v části \<mets:dmdSec\>.    | 33               |
| Atribut DMDID několika elementů \<mets:div\> je rovno stejné hodnotě ID objektu v části \<dmdSec\>.  | chyba     | 451030    | Atributy DMDID několika elementů \<mets:div\> jsou rovny stejné hodnotě ID objektu v části \<dmdSec\>. | 33               |
| Element \<mets:div\> neobsahuje atribut DMDID.                                                       | chyba     | 451020    | Element \<mets:div\> neobsahuje atribut DMDID.                                                         | 33               |

**21.2Kontrola, zda je v elementu \<mets:div\> obsažen atribut ADMID a jeho hodnoty**

Kontrola, zda ID uvedené v ADMID odpovídá ID některému z elementů amdSec.

| výsledek                                                                                 | stav      | kód stavu | vypsané hlášení                                                                    | následující krok |
|------------------------------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------|------------------|
| V elementu \<mets:div\> je obsažen atribut ADMID odpovídající ID amdSecu                 | v pořádku |           |                                                                                    | 20.3             |
| V elementu \<mets:div\> je obsažen atribut ADMID, ale jeho hodnota neodpovídá ID amdSecu | chyba     | 451050    | ADMID elementu elementDIV neodkazuje na amdSec.                                    | 33               |
| ADMID několika elementů \<mets:div\> je rovno stejné hodnotě ID amdSecu                  | chyba     | 451055    | Atributy ADMID několika elementů \<mets:div\> jsou rovny stejné hodnotě ID amdSecu | 33               |
| Element \<mets:div\> neobsahuje atribut ADMID.                                           | chyba     | 451040    | Element \<mets:div\> neobsahuje atribut ADMID.                                     | 33               |

**21.3Kontrola, zda je v elementu \<mets:div\> obsažen atribut Type a obsahuje přípustnou hodnotu "spisový plán", "věcná skupina", "typový spis", "součást", "dil", "spis", "dokument", "komponenta"**

Kontrola přípustných hodnot bude case sensitive. Všechny hodnoty musí být malými písmeny.

Hodnota atributu TYPE musí odpovídat typu objektu v \<mets:dmdSec\>, na který odkazuje atribut DMDID. Např. TYPE „spisový plán“ musí odpovídat element \<nsesss:SpisovyPlan\>.

| výsledek                                                                                                                                                                                              | stav      | kód stavu | vypsané hlášení                                                                                                                                                                                       | následující krok |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Kontroly proběhly bez chyb.                                                                                                                                                                           | v pořádku |           |                                                                                                                                                                                                       | 20.4             |
| Element \<mets:div\> neobsahuje atribut TYPE.                                                                                                                                                         | chyba     | 451060    | Element \<mets:div\> neobsahuje atribut TYPE.                                                                                                                                                         | 33               |
| Element \<mets:div\> neobsahuje přípustnou hodnotu "spisový plán", "věcná skupina", "typový spis", "součást", "díl"", "spis", "dokument", "komponenta". Hodnotou atributu TYPE je ...                 | chyba     | 451070    | Element \<mets:div\> neobsahuje přípustnou hodnotu atributu TYPE ("spisový plán", "věcná skupina", "typový spis", "součást", "díl"", "spis", "dokument", "komponenta"). Hodnotou atributu TYPE je ... | 33               |
| Element \<mets:div\> obsahuje přípustnou hodnotu "spisový plán", "věcná skupina", "typový spis", "součást", "díl"", "spis", "dokument", "komponenta", ale tato není zapsána výhradně malými písmeny.  | chyba     | 451075    | Hodnotu atributu Type elementu \<mets:div\> je třeba uvádět malými písmeny,                                                                                                                           | 33               |
| Hodnota atributu TYPE neodpovídá typu objektu v \<mets:dmdSec\>, na který je odkazováno.                                                                                                              | chyba     | 451085    | Hodnota atributu TYPE neodpovídá typu objektu v \<mets:dmdSec\>, na který je odkazováno. Hodnota atributu TYPE je …, ale objekt je ...                                                                | 33               |

**21.4Kontrola, zda se ve structMap vyskytuje element \<mets:fprt\>**

| výsledek                             | stav      | kód stavu | vypsané hlášení | následující krok |
|--------------------------------------|-----------|-----------|-----------------|------------------|
| Vyskytuje se element \<mets:fptr\>   | v pořádku |           |                 | 20.5             |
| Nevyskytuje se element \<mets:fptr\> | v pořádku |           |                 | 21               |

**21.5Kontrola, zda mateřskou entitou elementu \<mets:fprt\> je element \<mets:div\> s atributem Type=“komponenta“**

| výsledek                                                                                         | stav      | kód stavu | vypsané hlášení                                                                                      | následující krok |
|--------------------------------------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------------------------|------------------|
| Mateřskou entitou elementu \<mets:fprt\> je element \<mets:div\> s atributem Type=“komponenta“   | v pořádku |           |                                                                                                      | 20.6             |
| Mateřskou entitou elementu \<mets:fprt\> není element \<mets:div\> s atributem Type=“komponenta“ | chyba     | 451090    | Mateřskou entitou elementu \<mets:fprt\> musí být element \<mets:div\> s atributem Type=“komponenta“ | 33               |

**21.6Kontrola atributu FILEID v elementu \<mets:fptr\>**

| výsledek                                                                                                         | stav      | kód stavu | vypsané hlášení                                                                               | následující krok |
|------------------------------------------------------------------------------------------------------------------|-----------|-----------|-----------------------------------------------------------------------------------------------|------------------|
| Element \<mets:fptr\> obsahuje atribut FILEID odkazující na existující ID elementu \<mets:file\>                 | v pořádku |           |                                                                                               | 21               |
| Element \<mets:fptr\> obsahuje atribut FILEID, který neodkazuje na existující ID elementu \<mets:file\>          | chyba     | 451100    | Atribut FILEID elementu \<mets:fptr\> odkazuje na neexistujíc element \<mets:file\>           | 33               |
| Více než jeden element \<mets:fptr\> obsahuje atribut FILEID, který odkazuje na stejné ID elementu \<mets:file\> | chyba     | 451110    | Atributy FILEID několika elementů \<mets:fptr\> jsou rovny ID jediného elementu \<mets:file\> | 33               |
| Element \<mets:fptr\> neobsahuje atribut FILEID.                                                                 | chyba     | 451080    | Element \<mets:fptr\> neobsahuje atribut FILEID.                                              | 33               |

**22Kontrola, zda zanoření elementů v sekci \<mets:structMap\> odpovídá NS. Spisový plán má více věcných skupin. Věcné skupiny maj spisy nebo typové spisy nebo dokumenty. Typové spisy mají díly. Spisy a díly mají dokumenty. Dokumenty mají bin. komponenty**

| výsledek                                                                                                                                                            | stav      | kód stavu | vypsané hlášení                                                                                                                                                     | následující krok |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Zanoření elementů \<mets:div\> dle atributu TYPE a elementů \<mets:fptr\> v sekci \<mets:structMap\> odpovídá Národnímu standardu.                                  | v pořádku |           |                                                                                                                                                                     | 22               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:structMap\> není rovna "spisový plán".                                                        | chyba     | 452010    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:structMap\> není rovna "spisový plán".                                                        | 33               |
| Element \<mets:div\> s atributem TYPE="spisový plán" neobsahuje žádný dceřiný element.                                                                              | chyba     | 452020    | Element \<mets:div\> s atributem TYPE="spisový plán" neobsahuje žádný dceřiný element.                                                                              | 33               |
| Element \<mets:div\> s atributem TYPE="spisový plán" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                         | chyba     | 452030    | Element \<mets:div\> s atributem TYPE="spisový plán" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                         | 33               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="spisový plán"\> není rovna "věcná skupina".                                         | chyba     | 452040    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="spisový plán"\> není rovna "věcná skupina".                                         | 33               |
| Element \<mets:div\> s atributem TYPE="věcná skupina" neobsahuje žádný dceřiný element.                                                                             | chyba     | 452050    | Element \<mets:div\> s atributem TYPE="věcná skupina" neobsahuje žádný dceřiný element.                                                                             | 33               |
| Element \<mets:div\> s atributem TYPE="věcná skupina" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                        | chyba     | 452060    | Element \<mets:div\> s atributem TYPE="věcná skupina" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                        | 33               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="věcná skupina"\> není rovna "věcná skupina", "typový spis", "spis" nebo "dokument". | chyba     | 452070    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="věcná skupina"\> není rovna "věcná skupina", "typový spis", "spis" nebo "dokument". | 33               |
| Element \<mets:div\> s atributem TYPE="spis" neobsahuje žádný dceřiný element.                                                                                      | chyba     | 452080    | Element \<mets:div\> s atributem TYPE="spis" neobsahuje žádný dceřiný element.                                                                                      | 33               |
| Element \<mets:div\> s atributem TYPE="spis" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                                 | chyba     | 452090    | Element \<mets:div\> s atributem TYPE="spis" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                                 | 33               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="spis"\> není rovna "dokument".                                                      | chyba     | 452100    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="spis"\> není rovna "dokument".                                                      | 33               |
| Element \<mets:div\> s atributem TYPE="typový spis" neobsahuje žádný dceřiný element.                                                                               | chyba     | 452110    | Element \<mets:div\> s atributem TYPE="typový spis" neobsahuje žádný dceřiný element.                                                                               | 33               |
| Element \<mets:div\> s atributem TYPE="typový spis" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                          | chyba     | 452120    | Element \<mets:div\> s atributem TYPE="typový spis" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                          | 33               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="typový spis"\> není rovna "součást".                                                | chyba     | 452130    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="typový spis"\> není rovna "součást".                                                | 33               |
| Element \<mets:div\> s atributem TYPE="součást" neobsahuje žádný dceřiný element.                                                                                   | chyba     | 452140    | Element \<mets:div\> s atributem TYPE="součást" neobsahuje žádný dceřiný element.                                                                                   | 33               |
| Element \<mets:div\> s atributem TYPE="součást" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                              | chyba     | 452150    | Element \<mets:div\> s atributem TYPE="součást" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                              | 33               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="součást"\> není rovna "díl".                                                        | chyba     | 452160    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="součást"\> není rovna "díl".                                                        | 33               |
| Element \<mets:div\> s atributem TYPE="díl" neobsahuje žádný dceřiný element.                                                                                       | chyba     | 452170    | Element \<mets:div\> s atributem TYPE="díl" neobsahuje žádný dceřiný element.                                                                                       | 33               |
| Element \<mets:div\> s atributem TYPE="díl" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                                  | chyba     | 452180    | Element \<mets:div\> s atributem TYPE="díl" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                                  | 33               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="díl"\> není rovna "dokument".                                                       | chyba     | 452190    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="díl"\> není rovna "dokument".                                                       | 33               |
| Element \<mets:div\> s atributem TYPE="dokument" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                             | chyba     | 452200    | Element \<mets:div\> s atributem TYPE="dokument" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                             | 33               |
| Element \<mets:div TYPE="dokument"\> obsahuje element \<mets:fptr\>.                                                                                                | chyba     | 452210    | Element \<mets:div TYPE="dokument"\> obsahuje element \<mets:fptr\>.                                                                                                | 33               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="dokument"\> není rovna "komponenta".                                                | chyba     | 452220    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="dokument"\> není rovna "komponenta".                                                | 33               |
| Element \<mets:div\> s atributem TYPE="komponenta" obsahuje dceřiný element jiného typu než \<mets:fptr\>.                                                          | chyba     | 452230    | Element \<mets:div\> s atributem TYPE="komponenta" obsahuje dceřiný element jiného typu než \<mets:fptr\>.                                                          | 33               |

**23Kontrola, zda element \<nsesss:Dokument\>, jehož předkem je element \<nsesss:Spis\> nebo \<nsesss:Dil\> neobsahuje v sekci \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\>**

| výsledek                                                                                                                                                                                                                   | stav      | kód stavu | vypsané hlášení                                                                                                                                                                                                            | následující krok |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Element \<nsesss:Dokument\>, jehož předkem je element \<nsesss:Spis\> nebo \<nsesss:Dil\> neobsahuje v sekci \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\>.                                                         | v pořádku |           |                                                                                                                                                                                                                            | 23               |
| Element \<nsesss:Dokument\>, jehož předkem je element \<nsesss:Spis\> nebo \<nsesss:Dil\>, obsahuje v sekci \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\>. Hodnota atributu ID elementu \<nsesss:Dokument\> je ...  | chyba     | 453010    | Element \<nsesss:Dokument\>, jehož předkem je element \<nsesss:Spis\> nebo \<nsesss:Dil\>, obsahuje v sekci \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\>. Hodnota atributu ID elementu \<nsesss:Dokument\> je ...  | 33               |

**24Porovnání zda část spisového plánu od entity spisový plán po entitu dokument uvedená v sekci \<mets:structMap\> se shoduje s částí spisového plánu uvedeného ve jmenném prostoru nsesss v sekci \<mets:dmdSec\>**

| *výsledek*                                                                                                                                                                                                                                                                                                  | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                                                                                                                                                                                                           | *následující krok* |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Část spisového plánu od entity spisový plán po entitu dokument uvedená v sekci \<mets:structMap\> se shoduje s částí spisového plánu uvedeného ve jmenném prostoru nsesss v sekci \<mets:dmdSec\>.                                                                                                          | v pořádku |             |                                                                                                                                                                                                                                                                                                             | 24                 |
| Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v části dmdSec není, element \<mets:div\> s atributy TYPE=... a DMDID=.… v části structMap je                                                                                                                                              | chyba     | 454010      | Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v části dmdSec není, element \<mets:div\> s atributy TYPE=... a DMDID=.… v části structMap je                                                                                                                                              | 33                 |
| Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v části dmdSec je, element \<mets:div\> s atributy TYPE=... a DMDID=.… v části structMap není.                                                                                                                                             | chyba     | 454020      | Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v části dmdSec je, element \<mets:div\> s atributy TYPE=... a DMDID=.… v části structMap není.                                                                                                                                             | 33                 |
| Nesoulad mezi dmdSec a structMap. element \<nsesss:...\> s atributem ID=... s podřízeným element em \<nsesss:...\> s atributem ID=... v části dmdSec není, element \<mets:div\> s atributy TYPE=... a DMDID=... s podřízeným element em \<mets:div\> s atributy TYPE=... a DMDID=... v části structMap je.  | chyba     | 454030      | Nesoulad mezi dmdSec a structMap. Element \<nsesss:...\> s atributem ID=... s podřízeným element em \<nsesss:...\> s atributem ID=... v části dmdSec není, element \<mets:div\> s atributy TYPE=... a DMDID=... s podřízeným element em \<mets:div\> s atributy TYPE=... a DMDID=... v části structMap je.  | 33                 |
| Nesoulad mezi dmdSec a structMap. element \<nsesss:...\> s atributem ID=... s podřízeným elementem \<nsesss:...\> s atributem ID=... v části dmdSec je, element \<mets:div\> s atributy TYPE=... a DMDID=... s podřízeným elementem \<mets:div\> s atributy TYPE=... a DMDID=... v části structMap není.    | chyba     | 454040      | Nesoulad mezi dmdSec a structMap. Element \<nsesss:...\> s atributem ID=... s podřízeným elementem \<nsesss:...\> s atributem ID=... v části dmdSec je, element \<mets:div\> s atributy TYPE=... a DMDID=... s podřízeným elementem \<mets:div\> s atributy TYPE=... a DMDID=... v části structMap není.    | 33                 |

**25Vyřazeno**

**26Kontrola, zda přiložený soubor uvedený v sekci \<mets:file\> patří do stejné nsesss:Komponenta jako jeho obraz uveden ve strukturální mapě v tagu \<mets:div\>**

Test se provádí jen v případě, kdy je přítomna sekce \<mets:fileSec\>.

| výsledek                                                                                                                                              | stav      | kód stavu | vypsané hlášení                                                                                                                                                                    | následující krok |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Přiložený soubor uvedený v sekci \<mets:file\> patří do stejného nsesss:Komponenta jako její obraz uvedený ve strukturální mapě v tagu \<mets:div\>   | v pořádku |           |                                                                                                                                                                                    | 26               |
| Přiložený soubor uvedený v sekci \<mets:file\> nepatří do stejného nsesss:Komponenta jako její obraz uvedený ve strukturální mapě v tagu \<mets:div\> | chyba     | 455050    | Atribut ID elementu \<mets:file\> je ...fptrKomponenta uvedená v sekci \<mets:file\> nepatří do stejného dokumentu jako její obraz uvedený ve strukturální mapě v elementu \<mets: | 33               |

**27Testy obsahu**

Kapitola obsahuje testy faktického vyplnění některých elementů. Kompletní testování může skončit dvěma výsledky a zahajuje se testem 26.1 Kontrola duplicity identifikátorů (včetně zdroje).

| *výsledek*                       | *stav*    | *kód stavu* | *vypsané hlášení*                        | *následující krok* |
|----------------------------------|-----------|-------------|------------------------------------------|--------------------|
| Kontroly proběhly bez chyb       | v pořádku |             |                                          | 27                 |
| Při kontrole byly nalezeny chyby | chyba     |             | Při kontrole obsahu byly nalezeny chyby. | 33                 |

**27.1Kontrola duplicity identifikátorů (včetně zdroje)**

V SIPu se nesmí vyskytovat dvě entity, které mají stejný identifikátor pocházející ze stejného zdroje, ale rozdílný obsah. Dle přílohy č.2 NSeSSS má být \<nsesss:Identifikátor\> jedinečný v celém systému spisové služby a v rámci jednoho spisového plánu. Dvě entity se stejným identifikátorem ze stejného zdroje a rozdílným obsahem tedy nemohou existovat. Tato kontrola se netýká elementů typu \<nsesss:tOdkaz\>: OdkazVstup, OdkazPuvodniKomponenta, OdkazPuvodniDokument, OdkazVystup, OdkazVytah, OdkazZtvarneni, OdkazVyrizujiciDokument, OdkazVyrizovanyDokument, KrizovyOdkaz

| *výsledek*                                                                | *stav*    | *kód stavu* | *vypsané hlášení*                                                                             | *následující krok* |
|---------------------------------------------------------------------------|-----------|-------------|-----------------------------------------------------------------------------------------------|--------------------|
| Nevyskytují se duplicitní identifikátory                                  | v pořádku |             |                                                                                               | 26.2               |
| Nejméně dvě entity mají shodný identifikátor a zdroj, ale rozdílný obsah. | chyba     | 471010      | Nejméně dvě entity mají shodný identifikátor a zdroj (nsesss:Identifikator) a rozdílný obsah. | 33                 |

**27.2Kontrola vyplnění identifikátorů**

Každá entita ve spisové službě musí mít jedinečný identifikátor.

| *výsledek*                                                 | *stav*    | *kód stavu* | *vypsané hlášení*                                            | *následující krok* |
|------------------------------------------------------------|-----------|-------------|--------------------------------------------------------------|--------------------|
| Všechny elementy \<nsesss:Identifikator\> mají hodnotu.    | v pořádku |             |                                                              | 26.3               |
| Alespoň jeden element \<nsesss:Identifikator\> je prázdný. | chyba     | 471020      | Nejméně jeden element \<nsesss:Identifikator\> nemá hodnotu. | 33                 |

**27.3Kontrola vyplnění zdroje u \<nsesss:Identifikator\>**

U každého identifikátoru by měl být vyplněn zdroj.

| *výsledek*                                                                                | *stav*     | *kód stavu* | *vypsané hlášení*                                                 | *následující krok* |
|-------------------------------------------------------------------------------------------|------------|-------------|-------------------------------------------------------------------|--------------------|
| Všechny elementy \<nsesss:Identifikator\> mají neprázdný atribut zdroj.                   | v pořádku  |             |                                                                   | 26.4               |
| Alespoň jeden element \<nsesss:Identifikator\> postrádá atribut zdroj nebo ho má prázdný. | upozornění | 471030      | Nejméně jeden element \<nsesss:Identifikator\> nemá uveden zdroj. |                    |

**27.4**

**27.5Kontrola vyplnění evidenčního čísla spisu a dokumentu.**

Evidenční číslo může být vynecháno pro spisy uzavřené před 1. 8. 2012. (Příloha 2 NSESSS2023)

| *výsledek*                                                  | *stav*    | *kód stavu* | *vypsané hlášen* | *následující krok* |
|-------------------------------------------------------------|-----------|-------------|------------------|--------------------|
| Element \<nsesss: EvidencniCislo\> je vyplněn               | v pořádku |             |                  | 26.5               |
| Element \<nsesss: EvidencniCislo\> je přítomen a je prázdný | chyba     |             |                  |                    |
| Element \<nsesss: EvidencniCislo\> není přítomen            | chyba     |             |                  |                    |

**27.6Kontrola vyplnění pořadového čísla dokumentu, pod nímž je evidován v elektronickém systému spisové služby**

(Vyhláška 259/2012 Sb., § 10 odst. 1 písm. a) Prvek je nepovinný pro dokumenty evidované v samostatné evidenci dokumentů, která pořadová čísla nepoužívá (Příloha 2 NSESSS2023.

| *výsledek* | *stav* | *kód stavu* | *vypsané hlášení* | *následující krok* |
|------------|--------|-------------|-------------------|--------------------|
|            |        |             |                   | 26.6               |
|            |        |             |                   |                    |
|            |        |             |                   |                    |

**27.7Kontrola vyplnění množství komponent**

Veřejnoprávní původce vede o dokumentu v elektronickém systému spisové služby počet komponent; komponentou se rozumí dále nedělitelná část dokumentu, která je v digitální podobě, přičemž dokument, který je v digitální podobě, je tvořen alespoň jednou komponentou. (Vyhláška 259/2012 Sb., § 10 odst. 2 písm. h)

| *výsledek* | *stav* | *kód stavu* | *vypsané hlášení* | *následující krok* |
|------------|--------|-------------|-------------------|--------------------|
|            |        |             |                   | 26.7               |
|            |        |             |                   |                    |
|            |        |             |                   |                    |

**27.8Kontrola vyplnění jména ze jmenného rejstříku**

Odesílatel/adresát

-   Nepoužívat identifikátory (v evidenci jsou jen odkazy do jmenného rejstříku – Vyhláška 259/2012 Sb. § 10 odst. 2 písm. f)

26.8

**27.9Kontrola ukládací jednotky u analogových dokumentů**

Je-li dokument označen jako analogový, musí být uvedena ukládací jednotka. (podle přílohy č. 2 NSeSSS).

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně.

| *výsledek*                   | *stav*     | *kód stavu* | *vypsané hlášení*                                | *následující krok* |
|------------------------------|------------|-------------|--------------------------------------------------|--------------------|
| Ukládací jednotka je uvedena | v pořádku  |             |                                                  | 26.9               |
| Element je prázdný           | upozornění | 471120      | Element \<nsesss:UkladaciJednotka\> je prázdný.  | 26.9               |
| Element není                 | upozornění | 471130      | Element \<nsesss:UkladaciJednotka\> není uveden. | 26.9               |

**27.10Dokument bez komponent musí být označen jako analogový**

Neobsahuje-li dokument žádné komponenty, musí být analogový dokument = ano (vyhláška 259/2012 Sb., § 10 odst. 2 písm. b - analogový dokument musí být vyznačen).

| *výsledek*                                                                                                                        | *stav*    | *kód stavu* | *vypsané hlášení*                                                     | *následující krok* |
|-----------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|-----------------------------------------------------------------------|--------------------|
| Dokument neobsahuje komponenty a je označen jako analogový                                                                        | v pořádku |             |                                                                       | 26.10              |
| Dokument neobsahuje komponenty a není označen jako analogový (element nsesss:AnalogovyDokument není uveden nebo nemá hodnotu ano. | chyba     | 471140      | Dokument neobsahuje komponenty a zároveň není označen jako analogový. | 26.10              |

**27.11Seskupení obsahující analogový dokument musí mít element \<nsesss:AnalogovyDokument\> s hodnotou ano**

Obsahuje-li seskupení (věcná skupina, spis, typový spis, součást

a díl) alespoň jeden analogový dokument, musí mít element nsesss:AnalogovyDokument hodnotu ano. (podle přílohy č. 2 NSeSSS).

| *výsledek*                                                                                                                                | *stav*     | *kód stavu* | *vypsané hlášení*                                                     | *následující krok* |
|-------------------------------------------------------------------------------------------------------------------------------------------|------------|-------------|-----------------------------------------------------------------------|--------------------|
| Seskupení obsahuje analogový dokument a je označeno jako analogové                                                                        | v pořádku  |             |                                                                       | 26.11              |
| Seskupení obsahuje analogový dokument a není označeno jako analogové (element nsesss:AnalogovyDokument není uveden nebo nemá hodnotu ano. | upozornění | 471150      | Seskupení obsahuje analogový dokument a není označeno jako analogové. | 26.11              |
| Seskupení neobsahuje analogový dokument a není označeno jako analogové                                                                    | v pořádku  |             |                                                                       | 26.11              |
| Seskupení neobsahuje analogový dokument a je označeno jako analogové                                                                      | v pořádku  |             |                                                                       | 26.11              |

**27.12Kontrola komponent u digitálního dokumentu**

Pokud element \<nsesss:Dokument\> obsahuje v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Manipulace\> element \<nsesss:AnalogovyDokument\> s hodnotou „ne“ musí každá jeho komponenta obsahovat dceřiným element \<mets:fptr\>. Atribut DMDID se musí rovnat atributu ID elementu \<nsesss:Komponenta\>

Dále musí mít element \<mets:fptr\> atribut FILEID odkazující na element \<mets:file\> s atributem DMDID rovnajícím se atributu ID elementu \<nsesss:Komponenta\>.

Kontrola se provádí jen v případě, kdy je přítomna sekce \<mets:fileSec\>.

| *výsledek*                                   | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                                                                                              | *následující krok* |
|----------------------------------------------|-----------|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Dokument je analogový                        | v pořádku |             |                                                                                                                                                                                                | 27                 |
| Není odkaz z \<mets:file\>                   | chyba     | 472510      | Dokument je deklarován jako digitální, ale na jeho komponentu neexistuje odkaz z nějakého \<mets:file\>.                                                                                       | 33                 |
| Je více než jeden odkaz z \<mets:file\>      | chyba     | 472520      | Dokument je deklarován jako digitální, ale na jeho komponentu je více než jeden odkaz z objektu \<mets:file\>.                                                                                 | 33                 |
| Není odkaz z \<mets:div\>                    | chyba     | 472530      | Dokument je deklarován jako digitální, ale na jeho komponentu neexistuje odkaz z nějakého \<mets:div\> TYPE=”komponenta”.                                                                      | 33                 |
| Je několik odkazů \<mets:div\>               | chyba     | 472540      | Dokument je deklarován jako digitální, ale na jeho komponentu existuje více než jeden odkaz z některého \<mets:div\> TYPE=”komponenta”.                                                        | 33                 |
| Není odkaz z \<mets:fptr\> na \<mets:file\>  | chyba     | 472550      | Dokument je deklarován jako digitální, na jeho komponentu existují odkazy z \<mets:div\> TYPE=”komponenta”, kterému není podřízen \<mets:fptr\>.                                               | 33                 |
| Není odkazů z \<mets:fptr\> na \<mets:file\> | chyba     | 472560      | Dokument je deklarován jako digitální, na jeho komponentu je odkaz z \<mets:div\> TYPE=”komponenta”, z \<mets:fptr\> podřízených tomu \<mets:div\> jsou odkazy na více než jeden \<mets:file\> | 33                 |

**29Kontroly související se skartační lhůtou**

**29.1Kontrola, zda je u základní entity uveden tag \<nsesss:DataceVyrazeni\>**

Dle NSeSSS musí být u základní entity uveden tag \<nsesss:DataceVyrazeni\> (EvidencniUdaje→Vyrazovani→DataceVyrazeni

Datace vyřazení musí být jen u základní entity

| *výsledek*                                        | *Stav*    | *kód stavu* | *vypsané hlášení*       | *následující krok* |
|---------------------------------------------------|-----------|-------------|-------------------------|--------------------|
| Tag DataceVyrazeni je u základní entity uveden    | v pořádku |             |                         | 27.2               |
| Tag DataceVyrazeni není u základní entity uveden. | chyba     | 472005      | U základní entity není  | 33                 |

**29.2Kontrola, zda je správně uveden rok skartační operace Dokumentu**

V hierarchii dětských elementů \<nsesss:Dokument\>, \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\>, \<nsesss:DataceVyrazeni\> obsahuje element \<nsesss:RokSkartacniOperace\> hodnotu, která je součtem hodnoty elementu \<nsesss:RokSpousteciUdalosti\>, 1 a hodnoty elementu \<nsesss:SkartacniLhuta\> uvedeného v elementu \<nsesss:SkartaniRezim\>.

| *výsledek*                                                                                                                                                                                                      | *Stav*     | *kód stavu* | *vypsané hlášení*                                                                               | *následující krok* |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|-------------|-------------------------------------------------------------------------------------------------|--------------------|
| Hodnota elementu \<nsesss:RokSkartacniOperace\> je rovna součtu hodnot elementu \<nsesss:RokSpousteciUdalosti\>, 1 a hodnoty elementu \<nsesss:SkartacniLhuta\> uvedeného v elementu \<nsesss:SkartaniRezim\>   | v pořádku  |             |                                                                                                 | 27.3               |
| Hodnota elementu \<nsesss:RokSkartacniOperace\> není rovna součtu hodnot elementu \<nsesss:RokSpousteciUdalosti\>, 1 a hodnoty elementu \<nsesss:SkartacniLhuta\> uvedeného v elementu \<nsesss:SkartaniRezim\> | upozornění | 472010      | Rok skartační operace neodpovídá (počítá se jako rok spouštěcí události + 1 + skartační lhůta). | 27.3               |

**29.3Kontrola, zda je správně uveden rok skartační operace Dílu nebo Spisu**

Pokud je základní entitou díl (\<nsesss:Dil\>) nebo spis (\<nsesss:Spis\>), potom v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\>, \<nsesss:DataceVyrazeni\> obsahuje element \<nsesss:RokSkartacniOperace\> hodnotu, která je rovna vyšší hodnotě, přičemž jednou hodnotou je součet hodnoty elementu \<nsesss:RokSpousteciUdalosti\>, 1 a hodnoty elementu \<nsesss:SkartacniLhuta\> uvedeného v rodičovském elementu \<nsesss:SkartacniRezim\> a druhou hodnotou nejvyšší hodnota roku skartační operace dětské entity dokument (nsesss:Dokument\>).

| *výsledek*                                                                                                             | *stav*     | *kód stavu* | *vypsané hlášení*                                                                                                                                                                                       | *následující krok* |
|------------------------------------------------------------------------------------------------------------------------|------------|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Hodnota elementu \<nsesss:RokSkartacniOperace\> dílu nebo spisu, pokud jsou základní entitou, je rovna vyšší hodnotě   | v pořádku  |             |                                                                                                                                                                                                         | 27.4               |
| Hodnota elementu \<nsesss:RokSkartacniOperace\> dílu nebo spisu, pokud jsou základní entitou, není rovna vyšší hodnotě | upozornění | 472020      | Je chybně uveden rok skartační operace u dílu nebo spisu (počítá se jak podle roku spouštěcí události + 1 + skartační lhůta, tak podle roku skartační operace u dokumentů - záleží na tom, co je vyšší) | 27.4               |

**29.4Kontrola, zda nastal rok skartační operace základní entity**

Pokud je základní entitou díl (\<nsesss:Dil\>), spis (\<nsesss:Spis\> nebo dokument (\<nsesss:Dokument\>), potom v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\>, \<nsesss:DataceVyrazeni\> obsahuje element \<nsesss:RokSkartacniOperace\> hodnotu, která je menší nebo rovna aktuálnímu roku.

| *výsledek*                                                                                           | *Stav*    | *kód stavu* | *vypsané hlášení*                                                                                                   | *následující krok* |
|------------------------------------------------------------------------------------------------------|-----------|-------------|---------------------------------------------------------------------------------------------------------------------|--------------------|
| Hodnota elementu \<nsesss:RokSkartacniOperace\> základní entity je menší nebo rovna aktuálnímu roku. | v pořádku |             |                                                                                                                     | 28                 |
| Hodnota elementu \<nsesss:RokSkartacniOperace\> základní entity je větší než aktuální rok.           | chyba     | 472030      | U dílu, spisu nebo dokumentu nelze provést skartační řízení, protože ještě nenadešel uváděný rok skartační operace. | 33                 |

**30Kontroly související se skartačním řízením**

**30.1Kontrola, zda jsou vyřešeny konflikty skartačních režimů – skartační znaky**

Pokud je základní entitou díl (\<nsesss:Dil\>) nebo spis (\<nsesss:Spis\>), potom v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\>, \<nsesss:SkartacniRezim\> obsahuje element \<nsesss:SkartacniZnak\> hodnotu, která je rovna nejvyššímu skartačnímu znaku dětské entity dokument (\<nsesss:Dokument\>), přičemž priorita skartačních znaků od nejvyšší po nejnižší je v pořadí A, V, S.

| *výsledek*                                                                                                                                                                                                             | *Stav*    | *kód stavu* | *vypsané hlášení*                                                                                              | *následující krok* |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|----------------------------------------------------------------------------------------------------------------|--------------------|
| Hodnota elementu \<nsesss:SkartacniZnak\> Dílu nebo Spisu je rovna nejvyššímu skartačnímu znaku entity dokument (\<nsesss:Dokument\>), přičemž priorita skartačních znaků od nejvyšší po nejnižší je v pořadí A, V, S. | v pořádku |             |                                                                                                                | 28.2               |
| Hodnota elementu \<nsesss:SkartacniZnak\> není rovna nejvyššímu skartačnímu znaku entity dokument (\<nsesss:Dokument\>), přičemž priorita skartačních znaků od nejvyšší po nejnižší je v pořadí A, V, S.               | chyba     | 473010      | U dílu nebo spisu je chybně uveden skartační znak (stanovuje se podle nejvyššího skartačního znaku dokumentu). | 33                 |

**30.2Kontrola, zda mateřská entita obsahuje skartační režim**

Entita věcná skupina (\<nsesss:VecnaSkupina\>), která je rodičovskou entitou dílu (\<nsesss:Dil\>), spisu (\<nsesss:Spis\>) nebo dokumentu (\<nsesss:Dokument\>), obsahuje v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\> element \<nsesss:SkartacniRezim\>.

| *výsledek*                                                                                                                    | *Stav*     | *kód stavu* | *vypsané hlášení*                   | *následující krok* |
|-------------------------------------------------------------------------------------------------------------------------------|------------|-------------|-------------------------------------|--------------------|
| Entita věcná skupina (\<nsesss:VecnaSkupina\>) obsahuje v elementu \<nsesss:Vyrazovani\> element \<nsesss:SkartacniRezim\>.   | v pořádku  |             |                                     | 28.3               |
| Entita věcná skupina (\<nsesss:VecnaSkupina\>) neobsahuje v elementu \<nsesss:Vyrazovani\> element \<nsesss:SkartacniRezim\>. | upozornění | 473020      | Chybí skartační režim věcné skupiny | 28.3               |

**30.3Kontrola, zda dokument jako základní entita obsahuje element Vyřízení**

Pokud je základní entitou dokument (\<nsesss:Dokument\>), potom její element \<nsesss:EvidencniUdaje\> obsahuje dětský element \<nsesss:Vyrizeni\>.

| *výsledek*                                                                                                                 | *Stav*    | *kód stavu* | *vypsané hlášení*        | *následující krok* |
|----------------------------------------------------------------------------------------------------------------------------|-----------|-------------|--------------------------|--------------------|
| Základní entita dokument (\<nsesss:Dokument\>) obsahuje v elementu \<nsesss:EvidencniUdaje\> element \<nsesss:Vyrizeni\>   | v pořádku |             |                          | 28.4               |
| Základní entita dokument (\<nsesss:Dokument\>) neobsahuje v elementu \<nsesss:EvidencniUdaje\> element \<nsesss:Vyrizeni\> | chyba     | 473030      | Chybí vyřízení dokumentu | 33                 |

**30.4Kontrola souslednosti data otevření a uzavření entity**

V elementu \<nsesss:Manipulace\> obsahuje dětský element \<nsesss:DatumOtevreni\> stejnou nebo menší hodnotu, než je hodnota elementu \<nsesss:DatumUzavreni\>, pokud poslední uvedený element existuje.

| *výsledek*                                                                                                                                                  | *Stav*    | *kód stavu* | *vypsané hlášení*                                                                                                         | *následující krok* |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|---------------------------------------------------------------------------------------------------------------------------|--------------------|
| Element \<nsesss:DatumOtevreni\> má stejnou nebo menší hodnotu, než je hodnota elementu \<nsesss:DatumUzavreni\>, pokud poslední uvedený element existuje   | v pořádku |             |                                                                                                                           | 28.5               |
| Element \<nsesss:DatumOtevreni\> nemá stejnou nebo menší hodnotu, než je hodnota elementu \<nsesss:DatumUzavreni\>, pokud poslední uvedený element existuje | chyba     | 473040      | Není v souladu datum otevření a datum uzavření spisového plánu, věcné skupiny, typového spisu, součásti, dílu nebo spisu. | 33                 |

**30.5Kontrola použití elementu SkartacniRizeni u základní entity**

Element \<nsesss:SkartacniRizeni\> je uveden v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\> základní entity.

| *výsledek*                                                                                                                                                                                    | *Stav*    | *kód stavu* | *vypsané hlášení*                                                         | *následující krok* |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|---------------------------------------------------------------------------|--------------------|
| Element \<nsesss:SkartacniRizeni\> je uveden v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\> základní entity a jedná se o posouzení pro předání do archivu.   | v pořádku |             |                                                                           | 28.6               |
| Element \<nsesss:SkartacniRizeni\> není uveden v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\> základní entity a jedná se o posouzení pro skartační řízení    | v pořádku |             |                                                                           | 28.8.1             |
| Element \<nsesss:SkartacniRizeni\> není uveden v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\> základní entity a jedná se o posouzení pro předání do archivu. | chyba     | 473050      | Chybí informace o skartačním řízení základní entity (dokument, spis, díl) | 33                 |

**30.6Kontrola souladu datace elementu SkartacniRizeni vs. RokSkartacniOperace**

V elementu \<nsesss:SkartacniRizeni\> obsahuje element \<nsesss:Datum\> hodnotu, v níž je uvedený rok větší nebo roven hodnotě uvedené v elementu \<nsesss:RokSkartacniOperace\> uvnitř rodičovského elementu \<nsesss:DataceVyrazeni\> stejné entity.

| *výsledek*                                                                                                                                                                                                                                               | *Stav*    | *kód stavu* | *vypsané hlášení*                                                 | *následující krok* |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|-------------------------------------------------------------------|--------------------|
| V elementu \<nsesss:SkartacniRizeni\> obsahuje element \<nsesss:Datum\> hodnotu, v níž je uvedený rok větší nebo roven hodnotě uvedené v elementu \<nsesss:RokSkartacniOperace\> uvnitř rodičovského elementu \<nsesss:DataceVyrazeni\> stejné entity.   | v pořádku |             |                                                                   | 28.7               |
| V elementu \<nsesss:SkartacniRizeni\> neobsahuje element \<nsesss:Datum\> hodnotu, v níž je uvedený rok větší nebo roven hodnotě uvedené v elementu \<nsesss:RokSkartacniOperace\> uvnitř rodičovského elementu \<nsesss:DataceVyrazeni\> stejné entity. | chyba     | 473070      | Není v souladu datum skartačního řízení a roku skartační operace. | 33                 |

**30.7Kontrola roku skartačního řízení**

V elementu \<nsesss:SkartacniRizeni\> obsahuje element \<nsesss:Datum\> hodnotu, která je menší nebo rovna aktuálnímu roku.

| *výsledek*                                                                                                                                                                                                                                               | *Stav*    | *kód stavu* | *vypsané hlášení*                                        | *následující krok* |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|----------------------------------------------------------|--------------------|
| V elementu \<nsesss:SkartacniRizeni\> obsahuje element \<nsesss:Datum\> hodnotu, v níž je uvedený rok větší nebo roven hodnotě uvedené v elementu \<nsesss:RokSkartacniOperace\> uvnitř rodičovského elementu \<nsesss:DataceVyrazeni\> stejné entity.   | v pořádku |             |                                                          | 28.8.1             |
| V elementu \<nsesss:SkartacniRizeni\> neobsahuje element \<nsesss:Datum\> hodnotu, v níž je uvedený rok větší nebo roven hodnotě uvedené v elementu \<nsesss:RokSkartacniOperace\> uvnitř rodičovského elementu \<nsesss:DataceVyrazeni\> stejné entity. | chyba     | 473080      | Není v souladu datum skartačního řízení a aktuální rok.  | 33                 |

**30.8Kontrola časových údajů Určeného časového období**

30.8.1Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:DatumDo\>, potom je jeho hodnota větší než \<nsesss:DatumOd\>.

| *výsledek*                                                                                                                                  | *Stav*    | *kód stavu* | *vypsané hlášení*                               | *následující krok* |
|---------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|-------------------------------------------------|--------------------|
| Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:DatumDo\>, je jeho hodnota větší než \<nsesss:DatumOd\>.   | v pořádku |             |                                                 | 28.8.2             |
| Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:DatumDo\>, jeho hodnota není větší než \<nsesss:DatumOd\>. | chyba     | 474010      | Není v souladu rozsah určeného časového období. | 33                 |

30.8.2Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:MesicDo\>, potom je jeho hodnota větší než \<nsesss:MesicOd\>.

| *výsledek*                                                                                                                                  | *Stav*    | *kód stavu* | *vypsané hlášení*                               | *následující krok* |
|---------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|-------------------------------------------------|--------------------|
| Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:MesicDo\>, je jeho hodnota větší než \<nsesss:MesicOd\>.   | v pořádku |             |                                                 | 28.8.3             |
| Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:MesicDo\>, jeho hodnota není větší než \<nsesss:MesicOd\>. | chyba     | 474020      | Není v souladu rozsah určeného časového období. | 33                 |

30.8.3Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:RokDo\>, potom je jeho hodnota větší než \<nsesss:RokOd\>.

| *výsledek*                                                                                                                              | *stav*    | *kód stavu* | *vypsané hlášení*                               | *následující krok* |
|-----------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|-------------------------------------------------|--------------------|
| Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:RokDo\>, je jeho hodnota větší než \<nsesss:RokOd\>.   | v pořádku |             |                                                 | 28.10              |
| Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:RokDo\>, jeho hodnota není větší než \<nsesss:RokOd\>. | chyba     | 474030      | Není v souladu rozsah určeného časového období. | 33                 |

**30.9vyřazen**

**30.10Kontrola, zda je Dokument jako základní entita zatříděn**

Pokud je základní entitou dokument (\<nsesss:Dokument\>), obsahuje v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\>.

| *výsledek*                                                                                                                                                                | *stav*    | *kód stavu* | *vypsané hlášení*          | *následující krok* |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|----------------------------|--------------------|
| Základní entita dokument (\<nsesss:Dokument\>), obsahuje v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\>.  | v pořádku |             |                            | 28.11.1            |
| Základní entita dokument (\<nsesss:Dokument\>) neobsahuje v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\>. | chyba     | 474060      | Chybí zatřídění dokumentu. | 33                 |

**30.11Kontrola vyplnění příjemce u odeslaného dokumentu**

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně.

30.11.1Pokud existuje element \<nsesss:Vyrizeni\> a obsahuje dětský element \<nsesss:DatumOdeslani\>, pak současně obsahuje i element \<nsesss:Prijemce\>.

| *výsledek*                                                                                                                | *stav*    | *kód stavu* | *vypsané hlášení*                    | *následující krok* |
|---------------------------------------------------------------------------------------------------------------------------|-----------|-------------|--------------------------------------|--------------------|
| V elementu \<nsesss:Vyrizeni\>, který obsahuje dětský element \<nsesss:DatumOdeslani\>, je i element \<nsesss:Prijemce\>. | v pořádku |             |                                      | 28.11.2            |
| V elementu \<nsesss:Vyrizeni\>, který obsahuje dětský element \<nsesss:DatumOdeslani\>, není element \<nsesss:Prijemce\>. | chyba     | 474070      | Chybí příjemce odeslaného dokumentu. | 33                 |

30.11.2Pokud existuje element \<nsesss:Vyrizeni\> a obsahuje dětský element \<nsesss:Prijemce\>, je uveden i element \<nsesss:DatumOdeslani\>.

| *výsledek*                                                                                                                | *stav*    | *kód stavu* | *vypsané hlášení*                 | *následující krok*            |
|---------------------------------------------------------------------------------------------------------------------------|-----------|-------------|-----------------------------------|-------------------------------|
| V elementu \<nsesss:Vyrizeni\>, který obsahuje dětský element \<nsesss:Prijemce\>, je i element \<nsesss:DatumOdeslani\>. | v pořádku |             |                                   | Chyba: zdroj odkazu nenalezen |
| V elementu \<nsesss:Vyrizeni\>, který obsahuje dětský element \<nsesss:Prijemce\>, není element \<nsesss:DatumOdeslani\>. | chyba     | 474080      | Chybí datum odeslaného dokumentu. | 33                            |

**30.12**

**30.15Kontrola ověření autentizačních prvků**

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně.

30.15.1Kontrola přítomnosti strojového zápisu času opatření komponenty (počítačového souboru) elektronickým podpisem, elektronickou značkou nebo časovým razítkem.

| *výsledek*                                             | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                                         | *následující krok* |
|--------------------------------------------------------|-----------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Element \<nsesss:CasPouziti\> obsahuje atribut datum   | v pořádku |             |                                                                                                                                           | 28.12.2            |
| Element \<nsesss:CasPouziti\> neobsahuje atribut datum | chyba     | 475040      | Chybí strojový zápis času opatření komponenty (počítačového souboru) elektronickým podpisem, elektronickou značkou nebo časovým razítkem. | 33                 |

30.15.2Kontrola přítomnosti strojový zápis času ověření elektronického podpisu, elektronické značky nebo časového razítka.

| *výsledek*                                              | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                    | *následující krok* |
|---------------------------------------------------------|-----------|-------------|------------------------------------------------------------------------------------------------------|--------------------|
| Element \<nsesss:CasOvereni\> obsahuje atribut datum.   | v pořádku |             |                                                                                                      | 28.12.3            |
| Element \<nsesss:CasOvereni\> neobsahuje atribut datum. | chyba     | 475050      | Chybí strojový zápis času ověření elektronického podpisu, elektronické značky nebo časového razítka. | 33                 |

30.15.3Kontrola přítomnosti strojového zápisu času, k němuž je vztaženo posuzování platnosti elektronického podpisu, elektronické značky nebo časového razítka.

| *výsledek*                                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                                      | *následující krok* |
|----------------------------------------------------------------|-----------|-------------|----------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Element \<nsesss:PosuzovanyOkamzik\> obsahuje atribut datum.   | v pořádku |             |                                                                                                                                        | 28.12.4            |
| Element \<nsesss:PosuzovanyOkamzik\> neobsahuje atribut datum. | chyba     | 475060      | Chybí strojový zápis času, k němuž je vztaženo posuzování platnosti elektronického podpisu, elektronické značky nebo časového razítka. | 33                 |

30.15.4Kontrola souladu rozsahu platnosti certifikátu elektronického podpisu, elektronické značky nebo časového razítka.

| *výsledek*                                                                                                                                  | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                              | *následující krok*            |
|---------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|----------------------------------------------------------------------------------------------------------------|-------------------------------|
| V elementu \<nsesss:Platnost\> obsahuje dětský element \<nsesss:PlatnostOd\> menší hodnotu, než je hodnota elementu \<nsesss:PlatnostDo\>   | v pořádku |             |                                                                                                                | Chyba: zdroj odkazu nenalezen |
| V elementu \<nsesss:Platnost\> neobsahuje dětský element \<nsesss:PlatnostOd\> menší hodnotu, než je hodnota elementu \<nsesss:PlatnostDo\> | chyba     | 475070      | Není v souladu rozsah platnosti certifikátu elektronického podpisu, elektronické značky nebo časového razítka. | 33                            |

**30.16**

**30.17Kontrola vyplnění hodnot názvu**

Tag \<nsesss:nazev\> musí být vyplněn – u entit Komponenta, Dokument, Spis, Věcná skupina, Skartační režim, Spisový plán, Typový spis: Název obsahuje krátký popis entity nebo objektu vystihující jejich stručný obsah.

| *výsledek*                                                                                                                      | *stav*     | *kód stavu* | *vypsané hlášení*                                                                                                                                                                         | *následující krok* |
|---------------------------------------------------------------------------------------------------------------------------------|------------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Tag \<nsesss:nazev\> není prázdný u entit Komponenta, Dokument, Spis, Věcná skupina, Skartační režim, Spisový plán, Typový spis | v pořádku  |             |                                                                                                                                                                                           | 28.14              |
| Tag \<nsesss:nazev\> je prázdný u entit Komponenta, Dokument, Spis, Věcná skupina, Skartační režim, Spisový plán, Typový spis   | upozornění | 475090      | U entit Komponenta, Dokument, Spis, Věcná skupina, Skartační režim, Spisový plán nebo Typový spis není vyplněn název (krátký popis entity nebo objektu vystihující jejich stručný obsah). | 28.14              |

**30.18Upozornění na použití prvku neevidence**

Použití elementu \<nsesss:neevidence\> je možné pouze ve výjimečných případech: „Sada elementů pro popis entit, které neprošly evidencí dokumentů (např. jde o nalezené dokumenty, dokumenty politických představitelů, publikace). Tento prvek řeší výjimečné případy podchycení neevidovaných entit.“

| *výsledek*                                 | *stav*     | *kód stavu* | *vypsané hlášení*           | *následující krok* |
|--------------------------------------------|------------|-------------|-----------------------------|--------------------|
| Element \<nsesss:neevidence\> není uveden. | v pořádku  |             |                             | 28.15              |
| Element \<nsesss:neevidence\> je uveden.   | upozornění | 475100      | Jde o neevidovaný dokument. | 28.15              |

**30.19Kontrola, zda jsou vyřešeny konflikty skartačních režimů – skartační lhůty**

Pokud je základní entitou díl (\<nsesss:Dil\>) nebo spis (\<nsesss:Spis\>), potom v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\>, \<nsesss:SkartacniRezim\> obsahuje element \<nsesss:SkartacniLhuta\> hodnotu, která je rovna nejvyšší skartační lhůtě dětské entity dokument (\<nsesss:Dokument\>).

| *výsledek*                                                                                                                            | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                         | *následující krok* |
|---------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|---------------------------------------------------------------------------------------------------------------------------|--------------------|
| Hodnota elementu \<nsesss:SkartacniLhuta\> Dílu nebo Spisu je rovna nejvyšší skartační lhutě entity dokument (\<nsesss:Dokument\>).   | v pořádku |             |                                                                                                                           | 28.16              |
| Hodnota elementu \<nsesss:SkartacniLhuta\> Dílu nebo Spisu není rovna nejvyšší skartační lhutě entity dokument (\<nsesss:Dokument\>). | chyba     | 476010      | U dílu, spisu nebo dokumentu je chybně uvedena skartační lhůta (nebyl vyřešen konflikt skartačních režimů při přetřídění) | 33                 |

**30.20Kontrola spisových znaků v seskupení**

Pokud je základní entitou díl (\<nsesss:Dil\>) nebo spis (\<nsesss:Spis\>), potom v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Trideni\>, obsahují elementy \<nsesss:JednoduchySpisovyZnak\> a \<nsesss:PlneUrcenySpisovyZnak\> hodnotu, která je shodná s příslušnými hodnotami dětské entity dokument (\<nsesss:Dokument\>).

| výsledek                                                                                                                                                                                              | stav      | kód stavu | vypsané hlášení                                                | následující krok |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|----------------------------------------------------------------|------------------|
| Hodnoty elementů \<nsesss:JednoduchySpisovyZnak\> a \<nsesss:PlneUrcenySpisovyZnak\> základních entit Díl nebo Spis se shodují s příslušnými hodnotami dětské entity dokument (\<nsesss:Dokument\>)   | v pořádku |           |                                                                | 29.1             |
| Hodnoty elementů \<nsesss:JednoduchySpisovyZnak\> a \<nsesss:PlneUrcenySpisovyZnak\> základních entit Díl nebo Spis se neshodují s příslušnými hodnotami dětské entity dokument (\<nsesss:Dokument\>) | chyba     | 476020    | Dílu nebo spis má odlišný spisový znak než zatříděný dokument. | 33               |

**31Kontrola spisového znaku**

Při kontrole spisového znaku není předpokládána uzavřená množina oddělovačů. Dále se předpokládá, že znak používaný v jedné eSSl jako oddělovač tento význam v jiné eSSl mít nemusí. V důsledku toho bude kontrola probíhat jako ověření, že spisový znak entity začíná řetězcem A, který je roven spisovému znaku nadřazené věcné skupiny nebo součásti, a končí řetězcem B, který je roven jednoduchému spisovému znaku entity. Celková délka spisového znaku pak musí být větší než součet délek řetězců A a B. U nejvýše postavené věcné skupiny je spisový znak roven jednoduchému spisovému znaku.

**31.1Kontrola vyplnění jednoduchého spisového znaku u věcných skupin**

Element \<nsesss:JednoduchySpisovyZnak\> a nesmí být prázdný.

| Výsledek                                                                                            | stav      | kód stavu | vypsané hlášení                                                                                                          | následující krok |
|-----------------------------------------------------------------------------------------------------|-----------|-----------|--------------------------------------------------------------------------------------------------------------------------|------------------|
| Hodnoty elementů \<nsesss:JednoduchySpisovyZnak\> a \<nsesss:PlneUrcenySpisovyZnak\> jsou vyplněny. | v pořádku |           |                                                                                                                          | 29.2             |
| Element \<nsesss:JednoduchySpisovyZnak\> není vyplněn.                                              | chyba     | 476030    | Některá z entit nemá uvedený jednoduchý spisový znak (některý z elementů \<nsesss:JednoduchySpisovyZnak\> není vyplněn). | 33               |

**31.2Kontrola plně určeného spisového znaku u věcné skupiny**

31.2.1Kontrola spisového znaku u nejvýše postavené věcné skupiny

Jednoduchý spisový znak musí být roven spisovému znaku.

| výsledek                                             | stav      | kód stavu | vypsané hlášení                                                                                               | následující krok |
|------------------------------------------------------|-----------|-----------|---------------------------------------------------------------------------------------------------------------|------------------|
| Spisový znak je roven jednoduchému spisovému znaku   | v pořádku |           |                                                                                                               | 29.3             |
| Spisový znak není roven jednoduchému spisovému znaku | chyba     | 476060    | Spisový znak věcné skupiny *„skupinaX“* neodpovídá jejímu postavení v hierarchické struktuře spisového plánu. | 33               |

31.2.2Kontrola spisového znaku dceřinné věcné skupiny

Pro každou dceřinnou věcnou skupinu uvedenou ve strukturální mapě musí spisový znak vyhovovat následujícím podmínkám:

a) Začíná řetězcem, který se roven spisovému znaku nadřazené věcné skupiny

b) Končí řetězcem, který se roven jednoduchému spisovému znaku.

c) Je delší než součet spisového znaku nadřazené věcné skupiny a jednoduchému spisovému znaku.

| výsledek                                                 | stav      | kód stavu | vypsané hlášení                                                                                               | následující krok |
|----------------------------------------------------------|-----------|-----------|---------------------------------------------------------------------------------------------------------------|------------------|
| Spisový znak věcné skupiny splňuje definované podmínky   | v pořádku |           |                                                                                                               | 29.3             |
| Spisový znak věcné skupiny nesplňuje definované podmínky | chyba     | 476060    | Spisový znak věcné skupiny *„skupinaX“* neodpovídá jejímu postavení v hierarchické struktuře spisového plánu. | 33               |

**31.3Kontrola struktury spisového znaku u součásti**

Pro každou součást uvedenou ve strukturální mapě musí spisový znak vyhovovat následujícím podmínkám:

a) Začíná řetězcem, který se roven spisovému znaku nadřazené věcné skupiny

b) Končí řetězcem, který se roven jednoduchému spisovému znaku.

c) Je delší než součet spisového znaku nadřazené věcné skupiny a jednoduchému spisovému znaku.

| výsledek                                               | stav      | kód stavu | vypsané hlášení                                                                                          | následující krok |
|--------------------------------------------------------|-----------|-----------|----------------------------------------------------------------------------------------------------------|------------------|
| Spisový znak součásti odpovídá definovaným podmínkám   | v pořádku |           |                                                                                                          | 29.4             |
| Spisový znak součásti neodpovídá definovaným podmínkám | chyba     | 476070    | Spisový znak součásti *„součástX“* neodpovídá jejímu postavení v hierarchické struktuře spisového plánu. | 33               |

**31.4Kontrola spisového znaku u typového spisu**

Jednoduchý spisový znak a spisový znak typového spisu musí být shodný se spisovým znakem a jednoduchým spisovým znakem nejbližší nadřazené věcné skupiny.

| výsledek                                                                                | stav      | kód stavu | vypsané hlášení                                                               | následující krok |
|-----------------------------------------------------------------------------------------|-----------|-----------|-------------------------------------------------------------------------------|------------------|
| Spisové znaky entity typový spis jsou stejné jako u nejbližší nadřazené věcné skupiny . | v pořádku |           |                                                                               | 29.6             |
| Spisové znaky entity typový spis a nejbližší nadřazené věcné skupiny se liší.           | chyba     | 476080    | Spisové znaky entity typový spis a nejbližší nadřazené věcné skupiny se liší. | 33               |

Kontrola přítomnosti tagu UrcenoProTypovéSpisy (NSESSS2023 bod. 1.51)

![C:\\Users\\NIMRIC\~1\\AppData\\Local\\Temp\\lu2233277i0z.tmp\\lu2233277i1d_tmp_e984458015523c8f.png](media/3fa8b6040ac29f3cb220c9ad1761b87c.png)

Kontrolovat, že v 1 věcné skupině nejsou typové spisy i spisy

Nově hierarchie věcných skupin – tag Součást pro Díly

-   Ve validátoru to asi pořeší schéma; musí se to naučit portál

![C:\\Users\\NIMRIC\~1\\AppData\\Local\\Temp\\lu2233277i0z.tmp\\lu2233277i1d_tmp_4424abef6bea6fb8.png](media/af72f7d02ec6bbe979533aa8daabbcbc.png)

**Kontrola vyplnění způsobu přidělování čísla** jednacího dokumentům v zakládaných spisech dané věcné skupiny. Uplatní se pouze na nejnižší mateřské entitě, která již neobsahuje další věcné skupiny. (NSESSS 3.1.2, písm. h)

\<ZpusobVedeni\>

Možné hodnoty \<xs:enumeration value="Priorace"/\>

\<xs:enumeration value="SbernyArch"/\>

**Existence elenementu TrvalySkartacniSouhlas**

\-\>nekontrolovat, ale zobrazit v portále (učeno spíš pro přenos)

\- hodnoty jsou ano/ne

\<xs:element name="TrvalySkartacniSouhlas" type="tLogicky" minOccurs="0"\>

\<xs:annotation\>

\<xs:documentation\>Na obsah věcné skupiny je uplatněn příslušným archivem vydaný trvalý skartační souhlas\</xs:documentation\>

\<xs:documentation\>NSESSS 3.1.2\</xs:documentation\>

\</xs:annotation\>

\</xs:element\>

**Existence elementu Druh dokumentu**

-   Nekontrolovat, zobrazit v portále (určeno spíš pro přenos)

![C:\\Users\\NIMRIC\~1\\AppData\\Local\\Temp\\lu2233277i0z.tmp\\lu2233277i1d_tmp_e2232bfcc8297d5c.png](media/97349d375e4cf554ac158c6575b866b5.png)

**31.5Kontrola spisového znaku u základní entity**

**31.6Kontrola spisového znaku u základní entity**

Jednoduchý spisový znak a spisový znak základní entity musí být shodný se spisovým znakem a jednoduchým spisovým znakem nejbližší nadřazené entity (věcné skupiny pro spis a dokument nebo součásti pro díl).

| výsledek                                                                | stav      | kód stavu | vypsané hlášení                                                     | následující krok |
|-------------------------------------------------------------------------|-----------|-----------|---------------------------------------------------------------------|------------------|
| Spisové znaky základní entity a nejbližší nadřazené entity jsou shodné. | v pořádku |           |                                                                     | 29.7             |
| Spisové znaky základní entity a nejbližší nadřazené entity se liší.     | chyba     | 476090    | Spisové znaky základní entity a nejbližší nadřazené entity se liší. | 33               |

**31.8Kontrola existence křížového odkazu**

Dle NSeSSS, ustanovení 6.2.1, obsahuje balíček SIP mimo jiné všechny pevnými křížovými odkazy propojené entity vztahující se k jednomu spisu nebo dílu. Je proto třeba ověřit, zda každý pevný křížový odkaz odkazuje na entitu umístěnou v SIP.

| výsledek                                                           | stav      | kód stavu | vypsané hlášení                                                   | následující krok |
|--------------------------------------------------------------------|-----------|-----------|-------------------------------------------------------------------|------------------|
| Pevné křížové odkazy odkazují na entity, které jsou v SIP          | v pořádku |           |                                                                   | 29.8             |
| Pevný křížový odkaz odkazuje na entitu, která se v SIP nevyskytuje | chyba     | 476100    | Pevný křížový odkaz odkazuje na entitu,která se v SIP nevyskytuje | 33               |

**31.9Kontrola spisového znaku entit spojených křížovým odkazem**

Dle NSeSSS, ustanovení 3.1.34, eSSL nejpozději při uzavření spisu nebo dílu typového spisu

a) označí spisovým znakem dokumenty shodně se spisovým znakem spisu nebo součásti, ve které je vložen díl typového spisu,

b) označí spisovým znakem spisy a dokumenty připojené pevným křížovým odkazem do dílu typového spisu shodně se spisovým znakem součásti, ve které je vložen díl typového spisu,

c) podle konfigurace eSSL označí spisovým znakem nejstaršího nebo nejmladšího spisu všechny spisy spojené pevným křížovým odkazem.

Z uvedeného vyplývá, že entity spojené pevným křížovým odkazem, mají mít stejný spisový znak. Neuvedenou kombinací jsou dokumenty svázané pevným křížovým odkazem. K těm je třeba přistupovat, jako by byly součástí jednoho spisu.

| výsledek                                                         | stav      | kód stavu | vypsané hlášení                                                  | následující krok |
|------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------|------------------|
| Entity spojené pevným křížovým odkazem mají stejný spisový znak  | v pořádku |           |                                                                  | 32               |
| Entity spojené pevným křížovým odkazem mají odlišný spisový znak | chyba     | 476110    | Entity spojené pevným křížovým odkazem mají odlišný spisový znak | 33               |

**32Kontrola komponent**

Při validaci probíhá kontrola přiložených komponent z hlediska popisných metadat a identifikovaných datových formátů.

Každá komponenta musí být alespoň v jedné své verzi ve formátu, který odpovídá Formátovým pravidlům Národního archivu; tzn. buď ve výstupním datovém formátu dle § 23 vyhlášky 259/2012 Sb., o podrobnostech výkonu spisové služby v platném znění, pokud výstupní datový formát pro daný typ dokumentu existuje, nebo ve formátu nativním ev. ve formátu doporučeném Formátovými pravidly NA.

**32.1Pořadí komponent**

Pořadí komponent v rámci jednoho dokumentu tvoří vzestupnou a souvislou řadu počínaje 1. Nuly na začátku se tolerují.

Uplatní se i pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně; platí pro digitální i analogové dokumenty; platí pro výběr archiválií i pro předání do archivu.

| výsledek                                                          | stav      | kód stavu | vypsané hlášení                                                                                                        | následující krok |
|-------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------------------------------------------|------------------|
| Alespoň jedna z uvedených komponent dokumentu má číslo pořadí 1.  | v pořádku |           |                                                                                                                        | 30.2             |
| Žádná z uvedených komponent dokumentu nemá číslo pořadí 1.        | chyba     | 480010    | V rámci jednoho dokumentu v komponentě s nejnižší hodnotou attributu "poradi" není hodnota atributu "poradi" rovna 1.  | 33               |

**32.2Pořadí a verze komponenty**

Všechny verze jedné komponenty musí mít stejné číslo pořadí.

Uplatní se i pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně; platí pro digitální i analogové dokumenty; platí pro výběr archiválií i pro předání do archivu.

| výsledek                                                                                                  | stav      | kód stavu | vypsané hlášení                                                                                                                          | následující krok |
|-----------------------------------------------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Všechny komponenty s totožným číslem pořadí se v rámci jednoho dokumentu liší číslem verze.               | v pořádku |           |                                                                                                                                          | 30.3             |
| V rámci jednoho dokumentu se vyskytuje více komponent se stejným číslem pořadí a neliší se číslem verze.  | chyba     | 480020    | V rámci jednoho dokumentu se vyskytuje více komponent se stejnou hodnotou atributu "poradi", které se neliší hodnotou atributu "verze".  | 33               |

**32.3Pořadí a druh komponenty**

Všechny komponenty se stejným číslem pořadí jsou označeny shodným textem druhu komponenty. Druh komponenty musí být vyplněn.

Uplatní se i pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně; platí pro digitální i analogové dokumenty; platí pro výběr archiválií i pro předání do archivu.

| výsledek                                                                                                        | stav      | kód stavu | vypsané hlášení                                                                                                                    | následující krok |
|-----------------------------------------------------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Atribut „druh“ prvku „Komponenta“ je prázdný.                                                                   | chyba     | 480030    | Atribut „druh“ není vyplněn.                                                                                                       | 33               |
| Všechny komponenty se stejným číslem pořadí obsahují stejný text v atributu „druh“ v rámci jednoho dokumentu.   | v pořádku |           |                                                                                                                                    | 30.4             |
| Všechny komponenty se stejným číslem pořadí neobsahují stejný text v atributu „druh“ v rámci jednoho dokumentu. | chyba     | 480040    | V rámci jednoho dokumentu se vyskytuje více komponent se stejnou hodnotou atributu „poradi“ a různými hodnotami atributu „druh“*.* | 33               |

**32.4Forma uchování a identifikace Výstupních datových formátů**

Nejnovější verze komponenty digitálního dokumentu v SIP musí být ve výstupním datovém formátu, pokud je stanoven (srv. Formátová pravidla NA), a musí být označena formou uchování jako „*Originál*“ nebo „*Originál ve výstupním datovém formátu*“.

Do SIP se povinně přidává verze s označením formy uchování „*Originál*“ a nejméně poslední verze komponenty.

„*Originál ve výstupním datovém formátu*“ musí být skutečně ve výstupním datovém formátu.

Není-li „*Originál*“ ve výstupním datovém formátu, musí existovat „*Originál ve výstupním datovém formátu*“.

Jestliže je „*Originál*“ ve výstupním datovém formátu, nemusí být přidána verze s formou uchování „*Originál ve výstupním datovém formátu*“.

„*Koncept*“ nemusí být ve výstupním datovém formátu.

Pokud pro komponentu neexistuje výstupní datový formát dle § 23 Vyhlášky, označí se jako „*Originál*“.

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně; platí pro digitální dokumenty; platí pro předání do archivu.

**Použití Formátových pravidel NA:**

Odpovídá Formátovým pravidlům = tzn. ve Formátových pravidlech je alespoň v jednom ze sloupců „Výstupní formát“ nebo „Výstupní formát alternativně“ označeno jako výstupní datový formát nebo možno ponechat.

Neodpovídá Formátovým pravidlům = tzn. ve Formátových pravidlech je v obou sloupcích „Výstupní formát“ a „Výstupní formát alternativně“, pokud jsou vyplněny, uveden odkaz na odstavec §23 vyhlášky 259/2012 Sb., podle nějž je nutné daný formát převést na výstupní datový formát; nebo je uveden jiný doporučený formát; nebo je vyžadováno rozbalení a poté převedení jednotlivých komponent.

Očekávaný formát nebo akce = formát nebo akce, které jsou uvedeny ve Formátových pravidlech ve sloupcích „Výstupní formát“ a „Výstupní formát alternativně“

Individuální posouzení archivářem = uplatní se, pokud se v jednom ze sloupců „Výstupní formát“ nebo „Výstupní formát alternativně“ vyskytuje hodnota Individuální posouzení archivářem.

32.4.1Kontejner ZFO v SIPU

Kontejner ZFO/FO může být do SIP samostatně přiložen za podmínky, že bude v atributu \<druh\> označen jako „kontejner“. Pak se kontroluje, že u dokumentu se vyskytuje alespoň jedna další komponenta odpovídající Formátovým pravidlům.

| výsledek                                                                                                                                                                                                                            | stav      | kód stavu | vypsané hlášení                                                                                                                                                                                                                                                                 | následující krok |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Hodnota atributu \<druh\> je „kontejner“,  obsahuje soubor ZFO/FO a v dokumentu se nachází alespoň 1 komponenta, která odpovídá Formátovým pravidlům.                                                                               | V pořádku |           |                                                                                                                                                                                                                                                                                 | 32               |
| Hodnota atributu \<druh\> není „kontejner“, obsahuje soubor ZFO/FO a k dané komponentě existuje vyšší verze s \<formou_uchování\> *Originál* nebo *Originál ve výstupním datovém formátu*, která odpovídá Formátovým pravidlům      | V pořádku |           |                                                                                                                                                                                                                                                                                 | 32               |
| Komponenta obsahuje soubor ZFO/FO a atribut \<druh\> není „kontejner“ a k dané komponentě neexistuje vyšší verze s \<formou_uchování\> *Originál* nebo *Originál ve výstupním datovém formátu*, která odpovídá Formátovým pravidlům | Chyba     | 480210    | Komponenta je FO nebo ZFO, atribut druh není roven “kontejner”. K této komponentě neexistuje verze se stejnou hodnotou atributu poradi s hodnotou atributu forma_uchovani ""Originál"" nebo ""Originál ve výstupním datovém formátu"", která vyhovuje Formátovým pravidlům NA.  | 33               |
| Hodnota atributu \<druh\> je „kontejner“,  obsahuje soubor ZFO/FO a v dokumentu není ani 1 komponenta, která odpovídá Formátovým pravidlům .                                                                                        | Chyba     | 480220    | Komponenta je FO nebo ZFO, v dokumentu není žádná komponenta odpovídající Formátovým pravidlům NA.                                                                                                                                                                              | 33               |

32.4.2Kontrola formy uchování

| výsledek                                                                                                                                                                                                                                                        | stav      | kód stavu | vypsané hlášení                                                                                                                                                                                                                                                                                                                                  | následující krok |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Hodnota atributu \<forma_uchovani\> je *Originál* a příslušný soubor odpovídá Formátovým pravidlům                                                                                                                                                              | v pořádku |           |                                                                                                                                                                                                                                                                                                                                                  | 32               |
| Hodnota atributu \<forma_uchovani\> je *Originál ve výstupním datovém formátu* a příslušný soubor odpovídá Formátovým pravidlům (tzn. je ve výstupním datovém formátu).                                                                                         | v pořádku |           |                                                                                                                                                                                                                                                                                                                                                  | 32               |
| Hodnota atributu \<forma_uchovani\> je *Originál ve výstupním datovém formátu* a příslušný soubor neodpovídá Formátovým pravidlům (tzn. není ve výstupním datovém formátu nebo nutno rozbalit).                                                                 | chyba     | 480110    | Komponenta …., poradi = ... s formou uchování "originál ve výstupním datovém formátu" není ve výstupním datovém formátu: identifikovaný formát/ očekávaný formát popř. Komponentu ..., poradi = ... nutno rozbalit.                                                                                                                              | 33               |
| Hodnota atributu \<forma_uchovani\> je *Originál,* příslušný soubor neodpovídá Formátovým pravidlům a k dané komponentě existuje vyšší verze s \<formou_uchování\> *Originál* nebo *Originál ve výstupním datovém formátu*, která odpovídá Formátovým pravidlům | v pořádku |           |                                                                                                                                                                                                                                                                                                                                                  | 32               |
| Hodnota atributu \<forma_uchovani\> je *Originál*, příslušný soubor neodpovídá Formátovým pravidlům a k dané komponentě neexistuje vyšší verze s \<formou_uchování\> *Originál* nebo *Originál ve výstupním datovém formátu.*                                   | chyba     | 480120    | Komponenta ..., poradi = ... s formou uchování "originál" nesplňuje Formátová pravidla NA. Komponenta splňující Formátová pravidla NA se stejným "poradi" a formou uchování „originál“ nebo „originál ve výstupním datovém formátu" v dokumentu není. identifikovaný formát/očekávaný formát popř.  Komponentu …., poradi = ... nutno rozbalit.  | 33               |
| Pro koncept není originál, není “*Originál ve výstupním datovém formátu*”                                                                                                                                                                                       | chyba     | 480130    | Pro komponentu ..., poradi = ... v dokumentu není komponenta se stejným "poradi" a formou uchování "originál" nebo "originál ve výstupním datovém formátu“. identifikovaný formát/očekávaný formát                                                                                                                                               | 33               |
| Hodnota atributu \<forma_uchovani\> je *Originál,* jedná se o nejvyšší verzi dané komponenty a podle Formátových pravidel je vyžadováno individuální posouzení archivářem.                                                                                      | chyba     | 480140    | U komponenty ... je vyžadováno individuální posouzení archivářem. identifikovaný formát/ očekávaný formát                                                                                                                                                                                                                                        | 33               |
| Formát nebyl identifikován                                                                                                                                                                                                                                      | chyba     | 480150    | U komponenty ... se nepodařilo identifikovat formát, je vyžadováno individuální posouzení archivářem.                                                                                                                                                                                                                                            | 33               |

**33Validace pro potřeby skartačního řízení**

Samostatná validace pro potřeby skartačního řízení vypuštěna. Odchylky od celé validace byly zapracovány do existujících testů.

**34SIP je validní**

**35Konec**
