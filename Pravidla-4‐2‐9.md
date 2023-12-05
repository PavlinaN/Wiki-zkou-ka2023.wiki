Pravidla pro validaci SIP, verze 04.02.07

Obsah

[Přehled změn 7](#přehled-změn)

1 [Kontrola, zda je posuzovaný SIP adresář nebo ZIP 8](#__RefNumPara__51629_439631637)

2 [Kontrola, zda lze ZIP rozbalit 8](#__RefHeading___Toc11906_1604854354)

3 [Kontrola, zda ZIP obsahuje právě jeden adresář 8](#__RefHeading___Toc6501_2978758429)

4 [Kontrola, zda SIP obsahuje soubor mets.xml 9](#__RefHeading___Toc14361_189178154)

5 [Kontrola, zda SIP obsahuje mimo podadresář komponenty jiný soubor než mets.xml 9](#__RefHeading___Toc14364_189178154)

6 [Kontrola zda SIP obsahuje pouze jeden podadresář a zda se jmenuje komponenty 9](#__RefHeading___Toc13524_336557719)

7 [Kontrola, zda není použit BOM (Byte Order Mark) 9](#__RefNumPara__51627_439631637_kopie_1)

8 [Zjištění verze NSeSSS dle XML 10](#__RefHeading___Toc14311_2978758429)

9 [Kontrola délky názvu SIP 11](#__RefHeading___Toc47755_1706364036_kopie)

10 [Načtení XML 11](#__RefNumPara__8641_2978758429)

11 [Kontrola, zda je deklarováno kódování (znaková sada) xml dokumentu v UTF-8 12](#__RefNumPara__8711_2978758429)

12 [Kontrola, zda XML obsahuje právě jeden kořenový element \<mets:mets\> 12](#__RefHeading___Toc14319_2978758429)

13 [Element \<mets:mets\> kontroly přítomnosti atributů a jejich hodnot 12](#__RefHeading___Toc14321_2978758429)

13.1 [Kontrola atributu xsi:schemaLocation 12](#__RefHeading___Toc14323_2978758429)

13.2 [Kontrola atributu xmlns:nsesss 13](#__RefHeading___Toc14325_2978758429)

13.3 [Kontrola atributu xmlns:mets 13](#__RefHeading___Toc14327_2978758429)

13.4 [Kontrola atributu xmlns:tp 14](#__RefHeading___Toc18691_2978758429)

13.5 [Kontrola atributu xmlns:xlink 14](#__RefHeading___Toc18693_2978758429)

13.6 [Kontrola atributu LABEL 14](#__RefHeading___Toc18695_2978758429)

13.7 [Kontrola atributu OBJID 15](#__RefHeading___Toc18697_2978758429)

14 [Kontrola zda potomci elementu\<mets:mets\>, kromě elementu \<nssess:jineudaje\> neobsahují atribut xmlns 15](#__RefHeading___Toc14331_2978758429)

15 [Kontrola validity xml dokumentu proti schématům mets.xsd a nsesss.xsd 16](#__RefNumPara__20222_1795861371)

16 [Kontroly podle pravidel uvedených v příloze č. 2, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající 16](#__RefHeading___Toc14335_2978758429)

16.1 [Kontrola zda element \<mets:mets\> obsahuje dceřiný element \<mets:metsHdr\> 17](#__RefNumPara__9296_2978758429)

16.2 [Kontrola atributů v \<mets:metsHdr\> 17](#__RefHeading___Toc18699_2978758429)

16.2.1 [Kontrola atributu LASTMODDATE, zda je v elementu \<mets:metsHdr\> uveden. 17](#__RefNumPara__25021_2009956519)

16.2.2 [Kontrola atributu CREATEDATE, zda je v elementu \<mets:metsHdr\> uveden. 17](#__RefNumPara__25019_2009956519)

16.3 [Kontrola atributu TYPE, že jeho hodnota je „ORGANIZATION" nebo „INDIVIDUAL" 18](#__RefHeading___Toc68423_439631637)

16.4 [Kontrola atributu ROLE, že jeho hodnota je „CREATOR" 18](#__RefHeading___Toc68425_439631637)

16.5 [Kontrola, zda element \<mets:metsHdr\> obsahuje právě jeden dceřiný element \<mets:agent\> s atributy TYPE="ORGANIZATION" a ROLE="CREATOR" 18](#__RefNumPara__25023_2009956519)

16.6 [Kontrola, zda element \<mets:metsHdr\> obsahuje dceřiný element \<mets:agent\> s atributy TYPE="INDIVIDUAL" a ROLE="CREATOR" 18](#__RefNumPara__34767_584926172)

16.7 [Kontrola atributu ID, zda je v elementu \<mets:agent\> uveden a jeho hodnota není prázdný řetězec 19](#__RefNumPara__25025_2009956519)

16.8 [Kontrola, zda element \<mets:name\> obsahuje hodnotu 19](#__RefNumPara__26878_2009956519)

17 [Kontroly logických chyb obsahu xml dokumentu 19](#__RefHeading___Toc14339_2978758429)

17.1 [Kontrola, zda element \<mets:mets\> obsahuje právě jeden dceřiný element \<mets:dmdSec\> 20](#__RefHeading___Toc33975_584926172)

17.2 [Kontrola, zda element \<mets:dmdSec\> obsahuje právě jeden dceřiný element \<mets:mdWrap\> 20](#__RefNumPara__15285_584926172)

17.3 [Element \<mets:mdWrap\> - kontrola přítomnosti atributů a jejich hodnot 20](#__RefHeading___Toc33979_584926172)

17.3.1 [Kontrola atributu MDTYPEVERSION, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "4.0" 20](#__RefHeading___Toc33981_584926172)

17.3.2 [Kontrola atributu OTHERMDTYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "NSESSS" 21](#__RefHeading___Toc27166_2721303823)

17.3.3 [Kontrola atributu MDTYPE, zda je jeho hodnota "OTHER" 21](#__RefHeading___Toc27168_2721303823)

17.3.4 [Kontrola atributu MIMETYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "text/xml" 21](#__RefHeading___Toc28643_2721303823)

17.4 [Kontrola, zda element \<mets:mdWrap\> obsahuje právě jeden dceřiný element \<mets:xmlData\> 22](#__RefHeading___Toc28645_2721303823)

17.5 [Kontrola, zda element \<mets:xmlData\> obsahuje pouze elementy \<nsesss:Dokument\> nebo \<nsesss:Spis\> nebo \<nsesss:Dil\> 22](#__RefNumPara__35337_2057745147)

18 [Kontrola, zda element \<mets:mets\> obsahuje alespoň jeden dceřiný element \<mets:amdSec\> 23](#__RefNumPara__17559_2706622409)

18.1 [Kontrola, zda je atribut ID elementu \<mets:amdSec\> vyplněn 23](#__RefNumPara__17561_2706622409)

18.2 [Kontrola, zda element \<mets:amdSec\> obsahuje právě jeden dceřiný element \<mets:digiprovMD\> 23](#__RefHeading___Toc21297_2706622409)

18.3 [Kontrola, zda element \<mets:digiprovMD\> obsahuje právě jeden dceřiný element \<mets:mdWrap\> 24](#__RefNumPara__13406_1010860644)

18.3.1 [Kontrola atributu MDTYPEVERSION, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "4.0" 24](#__RefNumPara__13408_1010860644)

18.3.2 [Kontrola atributu OTHERMDTYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "TP" 24](#__RefNumPara__13410_1010860644)

18.3.3 [Kontrola atributu MDTYPE, zda je jeho hodnota "OTHER" 25](#__RefNumPara__13412_1010860644)

18.3.4 [Kontrola atributu MIMETYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "text/xml" 25](#__RefNumPara__13414_1010860644)

18.4 [Kontrola, zda je obsažen transakční protokol 26](#__RefNumPara__13416_1010860644)

19 [Kontrola, zda se v \<mets:mets\> vyskytuje element \<mets:fileSec\> 26](#__RefHeading___Toc68431_439631637)

19.1 [Kontrola, zda element \<mets:fileGrp\> obsahuje alespoň jeden element \<mets:file\> 27](#__RefHeading___Toc17060_4091241178)

19.1.1 [Kontrola atributu ID elementu \<mets:file\> 27](#__RefNumPara__16376_1010860644)

19.1.2 [Kontrola atributu DMDID elementu \<mets:file\> 28](#__RefHeading___Toc17064_4091241178)

19.1.3 [Kontrola atributu MIMETYPE elementu \<mets:file\> 28](#__RefHeading___Toc17066_4091241178)

19.1.4 [Kontrola atributu CHECKSUMTYPE elementu \<mets:file\> 29](#__RefHeading___Toc68433_439631637)

19.1.5 [Kontrola atributu CHECKSUM elementu \<mets:file\> 29](#__RefNumPara__30570_2706622409)

19.1.6 [Kontrola atributu SIZE elementu \<mets:file\> 30](#__RefHeading___Toc17072_4091241178)

19.1.7 [Kontrola atributu CREATED elementu \<mets:file\> 30](#__RefNumPara__31351_2706622409)

19.2 [Kontrola, zda element \<mets:file\> obsahuje právě jeden dceřiný element \<mets:FLocat\> 30](#__RefHeading___Toc17076_4091241178)

19.2.1 [Kontrola atributu xlink:type 30](#__RefHeading___Toc17078_4091241178)

19.2.2 [Kontrola atributu xlink:href 31](#__RefHeading___Toc17080_4091241178)

19.2.3 [Kontrola atributu LOCTYPE 31](#__RefHeading___Toc17082_4091241178)

19.3 [Kontrola, zda soubor uvedený v atributu xlink:href elementu FLocat existuje 32](#__RefNumPara__34471_2706622409)

19.4 [Kontrola, zda je na soubor v adresáři komponenty odkazováno v atributu xlink:href některého z elementů \<mets:FLocat\> 32](#__RefHeading___Toc17086_4091241178)

19.5 [Ověření kontrolních součtů souborů 32](#__RefNumPara__36053_2706622409)

19.6 [Ověření, zda je velikost souboru shodná s hodnotou v atributu SIZE 32](#__RefHeading___Toc17090_4091241178)

19.7 [Ověření, zda formát souboru odpovídá mimetype 33](#__RefHeading___Toc17092_4091241178)

20 [Kontrola, zda element \<mets:mets\> obsahuje právě jeden dceřiný element \<mets:structMap\> 33](#__RefHeading___Toc33983_584926172)

20.1 [Kontrola, zda je v elementu \<mets:div\> obsažen atribut DMDID 33](#__RefNumPara__21695_1010860644)

20.2 [Kontrola, zda je v elementu \<mets:div\> obsažen atribut ADMID a jeho hodnoty 34](#__RefHeading___Toc21324_2706622409)

20.3 [Kontrola, zda je v elementu \<mets:div\> obsažen atribut Type a obsahuje přípustnou hodnotu "spisový plán", "věcná skupina", "typový spis", "součást", "dil", "spis", "dokument", "komponenta" 34](#__RefNumPara__21328_2706622409)

20.4 [Kontrola, zda mateřskou entitou elementu \<mets:fprt\> je element \<mets:div\> s atributem Type="komponenta" 35](#__RefHeading___Toc25238_527687288)

20.5 [Kontrola atributu FILEID v elementu \<mets:fptr\> 35](#__RefHeading___Toc17054_4091241178)

21 [Kontrola, zda zanoření elementů v sekci \<mets:structMap\> odpovídá NS. Spisový plán má více věcných skupin. Věcné skupiny maj spisy nebo typové spisy nebo dokumenty. Typové spisy mají díly. Spisy a díly mají dokumenty. Dokumenty mají bin. Komponenty 36](#__RefNumPara__21291_2706622409)

22 [Kontrola, zda element \<nsesss:Dokument\>, jehož předkem je element \<nsesss:Spis\> nebo \<nsesss:Dil\> neobsahuje v sekci \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\> 39](#__RefHeading___Toc68435_439631637)

23 [Porovnání zda část spisového plánu od entity spisový plán po entitu dokument uvedená v sekci \<mets:structMap\> se shoduje s částí spisového plánu uvedeného ve jmenném prostoru nsesss v sekci \<mets:dmdSec\> 39](#__RefHeading___Toc68437_439631637)

24 [Kontrola, zda přiložený soubor uvedený v sekci \<mets:file\> patří do stejné nsesss:Komponenta jako jeho obraz uveden ve strukturální mapě v tagu \<mets:div\> 41](#__RefHeading___Toc53729_1795861371)

25 [Testy obsahu 41](#__RefHeading___Toc19712_1687973178)

25.1 [Kontrola duplicity identifikátorů (včetně zdroje) 42](#__RefHeading___Toc1829_1121532968)

25.2 [Kontrola vyplnění identifikátorů 42](#__RefNumPara__16020_2978758429)

25.3 [Kontrola vyplnění zdroje u \<nsesss:Identifikator\> 42](#__RefNumPara__17921_2978758429)

25.4 [Kontrola vyplnění evidenčního čísla spisu a dokumentu. 43](#__RefHeading___Toc47763_1706364036)

25.5 [Kontrola vyplnění pořadového čísla dokumentu, pod nímž je evidován v elektronickém systému spisové služby 43](#__RefHeading___Toc47765_1706364036)

25.6 [Kontrola vyplnění jména ze jmenného rejstříku 44](#__RefHeading___Toc47769_1706364036)

25.7 [Kontrola ukládací jednotky u analogových dokumentů 44](#__RefNumPara__36744_2057745147)

25.8 [Kontrola umístění u spisu 45](#__RefHeading___Toc23966_527687288)

25.9 [Dokument bez komponent musí být označen jako analogový 45](#__RefNumPara__16443_2978758429)

25.10 [Seskupení obsahující analogový dokument musí mít element \<nsesss:AnalogovyDokument\> s hodnotou ano 46](#__RefHeading___Toc1837_1121532968)

25.11 [Kontrola komponent u digitálního dokumentu 46](#__RefNumPara__66258_439631637)

26 [Kontroly související se skartační lhůtou 47](#__RefHeading___Toc19720_1687973178)

26.1 [Kontrola, zda je u základní entity uveden tag \<nsesss:DataceVyrazeni\> 47](#__RefHeading___Toc53733_1795861371)

26.2 [Kontrola, zda je správně uveden rok skartační operace Dokumentu 48](#__RefHeading___Toc19722_1687973178)

26.3 [Kontrola, zda je správně uveden rok skartační operace Dílu nebo Spisu 48](#__RefNumPara__85019_1786938960)

26.4 [Kontrola, zda nastal rok skartační operace základní entity 49](#__RefHeading___Toc19726_1687973178)

27 [Kontroly související se skartačním řízením 49](#__RefHeading___Toc53735_1795861371)

27.1 [Kontrola, zda jsou vyřešeny konflikty skartačních režimů -- skartační znaky 49](#__RefHeading___Toc19728_1687973178)

27.2 [Kontrola, zda mateřská entita obsahuje skartační režim 50](#__RefHeading___Toc19730_1687973178)

27.3 [Kontrola, zda dokument jako základní entita obsahuje element Vyřízení 51](#__RefHeading___Toc19732_1687973178)

27.4 [Kontrola souslednosti data otevření a uzavření entity 51](#__RefHeading___Toc19734_1687973178)

27.5 [Kontrola použití elementu SkartacniRizeni u základní entity 51](#__RefHeading___Toc19736_1687973178)

27.6 [Kontrola souladu datace elementu SkartacniRizeni vs. RokSkartacniOperace 52](#__RefHeading___Toc19738_1687973178)

27.7 [Kontrola roku skartačního řízení 53](#__RefHeading___Toc19740_1687973178)

27.8 [Kontrola časových údajů Určeného časového období 53](#__RefHeading___Toc19742_1687973178)

27.8.1 [Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:DatumDo\>, potom je jeho hodnota větší než \<nsesss:DatumOd\>. 53](#__RefNumPara__62218_3243952077)

27.8.2 [Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:MesicDo\>, potom je jeho hodnota větší než \<nsesss:MesicOd\>. 54](#__RefNumPara__63003_3243952077)

27.8.3 [Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:RokDo\>, potom je jeho hodnota větší než \<nsesss:RokOd\>. 54](#__RefNumPara__63005_3243952077)

27.9 [Kontrola, zda je Dokument jako základní entita zatříděn 55](#__RefHeading___Toc19746_1687973178)

27.10 [Kontrola vyplnění příjemce u odeslaného dokumentu 55](#__RefHeading___Toc19748_1687973178)

27.10.1 [Pokud existuje element \<nsesss:Vyrizeni\> a obsahuje dětský element \<nsesss:DatumOdeslani\>, pak současně obsahuje i element \<nsesss:Prijemce\>. 56](#__RefNumPara__63011_3243952077)

27.10.2 [Pokud existuje element \<nsesss:Vyrizeni\> a obsahuje dětský element \<nsesss:Prijemce\>, je uveden i element \<nsesss:DatumOdeslani\>. 56](#__RefNumPara__63013_3243952077)

27.11 [Kontrola ověření autentizačních prvků 56](#__RefHeading___Toc19756_1687973178)

27.11.1 [Kontrola přítomnosti strojového zápisu času opatření komponenty (počítačového souboru) elektronickým podpisem, elektronickou značkou nebo časovým razítkem. 56](#__RefNumPara__63023_3243952077)

27.11.2 [Kontrola přítomnosti strojový zápis času ověření elektronického podpisu, elektronické značky nebo časového razítka. 57](#__RefNumPara__63025_3243952077)

27.11.3 [Kontrola přítomnosti strojového zápisu času, k němuž je vztaženo posuzování platnosti elektronického podpisu, elektronické značky nebo časového razítka. 57](#__RefNumPara__63027_3243952077)

27.11.4 [Kontrola souladu rozsahu platnosti certifikátu elektronického podpisu, elektronické značky nebo časového razítka. 57](#__RefNumPara__63029_3243952077)

27.12 [Kontrola vyplnění hodnot názvu 58](#__RefHeading___Toc19760_1687973178)

27.13 [Upozornění na použití prvku neevidence 58](#__RefHeading___Toc19762_1687973178)

27.14 [Kontrola, zda jsou vyřešeny konflikty skartačních režimů -- skartační lhůty 59](#__RefHeading___Toc19764_1687973178)

27.15 [Kontrola spisových znaků v seskupení 59](#__RefHeading___Toc19766_1687973178)

28 [Kontrola spisového znaku 60](#__RefHeading___Toc199151_1622069679)

28.1 [Kontrola vyplnění jednoduchého spisového znaku u věcných skupin 60](#__RefHeading___Toc199153_1622069679)

28.2 [Kontrola plně určeného spisového znaku u věcné skupiny 61](#__RefHeading___Toc199155_1622069679)

28.2.1 [Kontrola spisového znaku u nejvýše postavené věcné skupiny 61](#__RefHeading___Toc26936_4049285487)

28.2.2 [Kontrola spisového znaku dceřiné věcné skupiny 61](#__RefHeading___Toc26938_4049285487)

28.3 [Kontrola struktury spisového znaku u součásti 62](#__RefHeading___Toc199157_1622069679)

28.4 [Kontrola spisového znaku u typového spisu 62](#__RefHeading___Toc199159_1622069679)

28.5 [Kontrola přítomnosti tagu UrcenoProTypovéSpisy 62](#__RefHeading___Toc23968_527687288)

28.6 [Kontrola spisového znaku u základní entity 63](#__RefHeading___Toc199161_1622069679)

28.7 [Kontrola existence křížového odkazu 63](#__RefNumPara__14706_2589438302)

28.8 [Kontrola spisového znaku entit spojených křížovým odkazem 64](#__RefHeading___Toc26425_2995305414)

29 [Kontrola komponent 64](#__RefHeading___Toc31671_2037256604)

29.1 [Pořadí komponent 65](#__RefHeading___Toc31673_2037256604)

29.2 [Pořadí a verze komponenty 65](#__RefHeading___Toc31675_2037256604)

29.3 [Pořadí a druh komponenty 66](#__RefHeading___Toc31677_2037256604)

29.4 [Forma uchování a identifikace Výstupních datových formátů 66](#__RefHeading___Toc31679_2037256604)

29.4.1 [Kontejnerové formáty v SIPUKontejnerovými formáty jsou např. ASiC, FO/ZFO, EML, ISDOCX, ZIP, PDF/A a lze je přidávat do SIP jako samostatnou komponentu s vyznačením formy uchování „*kontejner*" 67](#__RefHeading___Toc25240_527687288)

29.4.2 [Kontrola formy uchování 68](#__RefHeading___Toc25242_527687288)

30 [Validace pro potřeby skartačního řízení 70](#__RefHeading___Toc31655_2721303823)

31 [SIP je validní 71](#__RefNumPara__63037_3243952077)

32 [Konec 71](#__RefNumPara__19244_1687973178)

# Přehled změn

\+-----+-----+----------------------------------------------------------+ \| ve \| da \| popis změn \| \| rze \| tum \| \| +=====+=====+==========================================================+ \| 45 \| \| Výchozí podoba nové verze určené pro validaci SIP podle \| \| \| \| NSeSSS verze 4 \| +-----+-----+----------------------------------------------------------+ \| ‍45 \| \| Zaneseny podněty P. Nimrichtrové \| \| .04 \| \| \| +-----+-----+----------------------------------------------------------+ \| ‍04 \| 1 \| Změna označování verze \| \| .02 \| 5. \| \| \| .02 \| 9. \| Upraveny kontroly do Kontrola zda potomci \| \| \| 2 \| elementu\<mets:mets\>, kromě elementu \| \| \| 023 \| \<nssess:jineudaje\> neobsahují atribut xmlns včetně. \| +-----+-----+----------------------------------------------------------+ \| ‍04 \| 2 \| Přijaty starší změny. Doplněny nové úpravy do kapitoly \| \| .02 \| 2. \| 19.x včetně \| \| .03 \| 9. \| \| \| \| 2 \| \| \| \| 023 \| \| +-----+-----+----------------------------------------------------------+ \| ‍04 \| \| \| \| .02 \| \| \| \| .04 \| \| \| +-----+-----+----------------------------------------------------------+ \| ‍04 \| \| \| \| .02 \| \| \| \| .05 \| \| \| +-----+-----+----------------------------------------------------------+ \| ‍04 \| \| \| \| .02 \| \| \| \| .06 \| \| \| +-----+-----+----------------------------------------------------------+ \| ‍04 \| \| Odstraněny komentáře. Vypořádány změny. \| \| .02 \| \| \| \| .07 \| \| \| +-----+-----+----------------------------------------------------------+ \| ‍04 \| \| Upravena podmínka 25.6 Kontrola vyplnění jména ze \| \| .02 \| \| jmenného rejstříku. \| \| .08 \| \| \| +-----+-----+----------------------------------------------------------+

1.  []{\#__RefNumPara__51629_439631637 .anchor}Kontrola, zda je posuzovaný SIP adresář nebo ZIP

Kontroluje se, zda má posuzovaný SIP podobu adresáře nebo je zabalen metodou ZIP.

Požadavek NSESSS 9.2.11.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Posuzovaný SIP je v pořádku 4 adresář

Posuzovaný SIP je v pořádku 3 ZIP

Posuzovaný SIP má chyba 400110 Předložený SIP nemá 32 jinou podobu podobu adresáře nebo ZIP  
balíku.

1.  []{\#__RefHeading___Toc11906_1604854354 .anchor}Kontrola, zda lze ZIP rozbalit

Kontroluje se, zda je došlý soubor typu zip. Zároveň se kontroluje, zda přípona souboru odpovídá formátu.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

ZIP se podařilo v pořádku 3 rozbalit

ZIP se nepodařilo chyba 400120 Soubor ZIP se nepodařilo 32 rozbalit rozbalit.

1.  []{\#__RefHeading___Toc6501_2978758429 .anchor}Kontrola, zda ZIP obsahuje právě jeden adresář

Požadavek NSESSS 9.2.11.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Zip po rozbalení v pořádku 4 obsahuje v kořeni  
právě jeden adresář,  
jehož jméno je  
shodné s názvem ZIP  
souboru

Zip po rozbalení chyba 400130 Obsah zip souboru není 32 neobsahuje právě v jediném adresáři.  
jeden adresář

Zip po rozbalení chyba 400140 Jméno root adresáře v zip 32 obsahuje v kořeni souboru musí být shodné  
právě jeden adresář, se jménem zip souboru až  
jehož jméno není na extenzi. Není tomu  
shodné s názvem ZIP tak.  
souboru

1.  []{\#__RefHeading___Toc14361_189178154 .anchor}Kontrola, zda SIP obsahuje soubor mets.xml

Požadavek NSESSS 9.2.6.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

SIP obsahuje v pořádku 5 mets.xml

SIP neobsahuje chyba 400150 Soubor mets.xml na 32 mets.xml očekávaném místě nebyl  
nalezen.

1.  []{\#__RefHeading___Toc14364_189178154 .anchor}Kontrola, zda SIP obsahuje mimo podadresář komponenty jiný soubor než mets.xml

Požadavek NSESSS 9.2.10.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

SIP neobsahuje mimo v pořádku 6 podadresář  
komponenty jiný  
soubor než mets.xml

SIP obsahuje mimo chyba 400160 Na adresářové úrovni 32 podadresář souboru mets.xml je jiný  
komponenty jiný soubor nežli mets.xml.  
soubor než mets.xml

1.  []{\#__RefHeading___Toc13524_336557719 .anchor}Kontrola zda SIP obsahuje pouze jeden podadresář a zda se jmenuje komponenty

Požadavek NSESSS 9.2.10.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

SIP neobsahuje žádný v pořádku 7 podadresář

SIP obsahuje právě v pořádku 7 jeden podadresář  
komponenty

SIP obsahuje jiný chyba 400170 Na adresářové úrovni 32 podadresář než souboru mets.xml je jiný  
komponenty adresář nežli komponenty.

1.  []{\#__RefNumPara__51627_439631637_kopie_1 .anchor}Kontrola, zda není použit BOM (Byte Order Mark)

Dle NSeSSS je znakovou sadou souboru XML Unicode/UCS v kódování UTF 8 bez BOM (Byte order mark). Ověřuje se, zda soubor nezačíná skvencí bytů 0xEF 0xBB 0xBF (UTF-8), 0xFE 0xFF (UTF-16 big endian) nebo 0xFF 0xFE (UTF-16 little endian).

Požadavek NSESSS 9.2.9.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Nenalezen BOM v pořádku 8

Nalezen BOM chyba 400310 Nalezen BOM (Byte Order 32 Mark). Dle NSeSSS  
(požadavek 9.2.9 ) je  
znakovou sadou souboru  
XML Unicode/UCS v  
kódování UTF 8 bez BOM.

1.  []{\#__RefHeading___Toc14311_2978758429 .anchor}Zjištění verze NSeSSS dle XML

Zjišťuje se, zda je zaslaný SIP vytvořený dle verze 2, 3 či 4 NSESSS. Zjišťuje se výskyt řetězce xmlns:nsesss="<http://www.mvcr.cz/nses>ss/v1", xmlns:nsesss="<http://www.mvcr.cz/nsesss/v2>", xmlns:nsesss="http://www.mvcr.cz/nsesss/v3" v elementu \<mets:mets\> nebo xmlns:nsesss="http://www.mvcr.cz/nsesss/v4".

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

```
                                             chyba     400400   Nepodařilo se načíst      32
                                                                mets.xml jako textový     
                                                                soubor.                   

                                             chyba     400410   mets.xml neobsahuje       32
                                                                element \<mets:mets\>.    
```

XML obsahuje řetězec chyba 400420 SIP je vytvořen dle verze 32 xmlns:nsesss="http://www.mvcr.cz/nsesss/v1" 1 NSESSS, což není  
přípustné.

XML obsahuje řetězec chyba 400430 SIP je vytvořen dle verze 32 xmlns:nsesss="http://www.mvcr.cz/nsesss/v2" 2 NSeSSS (VMV 64/2012),  
což není přípustné. Od 4. 7. 2018 musí být SIP  
tvořen dle aktuální verze NSeSSS (VMV 57/2017) nebo MV 42/2023).

XML obsahuje řetězec v pořádku Kontroly xmlns:nsesss="http://www.mvcr.cz/nsesss/v3" pokračují podle pravidel podle VMV 57/2017

XML obsahuje řetězec v pořádku 9 xmlns:nsesss="http://www.mvcr.cz/nsesss/v4"

## XML neobsahuje řetězec chyba 400440 Nepodařilo se zjistit 32 xmlns:nsesss="http://www.mvcr.cz/nsesss/v1", verzi NSeSSS xmlns:nsesss="http://www.mvcr.cz/nsesss/v2", xmlns:nsesss="http://www.mvcr.cz/nsesss/v3" ani řetězec xmlns:nsesss="http://www.mvcr.cz/nsesss/v4"

1.  []{\#__RefHeading___Toc47755_1706364036_kopie .anchor}Kontrola délky názvu SIP

Kontrola názvu SIP, že obsahuje pouze pouze písmena latinské abecedy bez diakritiky, čísla a znaky „_" (podtržítko) a „--" (pomlčka) a jeho délka nepřekročí 64 znaků.

Požadavek NSESSS 9.2.12.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Název je kratší než v pořádku 10 65 znaků a  
neobsahuje znaky s  
diakritikou

Název je delší než chyba 400180 Délka názvu SIP je delší 32 64 znaků než povolených 64 znaků  
(NSESSS 9.2.12).

Zip obsahuje znaky s chyba 400190 Jméno názvu SIP obsahuje 32 diakritikou nepovolené znaky.

1.  []{\#__RefNumPara__8641_2978758429 .anchor}Načtení XML

Spolu s načtením dojde k validaci proti XSD. Pokud je ve schemaLocation správný odkaz, použijí se soubory z lokálního disku. V opačném případě se pokusí načíst soubory z odkazů.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

XML načteno v pořádku 11

## XML se nepodařilo chyba 400450 Nepodařilo se načíst xml 32 načíst z důvodu z důvodu chybné struktury chybné struktury XML xml.

1.  []{\#__RefNumPara__8711_2978758429 .anchor}Kontrola, zda je deklarováno kódování (znaková sada) xml dokumentu v UTF-8

Požadavek 9.2.9

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Deklarováno kódování v pořádku 12 UTF-8

Deklarováno je jiné chyba 400210 V dokumentu je 32 kódování než UTF-8 deklarována jiná znaková  
sada než UTF8.

1.  []{\#__RefHeading___Toc14319_2978758429 .anchor}Kontrola, zda XML obsahuje právě jeden kořenový element \<mets:mets\>

Požadavek NSESSS, příloha 2

Pakliže jde o elektronicky podepsaný XML soubor, posuzuje se až obsah elementu \<ds:Object\>.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

XML obsahuje v pořádku 13 kořenový element  
\<mets:mets\>

## XML neobsahuje chyba 410010 SIP XML neobsahuje 32 kořenový element element \<mets:mets\> \<mets:mets\>

1.  []{\#__RefHeading___Toc14321_2978758429 .anchor}Element \<mets:mets\> kontroly přítomnosti atributů a jejich hodnot

Kapitola obsahuje testy atributů elementu \<mets:mets\>. Kompletní testování může skončit dvěma výsledky a zahajuje se testem 13.1 Kontrola atributu xsi:schemaLocation.

1.  []{\#__RefHeading___Toc14323_2978758429 .anchor}Kontrola atributu xsi:schemaLocation

Dle přílohy NSESSS č. 2, bod 1.1. má být hodnota atributu:

"<http://www.loc.gov/METS/> <http://www.loc.gov/standards/mets/mets.xsd>

<http://www.mvcr.cz/nsesss/v4> <https://www.mvcr.cz/nsesss/v4/nsesss.xsd>

http://www.mvcr.cz/nsesss/2023/log <https://www.mvcr.cz/nsesss/v4/nsesss-TrP.xsd>"

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

SchemaLocation v pořádku 13.2 odpovídá výše  
uvedeným zněním

SchemaLocation se chyba 410030 Atribut xsi:schemaLocation je v elementu 32 liší. \<mets:mets\> uveden, ale jeho hodnota není  
rovna "http://www.loc.gov/METS/  
http://www.loc.gov/standards/mets/mets.xsd  
http://www.mvcr.cz/nsesss/v4  
http://www.mvcr.cz/nsesss/v4/nsesss.xsd  
http://www.mvcr.cz/nsesss/2023/log  
https://www.mvcr.cz/nsesss/v4/nsesss-TrP.xsd"

## SchemaLocation není chyba 410020 Atribut xsi:schemaLocation není v elementu 32 uvedeno \<mets:mets\> uveden

1.  []{\#__RefHeading___Toc14325_2978758429 .anchor}Kontrola atributu xmlns:nsesss

Atribut má mít hodnotu "[http://www.mvcr.cz/nsesss/v4](https://www.mvcr.cz/nsesss/v4)".

Požadavek NSESSS, příloha č. 2, bod 1.1.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Atribut má hodnotu v pořádku 13.3 "https://www.mvcr.cz/nsesss/v4"

Atribut má jinou hodnotu chyba 410050 Atribut xmlns:nsesss je uveden, 32 ale nemá hodnotu  
"http://www.mvcr.cz/nsesss/v4"

Atribut není uveden chyba 410040 Atribut xmlns:nsesss není v 32 elementu \<mets:mets\> uveden.

1.  []{\#__RefHeading___Toc14327_2978758429 .anchor}Kontrola atributu xmlns:mets

Atribut má mít hodnotu "<http://www.loc.gov/METS/>".

Požadavek NSESSS, příloha č. 2, bod 1.1.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Atribut má hodnotu v pořádku 13.4 "http://www.loc.gov/METS/"

Atribut má jinou hodnotu chyba 410070 Atribut xmlns:mets je uveden, 32 ale nemá hodnotu  
"http://www.loc.gov/METS/"

Atribut není uveden chyba 410060 Atribut xmlns:mets není v 32 elementu \<mets:mets\> uveden.

1.  []{\#__RefHeading___Toc18691_2978758429 .anchor}Kontrola atributu xmlns:tp

Atribut má mít hodnotu " <http://www.mvcr.cz/nsesss/2023/log>".

Požadavek NSESSS, příloha č. 2bod 1.1.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Atribut má hodnotu v pořádku 13.5 "http://www.w3.org/2001/XMLSchema-instance"

Atribut má jinou hodnotu chyba 410150 Atribut xmlns:tp je uveden, ale nemá 32 hodnotu  
"http://www.mvcr.cz/nsesss/2023/log"

## Atribut není uveden chyba 410140 Atribut xmlns:tp není v elementu 32 \<mets:mets\> uveden.

1.  []{\#__RefHeading___Toc18693_2978758429 .anchor}Kontrola atributu xmlns:xlink

Atribut má mít hodnotu "<http://www.w3.org/1999/xlink>".

Požadavek NSESSS, příloha č. 2,bod 1.1.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Atribut má hodnotu v pořádku 13.6 "http://www.w3.org/1999/xlink"

Atribut má jinou hodnotu chyba 410110 Atribut xmlns:xlink je uveden, ale 32 nemá hodnotu  
"http://www.w3.org/1999/xlink"

## Atribut není uveden chyba 410100 Atribut xmlns:xlink není v 32 elementu \<mets:mets\> uveden.

1.  []{\#__RefHeading___Toc18695_2978758429 .anchor}Kontrola atributu LABEL

Atribut má mít hodnotu „Datový balíček pro provedení skartačního řízení" nebo "Datový balíček pro předávání dokumentů a jejich metadat do archivu" . Požadavek NSESSS, příloha č. 2, bod 1.1.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Atribut má hodnotu v pořádku 13.7 "Datový balíček pro  
předávání dokumentů  
a jejich metadat do  
archivu"

Atribut má hodnotu v pořádku 13.7 „Datový balíček pro  
provedení  
skartačního řízení"  
a jedná o posouzení  
SIPu pro skartační  
řízení

Atribut má hodnotu chyba 410180 SIP je kontrolován jako 32 „Datový balíček pro SIP pro předání do  
provedení archivu, podle hodnoty  
skartačního řízení" atributu LABEL je to  
a jedná se o předání skartační SIP  
do archivu (LABEL="Datový balíček  
pro provedení skartačního řízení").

Atribut má jinou chyba 410170 Atribut LABEL je uveden, 32 hodnotu ale nemá hodnotu „Datový  
balíček pro provedení  
skartačního řízení" nebo "Datový balíček pro  
předávání dokumentů a  
jejich metadat do  
archivu"

## Atribut není uveden chyba 410160 Atribut LABEL není v 32 elementu \<mets:mets\> uveden.

1.  []{\#__RefHeading___Toc18697_2978758429 .anchor}Kontrola atributu OBJID

OBJID identifikuje balíček SIP. Jde o jedinečný identifikátor balíčku v rámci původce. Jeho konstrukce není předepsána.

Požadavek NSESSS, příloha č. 2, bod 1.1.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Atribut je uveden a v pořádku 14 jeho hodnota není  
prázdná

Atribut je uveden, chyba 410210 Atribut OBJID je uveden, 32 ale jeho hodnota je ale jeho hodnota je  
prázdná prázdná.

Atribut není uveden chyba 410200 Atribut OBJID není v 32 elementu \<mets:mets\>  
uveden.

1.  []{\#__RefHeading___Toc14331_2978758429 .anchor}Kontrola zda potomci elementu\<mets:mets\>, kromě elementu \<nssess:jineudaje\> neobsahují atribut xmlns

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Potomci elementu v pořádku 15 \<mets:mets\>, kromě  
elementu  
\<nssess:jineudaje\>,  
neobsahují atribut  
xmlns

Alespoň jeden potomek chyba 410500 Element *jmenoElementu* 32 elementu \<mets:mets\>, nesmí obsahovat atribut  
kromě elementu xmlns.  
\<nssess:jineudaje\>,  
obsahuje atribut xmlns

1.  []{\#__RefNumPara__20222_1795861371 .anchor}Kontrola validity xml dokumentu proti schématům mets.xsd a nsesss.xsd

\+-------------------+-----+-----+-------------------------+-----------+ \| *výsledek* \| *st \| \* \| vypsané hlášení \| ná \| \| \| av \| kód \| \| sledující \| \| \| \| sta \| \| krok* \| \| \| \| vu\* \| \| \| +-------------------+-----+-----+-------------------------+-----------+ \| XML dokument je \| v \| \| \| 16 \| \| validní vůči xsd \| p \| \| \| \| \| schématům \| ořá \| \| \| \| \| \| dku \| \| \| \| +-------------------+-----+-----+-------------------------+-----------+ \| XML dokument není \| ch \| 417 \| Text hlášení poskytne \| 32 \| \| validní vůči xsd \| yba \| 010 \| Microsoft validátor a \| \| \| schématům \| \| \| liší se případ od \| \| \| \| \| \| případu. \| \| +-------------------+-----+-----+-------------------------+-----------+ \| Upozornění během \| u \| 417 \| Text hlášení poskytne \| 16 \| \| validace XML \| poz \| 015 \| Microsoft validátor a \| \| \| dokumentu vůči \| orn \| \| liší se případ od \| \| \| xsd schématům \| ění \| \| případu. \| \| +-------------------+-----+-----+-------------------------+-----------+ \| Digitální podpis \| ch \| 417 \| Text hlášení poskytne \| 32 \| \| XML dokument není \| yba \| 030 \| Microsoft validátor a \| \| \| validní vůči xsd \| \| \| liší se případ od \| \| \| schématům \| \| \| případu. \| \| +-------------------+-----+-----+-------------------------+-----------+ \| Upozornění během \| u \| 417 \| Text hlášení poskytne \| 32 \| \| validace \| poz \| 040 \| Microsoft validátor a \| \| \| digitálního \| orn \| \| liší se případ od \| \| \| podpisu XML \| ění \| \| případu. \| \| \| dokumentu vůči \| \| \| \| \| \| xsd schématům \| \| \| \| \| +-------------------+-----+-----+-------------------------+-----------+ \| Time out při \| ch \| 417 \| Time out při kontrole v \| 32 \| \| kontrole v \| yba \| 020 \| alidity xml \| \| \| alidity xml \| \| \| \| \| \| \| \| \| dokumentu proti \| \| \| dokumentu proti \| \| \| schématům mets.xsd a \| \| \| schématům \| \| \| nsesss.xsd \| \| \| mets.xsd a \| \| \| \| \| \| nsesss.xsd \| \| \| \| \| +-------------------+-----+-----+-------------------------+-----------+

1.  []{\#__RefHeading___Toc14335_2978758429 .anchor}Kontroly podle pravidel uvedených v příloze č. 2, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající

Kapitola obsahuje podle pravidel uvedených v příloze č. 3, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající. Kompletní testování může skončit dvěma výsledky a zahajuje se testem 16.1 Kontrola zda element \<mets:mets\> obsahuje dceřiný element \<mets:metsHdr\>.

1.  []{\#__RefNumPara__9296_2978758429 .anchor}Kontrola zda element \<mets:mets\> obsahuje dceřiný element \<mets:metsHdr\>

Požadavek NSESSS, příloha 2, bod 1.2.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

\<mets:metsHdr\> je v pořádku 16.2.1 obsažen

\<mets:metsHdr\> chyba 420010 Element\<mets:mets\>neobsahuje 32 není obsažen dceřiný element  
\<mets:metsHdr\>.

1.  []{\#__RefHeading___Toc18699_2978758429 .anchor}Kontrola atributů v \<mets:metsHdr\>

Požadavek NSESSS, příloha 2, bod 1.2.

1.  []{\#__RefNumPara__25021_2009956519 .anchor}Kontrola atributu LASTMODDATE, zda je v elementu \<mets:metsHdr\> uveden.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Atribut LASTMODDATE v pořádku 16.2.2 je v elementu  
\<mets:metsHdr\>  
uveden a datum je  
validní dle normy  
ISO 8601

Atribut LASTMODDATE chyba 421010 Atribut LASTMODDATE není 32 není v elementu v elementu  
\<mets:metsHdr\> \<mets:metsHdr\> uveden.  
uveden.

1.  []{\#__RefNumPara__25019_2009956519 .anchor}Kontrola atributu CREATEDATE, zda je v elementu \<mets:metsHdr\> uveden.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Atribut CREATEDATE v pořádku 16.3 je v elementu  
\<mets:metsHdr\>  
uveden a datum je  
validní dle normy  
ISO 8601

## Atribut CREATEDATE chyba 421030 Atribut CREATEDATE není v 32 není v elementu elementu \<mets:metsHdr\> \<mets:metsHdr\> uveden. uveden.

1.  []{\#__RefHeading___Toc68423_439631637 .anchor}Kontrola atributu TYPE, že jeho hodnota je „ORGANIZATION" nebo „INDIVIDUAL"

Požadavek NSESSS, příloha 2, bod 1.3.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

V elementu v pořádku 16.4 \<mets:agent\> je  
hodnota atributu  
TYPE rovna  
„ORGANIZATION" nebo  
„INDIVIDUAL".

V elementu chyba 422030 V elementu \<mets:agent\> 32 \<mets:agent\> není hodnota atributu  
hodnota atributu TYPE rovna ani  
TYPE není „ORGANIZATION" ani nebo  
„ORGANIZATION" nebo „INDIVIDUAL".  
„INDIVIDUAL".

1.  []{\#__RefHeading___Toc68425_439631637 .anchor}Kontrola atributu ROLE, že jeho hodnota je „CREATOR"

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

V elementu v pořádku 16.5 \<mets:agent\> je  
hodnota atributu  
ROLE rovna  
„CREATOR".

V elementu chyba 422040 V elementu \<mets:agent\> 32 \<mets:agent\> hodnota atributu ROLE  
hodnota atributu není rovna „CREATOR".  
ROLE není rovna  
„CREATOR".

1.  []{\#__RefNumPara__25023_2009956519 .anchor}Kontrola, zda element \<mets:metsHdr\> obsahuje právě jeden dceřiný element \<mets:agent\> s atributy TYPE="ORGANIZATION" a ROLE="CREATOR"

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Element v pořádku 16.6 \<mets:metsHdr\>  
obsahuje dceřiný  
element  
\<mets:agent\> s  
atributy  
TYPE="ORGANIZATION a  
ROLE=CREATOR

## Element chyba 422010 Element \<mets:metsHdr\> 32 \<mets:metsHdr\> neobsahuje dceřiný neobsahuje dceřiný element \<mets:agent\> s element atributy \<mets:agent\> s TYPE="ORGANIZATION a atributy ROLE=CREATOR TYPE="ORGANIZATION a ROLE=CREATOR

1.  []{\#__RefNumPara__34767_584926172 .anchor}Kontrola, zda element \<mets:metsHdr\> obsahuje dceřiný element \<mets:agent\> s atributy TYPE="INDIVIDUAL" a ROLE="CREATOR"

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Element v pořádku 16.7 \<mets:metsHdr\>  
obsahuje dceřiný  
element  
\<mets:agent\> s  
atributy  
TYPE="INDIVIDUAL" a  
ROLE="CREATOR"

Element chyba 422020 Element \<mets:metsHdr\> 32 \<mets:metsHdr\> neobsahuje dceřiný  
neobsahuje dceřiný element \<mets:agent\> s  
element atributy  
\<mets:agent\> s TYPE="INDIVIDUAL" a  
atributy ROLE="CREATOR"  
TYPE="ORGANIZATION" a  
ROLE="CREATOR"

1.  []{\#__RefNumPara__25025_2009956519 .anchor}Kontrola atributu ID, zda je v elementu \<mets:agent\> uveden a jeho hodnota není prázdný řetězec

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Atribut ID je v v pořádku 16.8 elementu  
\<mets:agent\>  
uveden

Atribut ID není v chyba 422050 V elementu \<mets:agent\> 32 elementu není uveden atribut ID  
\<mets:agent\> nebo jeho hodnota je  
uveden. prázdný řetězec

1.  []{\#__RefNumPara__26878_2009956519 .anchor}Kontrola, zda element \<mets:name\> obsahuje hodnotu

Element \<mets:name\> je dle NSESSS povinný a jako takový by měl obsahovat neprázdnou hodnotu.

Požadavek NSESSS, příloha 2, bod 1.4.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Obsah elementu v pořádku 17.1 \<mets:name\>  
obsahuje hodnotu.

## Obsah elementu chyba 422060 Element \<mets:name\> 32 \<mets:name\> je není uveden nebo obsahuje prázdný prázdnou hodnotu.

1.  []{\#__RefHeading___Toc14339_2978758429 .anchor}Kontroly logických chyb obsahu xml dokumentu

Kapitola obsahuje kontroly podle pravidel uvedených v příloze č. 2, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající. Kompletní testování může skončit dvěma výsledky a zahajuje se testem [20](#__RefHeading___Toc33975_584926172)

1.  []{\#__RefHeading___Toc33975_584926172 .anchor}Kontrola, zda element \<mets:mets\> obsahuje právě jeden dceřiný element \<mets:dmdSec\>

Požadavek NSESSS, příloha 2, bod 1.6.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Element v pořádku 17.2 \<mets:mets\>  
obsahuje jeden  
dceřiný element  
\<mets:dmdSec\>

Element chyba 423010 Element \<mets:mets\> 32 \<mets:mets\> neobsahuje dceřiný  
neobsahuje dceřiný element \<mets:dmdSec\>. element  
\<mets:dmdSec\>.

## Element chyba 423020 Element \<mets:mets\> 32 \<mets:mets\> obsahuje více než jeden obsahuje více než dceřiný element jeden dceřiný \<mets:dmdSec\>. element \<mets:dmdSec\>.

1.  []{\#__RefNumPara__15285_584926172 .anchor}Kontrola, zda element \<mets:dmdSec\> obsahuje právě jeden dceřiný element \<mets:mdWrap\>

Požadavek NSESSS, příloha 2, bod 1.6.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Element v pořádku 17.3.1 \<mets:dmdSec\>  
obsahuje jeden  
dceřiný element  
\<mets:mdWrap\>

Element chyba 424000 Element \<mets:dmdSec\> 32 \<mets:dmdSec\> neobsahuje dceřiný  
neobsahuje dceřiný element \<mets:mdWrap\>.  
element  
\<mets:mdWrap\>.

## ‍Element chyba 424010 Element \<mets:dmdSec\> 32 \<mets:dmdSec\> obsahuje více než jeden obsahuje více než dceřiný element jeden dceřiný \<mets:mdWrap\>. element \<mets:mdWrap\>

1.  []{\#__RefHeading___Toc33979_584926172 .anchor}Element \<mets:mdWrap\> - kontrola přítomnosti atributů a jejich hodnot

Požadavek NSESSS, příloha 2, bod 1.7.

1.  []{\#__RefHeading___Toc33981_584926172 .anchor}Kontrola atributu MDTYPEVERSION, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "4.0"

výsledek stav kód vypsané hlášení následující stavu krok

Atribut v pořádku 17.3.2 MDTYPEVERSION je v  
elementu  
\<mets:mdWrap\>  
uveden a jeho  
hodnota je "4.0"

Atribut chyba 424020 Atribut MDTYPEVERSION 32 MDTYPEVERSION není v není v elementu  
elementu \<mets:mdWrap\> uveden.  
\<mets:mdWrap\>  
uveden.

## Atribut chyba 424030 Atribut MDTYPEVERSION je 32 MDTYPEVERSION je v v elementu elementu \<mets:mdWrap\> uveden, \<mets:mdWrap\> ale jeho hodnota není uveden, ale jeho rovna "4.0". hodnota není rovna "4.0".

1.  []{\#__RefHeading___Toc27166_2721303823 .anchor}Kontrola atributu OTHERMDTYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "NSESSS"

výsledek stav kód vypsané hlášení následující stavu krok

Atribut OTHERMDTYPE v pořádku 17.3.3 je v elementu  
\<mets:mdWrap\>  
uveden a jeho  
hodnota je  
"NSESSS"

Atribut OTHERMDTYPE chyba 424040 Atribut OTHERMDTYPE není 32 není v elementu v elementu  
\<mets:mdWrap\> \<mets:mdWrap\> uveden.  
uveden.

## Atribut OTHERMDTYPE chyba 424050 Atribut OTHERMDTYPE je v 32 je v elementu elementu \<mets:mdWrap\> \<mets:mdWrap\> uveden, ale jeho hodnota uveden, ale jeho není rovna "NSESSS". hodnota není rovna "NSESSS".

1.  []{\#__RefHeading___Toc27168_2721303823 .anchor}Kontrola atributu MDTYPE, zda je jeho hodnota "OTHER"

výsledek stav kód vypsané hlášení následující stavu krok

Atribut MDTYPE je v v pořádku 17.3.4 elementu  
\<mets:mdWrap\>  
uveden a jeho hodna  
je "OTHER"

‍Atribut MDTYPE není chyba 424060 Atribut MDTYPE není v 32 v elementu elementu \<mets:mdWrap\>  
\<mets:mdWrap\> uveden.  
uveden

Atribut MDTYPE je v chyba 424070 Atribut MDTYPE je v 32 elementu elementu \<mets:mdWrap\>  
\<mets:mdWrap\> uveden, ale jeho hodnota  
uveden, ale jeho není rovna "OTHER".  
hodnota není rovna  
"OTHER".

1.  []{\#__RefHeading___Toc28643_2721303823 .anchor}Kontrola atributu MIMETYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "text/xml"

výsledek stav kód vypsané hlášení následující stavu krok

Atribut MIMETYPE je v pořádku 17.4 v elementu  
\<mets:mdWrap\>  
uveden a jeho  
hodnota je  
"text/xml"

Atribut MIMETYPE chyba 424080 Atribut MIMETYPE není v 32 není v elementu elementu \<mets:mdWrap\>  
\<mets:mdWrap\> uveden.   
uveden.

## Atribut MIMETYPE je chyba 424090 Atribut MIMETYPE je v 32 v elementu elementu \<mets:mdWrap\> \<mets:mdWrap\> uveden, ale jeho hodnota uveden, ale jeho není rovna "text/xml". hodnota není rovna "text/xml".

1.  []{\#__RefHeading___Toc28645_2721303823 .anchor}Kontrola, zda element \<mets:mdWrap\> obsahuje právě jeden dceřiný element \<mets:xmlData\>

Požadavek NSESSS, příloha 2, bod 1.8.

výsledek stav kód vypsané hlášení následující stavu krok

Element v pořádku 17.5 \<mets:mdWrap\>  
obsahuje jeden  
dceřiný element  
\<mets:xmlData\>.

Element chyba 425000 Element \<mets:mdWrap\> 32 \<mets:mdWrap\> neobsahuje dceřiný  
neobsahuje dceřiný element \<mets:xmlData\>. element  
\<mets:xmlData\>.

‍Element chyba 425010 Element \<mets:mdWrap\> 32 \<mets:mdWrap\> obsahuje více než jeden  
obsahuje více než dceřiný element  
jeden dceřiný \<mets:xmlData\>.  
element  
\<mets:xmlData\>.

1.  []{\#__RefNumPara__35337_2057745147 .anchor}Kontrola, zda element \<mets:xmlData\> obsahuje pouze elementy \<nsesss:Dokument\> nebo \<nsesss:Spis\> nebo \<nsesss:Dil\>

Požadavek NSESSS, bod 1.4; příloha 2, bod 1.8.

Výsledek stav kód vypsané hlášení následující stavu krok

Element v pořádku 18 \<mets:xmlData\>  
neobsahuje jiný typ  
dceřiného elementu,  
než je  
\<nsesss:Dokument\>  
nebo \<nsesss:Spis\>  
nebo \<nsesss:Dil\>.

Element chyba 425020 Element \<mets:xmlData\> 32 \<mets:xmlData\> obsahuje jiný typ  
obsahuje jiný typ elementu, než je element  
elementu, než je typu \<nsesss:Dokument\>, element typu \<nsesss:Spis\> nebo  
\<nsesss:Dokument\>, \<nsesss:Dil\>.  
\<nsesss:Spis\> nebo  
\<nsesss:Dil\>.

1.  []{\#__RefNumPara__17559_2706622409 .anchor}Kontrola, zda element \<mets:mets\> obsahuje alespoň jeden dceřiný element \<mets:amdSec\>

Požadavek NSESSS, příloha 2, bod 1.9

Výsledek stav kód vypsané hlášení následující stavu krok

Element v pořádku 18.1 \<mets:mets\>  
obsahuje alespoň  
jeden dceřiný  
element  
\<mets:amdSec\>.

Element chyba 430010 Element \<mets:mets\> 32 \<mets:mets\> neobsahuje dceřiný  
neobsahuje dceřiný element \<mets:amdSec\>.  
element  
\<mets:amdSec\>.

1.  []{\#__RefNumPara__17561_2706622409 .anchor}Kontrola, zda je atribut ID elementu \<mets:amdSec\> vyplněn

Výsledek stav kód vypsané hlášení následující stavu krok

Atribut ID TAGu v pořádku 18.2 \<mets:amdSec\> je  
vyplněn.

Atribut ID TAGu chyba 430020 Atribut ID elementu 32 \<mets:amdSec\> \<mets:amdSec\> chybí  
chybí nebo není nebo není vyplněn.  
vyplněn.

1.  []{\#__RefHeading___Toc21297_2706622409 .anchor}Kontrola, zda element \<mets:amdSec\> obsahuje právě jeden dceřiný element \<mets:digiprovMD\>

Požadavek NSESSS, příloha 2, bod 1.10

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Element v pořádku 18.3 \<mets:amdSec\>  
obsahuje dceřiný  
element  
\<mets:digiprovMD\>.

Element chyba 431010 Element \<mets:amdSec\> 32 \<mets:amdSec\> neobsahuje dceřiný  
neobsahuje dceřiný element  
element \<mets:digiprovMD\>.  
\<mets:digiprovMD\>.

Element chyba 431020 Element \<mets:amdSec\> 32 \<mets:amdSec\> obsahuje více než jeden  
obsahuje více než dceřiný element  
jeden dceřiný element \<mets:digiprovMD\>.  
\<mets:digiprovMD\>.

1.  []{\#__RefNumPara__13406_1010860644 .anchor}Kontrola, zda element \<mets:digiprovMD\> obsahuje právě jeden dceřiný element \<mets:mdWrap\>

Požadavek NSESSS, příloha 2, bod 1.11

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Element v pořádku 18.3.1 \<mets:digiprovMD\>  
obsahuje jeden  
dceřiný element  
\<mets:mdWrap\>.

Element chyba 432000 Element 32 \<mets:digiprovMD\> \<mets:digiprovMD\>  
neobsahuje dceřiný neobsahuje dceřiný  
element element \<mets:mdWrap\>. \<mets:mdWrap\>.

‍Element chyba 432010 Element 32 \<mets:digiprovMD\> \<mets:digiprovMD\>  
obsahuje více než obsahuje více než jeden  
jeden dceřiný element dceřiný element  
\<mets:mdWrap\>. \<mets:mdWrap\>.

1.  []{\#__RefNumPara__13408_1010860644 .anchor}Kontrola atributu MDTYPEVERSION, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "4.0"

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Atribut v pořádku 18.3.2 MDTYPEVERSION je v  
elementu  
\<mets:mdWrap\>  
uveden a jeho  
hodnota je "4.0".

Atribut chyba 432020 Atribut MDTYPEVERSION 32 MDTYPEVERSION není v není v elementu  
elementu \<mets:mdWrap\> uveden.   
\<mets:mdWrap\>  
uveden.

Atribut chyba 432030 Atribut MDTYPEVERSION je 32 MDTYPEVERSION je v v elementu  
elementu \<mets:mdWrap\> uveden,  
\<mets:mdWrap\> ale jeho hodnota není  
uveden, ale jeho rovna "4.0".  
hodnota není rovna  
"4.0".

1.  []{\#__RefNumPara__13410_1010860644 .anchor}Kontrola atributu OTHERMDTYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "TP"

Výsledek stav kód vypsané hlášení následující stavu krok

Atribut OTHERMDTYPE v pořádku 18.3.3 je v elementu  
\<mets:mdWrap\>  
uveden a jeho  
hodnota je "TP".

Atribut OTHERMDTYPE chyba 432040 Atribut OTHERMDTYPE není 32 není v elementu v elementu  
\<mets:mdWrap\> \<mets:mdWrap\> uveden.   
uveden.

## Atribut OTHERMDTYPE chyba 432050 Atribut OTHERMDTYPE je v 32 je v elementu elementu \<mets:mdWrap\> \<mets:mdWrap\> uveden, ale jeho hodnota uveden, ale jeho není rovna "TP".  hodnota není rovna "TP".

1.  []{\#__RefNumPara__13412_1010860644 .anchor}Kontrola atributu MDTYPE, zda je jeho hodnota "OTHER"

Výsledek stav kód vypsané hlášení následující stavu krok

Atribut MDTYPE je v v pořádku 18.3.4 elementu  
\<mets:mdWrap\>  
uveden a jeho hodna  
je "OTHER".

‍Atribut MDTYPE není chyba 432060 Atribut MDTYPE není v 32 v elementu elementu \<mets:mdWrap\>  
\<mets:mdWrap\> uveden.  
uveden.

Atribut MDTYPE je v chyba 432070 Atribut MDTYPE je v 32 elementu elementu \<mets:mdWrap\>  
\<mets:mdWrap\> uveden, ale jeho hodnota  
uveden, ale jeho není rovna "OTHER".  
hodnota není rovna  
"OTHER".

1.  []{\#__RefNumPara__13414_1010860644 .anchor}Kontrola atributu MIMETYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "text/xml"

Výsledek stav kód vypsané hlášení následující stavu krok

Atribut MIMETYPE je v pořádku 18.4 v elementu  
\<mets:mdWrap\>  
uveden a jeho  
hodnota je  
"text/xml".

Atribut MIMETYPE chyba 432080 Atribut MIMETYPE není v 32 není v elementu elementu \<mets:mdWrap\>  
\<mets:mdWrap\> uveden.  
uveden.

Atribut MIMETYPE je chyba 432190 Atribut MIMETYPE je v 32 v elementu elementu \<mets:mdWrap\>  
\<mets:mdWrap\> uveden, ale jeho hodnota  
uveden, ale jeho není rovna "text/xml".  
hodnota není rovna  
"text/xml".

1.  []{\#__RefNumPara__13416_1010860644 .anchor}Kontrola, zda je obsažen transakční protokol

Požadavek NSESSS, příloha 2, bod 1.12

Výsledek stav kód vypsané hlášení následující stavu krok

Element \<mets:digiprovMD\> v pořádku 19 obsahuje v hierarchii dětských  
elementů \<mets:mdWrap\>,  
\<mets:xmlData\> právě jeden  
dětský element  
\<tp:TransakcniLogObjektu\>.

Element \<mets:digiprovMD\> chyba 432110 Element 32 neobsahuje v hierarchii \<tp:TransakcniLogObjektu\>  
dětských elementů není v hierarchii dětských  
\<mets:mdWrap\>, elementů \<mets:mdWrap\>,  
\<mets:xmlData\> právě jeden \<mets:xmlData\> obsažen  
dětský element právě jednou.  
\<tp:TransakcniLogObjektu\>.

1.  []{\#__RefHeading___Toc68431_439631637 .anchor}Kontrola, zda se v \<mets:mets\> vyskytuje element \<mets:fileSec\>

Požadavek NSESSS, kapitola 6.2 Skartační řízení; příloha 2, bod 1.13

výsledek stav kód vypsané hlášení následující stavu krok

V \<mets:mets\> je uveden v pořádku 19.1 \<mets:fileSec\>

V \<mets:mets\> není v pořádku 20 uveden \<mets:fileSec\> a  
jedná se o kontrolu pro  
skartační řízení

V \<mets:mets\> není v pořádku 20 uveden \<mets:fileSec\> a  
jedná se o kontrolu pro  
předání do archivu a SIP  
neobsahuje digitální  
dokument ani  
\<nsesss:Komponenta\>.

V \<mets:mets\> není chyba 441000 Element \<mets:mets\> 32 uveden \<mets:fileSec\> a neobsahuje  
jedná se o kontrolu pro \<mets:fileSec\>.  
předání do archivu a SIP  
obsahuje digitální  
dokument. (tj. v  
hierarchii sekce  
mets:dmdSec existuje  
element  
nsesss:AnalogovyDokument s  
hodnotou "ne").

## V \<mets:mets\> není chyba 441005 Element \<mets:mets\> 32 uveden \<mets:fileSec\> a neobsahuje jedná se o kontrolu pro \<mets:fileSec\>. předání do archivu, SIP obsahuje analogový dokument (tj. v hierarchii sekce mets:dmdSec existuje element nsesss:AnalogovyDokument s hodnotou "ano" a element nsesss:Komponenta.

1.  []{\#__RefHeading___Toc17060_4091241178 .anchor}Kontrola, zda element \<mets:fileGrp\> obsahuje alespoň jeden element \<mets:file\>

Požadavek NSESSS, příloha 2, body 1.14 a 1.15

Výsledek stav kód vypsané hlášení následující stavu krok

Element v pořádku 19.1.1 \<mets:fileGrp\>  
obsahuje element  
\<mets:file\>.

Element chyba 441010 Element \<mets:fileGrp\> 32 \<mets:fileGrp\> musí obsahovat alespoň  
musí obsahovat jeden dceřiný element  
alespoň jeden \<mets:file\>.   
dceřiný element  
\<mets:file\>.

1.  []{\#__RefNumPara__16376_1010860644 .anchor}Kontrola atributu ID elementu \<mets:file\>

výsledek stav kód vypsané hlášení následující stavu krok

Atribut ID je v v pořádku 19.1.2 elementu  
\<mets:file\> uveden  
a jeho hodnota  
odpovídá hodnotě  
atributu FILEID v  
elementu  
\<mets:fptr\>.

Atribut ID je v chyba 441015 Atribut ID elementu 32 elementu \<mets:file\> neodpovídá  
\<mets:file\> uveden žádnému atributu FILEID  
a jeho hodnota elementů \<mets:fptr\>.  
neodpovídá žádné  
hodnotě atributu  
FILEID v elementech  
\<mets:fptr\>.

1.  []{\#__RefHeading___Toc17064_4091241178 .anchor}Kontrola atributu DMDID elementu \<mets:file\>

Hodnotě atributu DMDID právě jednoho elementu \<mets:file\> musí odpovídat hodnota atributu ID právě jednoho elementu \<nsesss:Komponenta\>.

výsledek stav kód vypsané hlášení následující stavu krok

Atribut DMDID je v elementu v pořádku 19.1.3 \<mets:file\> uveden a jeho hodnota  
odpovídá hodnotě atributu ID v  
elementu \<nsesss:Komponenta\>.

Atribut DMDID je v elementu chyba 441050 Atribut DMDID elementu 32 \<mets:file\> uveden a jeho hodnota \<mets:file\> neodpovídá  
neodpovídá hodnotě atributu ID v žádnému z atributu ID  
elementech\<nsesss:Komponenta\>. elementů  
\<nsesss:Komponenta\>.

Atribut DMDID několika elementů chyba 441055 Atributy DMDID = ... 32 \<mets:file\> je rovno stejné několika elementů  
hodnotě ID \<nsesss:Komponenta\>. \<mets:file\> jsou rovny  
hodnotě ID = ...  
jediného elementu  
\<nsesss:Komponenta\>

## Atribut DMDID není v elementu chyba 441040 Atribut DMDID není v 32 \<mets:file\> uveden nebo je elementu \<mets:file\> prázdný. uveden nebo je prázdný.

1.  []{\#__RefHeading___Toc17066_4091241178 .anchor}Kontrola atributu MIMETYPE elementu \<mets:file\>

Použitý mimetype musí být registrován IANA (http://www.iana.org/assignments/media-types/media-types.xhtml), obsažen ve formátovém registru PRONOM (<https://www.nationalarchives.gov.uk/PRONOM/Default.aspx>) nebo uveden v následujícím výčtu: application/dbase, application/x-shockwave-flash, application/vnd.etsi.asic-e+zip, application/vnd.etsi.asic-s+zip, application/vnd.ms-outlook, audio/x-wav, message/rfc822, video/mpeg, video/x-msvideo.

Neexistuje-li pro daný formát MIMETYPE, hodnota se neuvádí.

výsledek stav kód vypsané hlášení následující stavu krok

Atribut MIMETYPE je v pořádku 19.1.4 v elementu  
\<mets:file\> uveden  
a jeho hodnota  
odpovídá povoleným  
hodnotám.

Atribut MIMETYPE je chyba 441030 Atribut MIMETYPE elementu \<mets:file\> neodpovídá žádnému ze 32 v elementu záznamů v registru IANA  
\<mets:file\> uveden (http://www.iana.org/assignments/media-types/media-types.xhtml)  
a jeho hodnota nebo PRONOM  
neodpovídá povoleným (<https://www.nationalarchives.gov.uk/PRONOM/Default.aspx>).  
hodnotám

## Atribut MIMETYPE chyba 441020 Atribut MIMETYPE není v elementu \<mets:file\> uveden. 32 není v elementu \<mets:file\> uveden a MIMETYPE existuje..

1.  []{\#__RefHeading___Toc68433_439631637 .anchor}Kontrola atributu CHECKSUMTYPE elementu \<mets:file\>

Povoleny jsou pouze hodnoty SHA-256 a SHA-512.

výsledek stav kód vypsané hlášení následující stavu krok

Atribut CHECKSUMTYPE v pořádku 19.1.5 je v elementu  
\<mets:file\> uveden  
a jeho hodnota je  
SHA-256 nebo  
SHA-512.

Atribut CHECKSUMTYPE chyba 441070 Atribut CHECKSUMTYPE je v 32 je v elementu elementu \<mets:file\>  
\<mets:file\> uveden uveden a jeho hodnota  
a jeho hodnota neodpovídá hodnotě  
neodpovídá hodnotě SHA-256 nebo SHA-512.  
SHA-256 nebo SHA-512

## Atribut CHECKSUMTYPE chyba 441060 Atribut CHECKSUMTYPE není 32 není v elementu v elementu \<mets:file\> \<mets:file\> uveden. uveden.

1.  []{\#__RefNumPara__30570_2706622409 .anchor}Kontrola atributu CHECKSUM elementu \<mets:file\>

výsledek stav kód vypsané hlášení následující stavu krok

Atribut CHECKSUM je v pořádku 19.1.6 v elementu  
\<mets:file\> uveden

Atribut CHECKSUM chyba 441080 Atribut CHECKSUM není v 32 není v elementu elementu \<mets:file\>  
\<mets:file\> uveden.  
uveden.

1.  []{\#__RefHeading___Toc17072_4091241178 .anchor}Kontrola atributu SIZE elementu \<mets:file\>

výsledek stav kód vypsané hlášení následující stavu krok

Atribut SIZE je v v pořádku 19.1.7 elementu  
\<mets:file\> uveden

Atribut SIZE není v chyba 441100 Atribut SIZE není v 32 elementu elementu \<mets:file\>  
\<mets:file\> uveden.  
uveden.

1.  []{\#__RefNumPara__31351_2706622409 .anchor}Kontrola atributu CREATED elementu \<mets:file\>

výsledek stav kód vypsané hlášení následující stavu krok

Atribut CREATED je v v pořádku 19.2 elementu  
\<mets:file\> uveden

Atribut CREATED není chyba 441120 Atribut CREATED není v 32 v elementu elementu \<mets:file\>  
\<mets:file\> uveden.  
uveden.

1.  []{\#__RefHeading___Toc17076_4091241178 .anchor}Kontrola, zda element \<mets:file\> obsahuje právě jeden dceřiný element \<mets:FLocat\>

Element \<mets:file\> musí obsahovat právě jeden dceřiný element a tím musí být \<mets:Flocat\>.

Požadavek NSESSS, příloha 2, bod 1.16

výsledek stav kód vypsané hlášení následující stavu krok

Element v pořádku 19.2.1 \<mets:file\>  
obsahuje právě jeden  
element  
\<mets:FLocat\>

Element chyba 442010 Element \<mets:file\> 32 \<mets:file\> obsahuje více než jeden  
obsahuje více než jeden element  
jeden jeden element \<mets:FLocat\>  
\<mets:FLocat\>

Element chyba 442030 Element \<mets:file\> 32 \<mets:file\> neobsahuje element  
neobsahuje element \<mets:FLocat\>  
\<mets:FLocat\>

1.  []{\#__RefHeading___Toc17078_4091241178 .anchor}Kontrola atributu xlink:type

výsledek stav kód vypsané hlášení následující stavu krok

Atribut xlink:type v pořádku 19.2.2 je uveden a má  
hodnotu „simple"

Atribut xlink:type chyba 443030 Atribut xlink:type je 32 je uveden a nemá uveden, ale nemá hodnotu  
hodnotu „simple" „simple"

Atribut xlink:type chyba 443020 Atribut xlink:type není 32 není uveden. uveden.

1.  []{\#__RefHeading___Toc17080_4091241178 .anchor}Kontrola atributu xlink:href

Ověřuje se, zda je atribut uveden, zda obsahuje hodnotu a zda neobsahuje znaky nedovolené specifikací XSD:anyURI ([https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html\#anyURI](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#_blank)

)

z RFC 3986:

reserved = gen-delims / sub-delims

gen-delims = ":" / "/" / "?" / "\#" / "[" / "]" / "@"

sub-delims = "!" / "\$" / "&" / "'" / "(" / ")" / "\*" / "+" / "," / ";" / "="

Zakázané sekvence: ../, ./, //

výsledek stav kód vypsané hlášení následující stavu krok

Atribut xlink:href v pořádku 19.2.3 je uveden

Atribut xlink:href chyba 443040 Atribut xlink:href není 32 není uveden nebo je uveden nebo je prázdný  
prázdný

Atribut xlink:href chyba 443050 Atribut xlink:href 32 obsahuje nevhodné obsahuje nevhodný znak  
znaky *znak* nebo sekvenci znaků  
(například "[") *'znak'* .

1.  []{\#__RefHeading___Toc17082_4091241178 .anchor}Kontrola atributu LOCTYPE

výsledek stav kód vypsané hlášení následující stavu krok

Atribut LOCTYPE je v pořádku 19.3 uveden a má hodnotu  
„URL"

‍Atribut LOCTYPE není chyba 443010 ‍Atribut LOCTYPE není 32 uveden. uveden.

## Atribut LOCTYPE je chyba 443015 Atribut LOCTYPE je 32 uveden a nemá uveden, ale nemá hodnotu hodnotu „URL" "URL"

1.  []{\#__RefNumPara__34471_2706622409 .anchor}Kontrola, zda soubor uvedený v atributu xlink:href elementu FLocat existuje

Jako oddělovač v cestě k souboru se akceptuje pouze znak slash „/". Neakcepuje se backslash „\\".

Podle specifikace xlink, rfc 3986 (<https://www.ietf.org/rfc/rfc3986.txt>).

Požadavek NSESSS, příloha 2, bod 1.16

výsledek stav kód vypsané hlášení následující stavu krok

Soubor existuje v pořádku 19.4

Soubor neexistuje chyba 443060 Soubor ... uvedený v 32 atributu xlink:href  
elementu FLocat  
neexistuje

1.  []{\#__RefHeading___Toc17086_4091241178 .anchor}Kontrola, zda je na soubor v adresáři komponenty odkazováno v atributu xlink:href některého z elementů \<mets:FLocat\>

V podadresáři komponenty nesmí být soubor, na který není odkazována z FLocat.

Požadavek NSESSS, příloha 2, bod 1.16.

výsledek stav kód vypsané hlášení následující stavu krok

Na soubor je v pořádku 19.5 odkazováno

Na soubor neexistuje chyba 443070 Na soubor ... v adresáři 32 odkaz komponenty není  
odkazováno z atributu  
xlink:href elementu  
FLocat.

1.  []{\#__RefNumPara__36053_2706622409 .anchor}Ověření kontrolních součtů souborů

Kontrolní součet uvedený v atributu CHECKSUM se porovná s kontrolním součtem spočítaným metodou uvedenou v atributu CHECKSUMTYPE.

Požadavek NSESSS, příloha 2, bod 1.15

výsledek stav kód vypsané hlášení následující stavu krok

Kontrolní součty v pořádku 19.6 souhlasí.

Kontrolní součty chyba 444020 Kontrolní součty 32 nesouhlasí. nesouhlasí.

1.  []{\#__RefHeading___Toc17090_4091241178 .anchor}Ověření, zda je velikost souboru shodná s hodnotou v atributu SIZE

Požadavek NSESSS, příloha 2, bod 1.16

výsledek stav kód vypsané hlášení následující stavu krok

Velikost souboru v pořádku 19.7 souhlasí

Velikost souboru se chyba 444010 Velikost souboru ... v 32 liší. adresáři komponenty  
neodpovídá hodnotě  
uvedené v atributu SIZE.

1.  []{\#__RefHeading___Toc17092_4091241178 .anchor}Ověření, zda formát souboru odpovídá mimetype

Pomocí DROID se ověří, zda formát souboru odpovídá mimetype uvedené v atributu MIMETYPE.

Požadavek NSESSS, příloha 2, bod 1.15

výsledek stav kód vypsané hlášení následující stavu krok

Mimetype souboru v pořádku 20 souhlasí

Mimetype souboru se chyba 444030 Mimetype souboru ... v 32 liší. adresáři komponenty  
neodpovídá hodnotě  
uvedené v atributu  
MIMETYPE.

1.  []{\#__RefHeading___Toc33983_584926172 .anchor}Kontrola, zda element \<mets:mets\> obsahuje právě jeden dceřiný element \<mets:structMap\>

Požadavek NSESSS, příloha 2, bod 1.1

výsledek stav kód vypsané hlášení následující stavu krok

Element \<mets:mets\> v pořádku 20.1 obsahuje právě jeden  
dceřiný element  
\<mets:structMap\>.

‍Element \<mets:mets\> chyba 451000 Element \<mets:mets\> 32 neobsahuje dceřiný neobsahuje dceřiný  
element element  
\<mets:structMap\> \<mets:structMap\>.

Element \<mets:mets\> chyba 451010 Element \<mets:mets\> 32 obsahuje více než obsahuje více než jeden  
jeden dceřiný element dceřiný element  
\<mets:structMap\>. \<mets:structMap\>.

1.  []{\#__RefNumPara__21695_1010860644 .anchor}Kontrola, zda je v elementu \<mets:div\> obsažen atribut DMDID

Element \<mets:div\> musí obsahovat atribut DMDID. Hodnota DMDID musí odkazovat na existující element v části \<mets:dmdSec\> s atributem ID.

Požadavek NSESSS, příloha 2, bod 1.18

výsledek stav kód vypsané hlášení následující stavu krok

V elementu v pořádku 20.2 \<mets:div\> je  
obsažen atribut  
DMDID

Hodnota atributu chyba 451015 Hodnota atribut DMDID 32 DMDID elementu elementu \<mets:div\>  
\<mets:div\> není není rovna ID nějakého  
rovna ID nějakého objektu v části  
objektu v části \<mets:dmdSec\>.  
\<mets:dmdSec\>.

Atribut DMDID chyba 451030 Atributy DMDID několika 32 několika elementů elementů \<mets:div\>  
\<mets:div\> je jsou rovny stejné hodnotě rovno stejné hodnotě ID objektu v části  
ID objektu v části \<dmdSec\>.  
\<dmdSec\>.

## Element \<mets:div\> chyba 451020 Element \<mets:div\> 32 neobsahuje atribut neobsahuje atribut DMDID. DMDID.

1.  []{\#__RefHeading___Toc21324_2706622409 .anchor}Kontrola, zda je v elementu \<mets:div\> obsažen atribut ADMID a jeho hodnoty

Kontrola, zda ID uvedené v ADMID odpovídá ID některému z elementů amdSec.

Požadavek NSESSS, příloha 2, bod 1.18

výsledek stav kód vypsané hlášení následující stavu krok

V elementu v pořádku 20.3 \<mets:div\> je  
obsažen atribut  
ADMID odpovídající  
ID amdSecu

V elementu chyba 451050 Atribut ADMID elementu 32 \<mets:div\> je \<mets:div\> neodkazuje  
obsažen atribut na amdSec.  
ADMID, ale jeho  
hodnota neodpovídá  
ID amdSecu

ADMID několika chyba 451055 Atributy ADMID několika 32 elementů elementů \<mets:div\>  
\<mets:div\> je jsou rovny stejné hodnotě rovno stejné hodnotě ID amdSecu.  
ID amdSecu

Element \<mets:div\> chyba 451040 Element \<mets:div\> 32 neobsahuje atribut neobsahuje atribut ADMID. ADMID.

1.  []{\#__RefNumPara__21328_2706622409 .anchor}Kontrola, zda je v elementu \<mets:div\> obsažen atribut Type a obsahuje přípustnou hodnotu "spisový plán", "věcná skupina", "typový spis", "součást", "dil", "spis", "dokument", "komponenta"

Kontrola přípustných hodnot bude case sensitive. Všechny hodnoty musí být malými písmeny.

Hodnota atributu TYPE musí odpovídat typu objektu v \<mets:dmdSec\>, na který odkazuje atribut DMDID. Např. TYPE „spisový plán" musí odpovídat element \<nsesss:SpisovyPlan\>.

Požadavek NSESSS, příloha 2, bod 1.18

výsledek stav kód vypsané hlášení následující stavu krok

Kontroly proběhly v pořádku 20.4 bez chyb.

Element \<mets:div\> chyba 451060 Element \<mets:div\> 32 neobsahuje atribut neobsahuje atribut TYPE. TYPE.

Element \<mets:div\> chyba 451070 Element \<mets:div\> 32 neobsahuje neobsahuje přípustnou  
přípustnou hodnotu hodnotu atributu TYPE  
"spisový plán", ("spisový plán",  
"věcná skupina", "věcná skupina",  
"typový spis", "typový spis",  
"součást", "součást", "díl"",  
"díl"", "spis", "spis", "dokument",  
"dokument", "komponenta"). Hodnotou "komponenta". atributu TYPE je ...  
Hodnotou atributu  
TYPE je ...

## Hodnota atributu chyba 451085 Hodnota atributu TYPE 32 TYPE neodpovídá typu neodpovídá typu objektu v objektu v \<mets:dmdSec\>, na který \<mets:dmdSec\>, na je odkazováno. Hodnota který je odkazováno. atributu TYPE je ..., ale objekt je ...

1.  []{\#__RefHeading___Toc25238_527687288 .anchor}Kontrola, zda mateřskou entitou elementu \<mets:fprt\> je element \<mets:div\> s atributem Type="komponenta"

Požadavek NSESSS, příloha 2, bod 1.19

výsledek stav kód vypsané hlášení následující stavu krok

Mateřskou entitou v pořádku 20.5 elementu  
\<mets:fprt\> je  
element \<mets:div\>  
s atributem  
Type="komponenta"

## Mateřskou entitou chyba 451090 Mateřskou entitou 32 elementu elementu \<mets:fprt\> \<mets:fprt\> není musí být element element \<mets:div\> \<mets:div\> s atributem s atributem Type="komponenta" Type="komponenta"

1.  []{\#__RefHeading___Toc17054_4091241178 .anchor}Kontrola atributu FILEID v elementu \<mets:fptr\>

Požadavek NSESSS, příloha 2, bod 1.19

výsledek stav kód vypsané hlášení následující stavu krok

Element v pořádku 21 \<mets:fptr\>  
obsahuje atribut  
FILEID odkazující na  
existující ID  
elementu  
\<mets:file\>

Element chyba 451100 Atribut FILEID elementu 32 \<mets:fptr\> \<mets:fptr\> odkazuje na obsahuje atribut neexistujíc element  
FILEID, který \<mets:file\>  
neodkazuje na  
existující ID  
elementu  
\<mets:file\>

Více než jeden chyba 451110 Atributy FILEID několika 32 element elementů \<mets:fptr\>  
\<mets:fptr\> jsou rovny ID jediného  
obsahuje atribut elementu \<mets:file\>  
FILEID, který  
odkazuje na stejné  
ID elementu  
\<mets:file\>

Element chyba 451080 Element \<mets:fptr\> 32 \<mets:fptr\> neobsahuje atribut  
neobsahuje atribut FILEID.   
FILEID.

1.  []{\#__RefNumPara__21291_2706622409 .anchor}Kontrola, zda zanoření elementů v sekci \<mets:structMap\> odpovídá NS. Spisový plán má více věcných skupin. Věcné skupiny mají spisy nebo typové spisy nebo dokumenty. Typové spisy mají součásti a součásti díly. Díly mají spisy nebo dokumenty. Spisy mají dokumenty. Dokumenty mají binární komponenty

Zejména podle § 65 odst. 1 Zákona; NSESSS, body 1.19, 1.37, 1.39, 1.47, 1.51.

výsledek stav kód vypsané hlášení následující stavu krok

Zanoření elementů v pořádku 22 \<mets:div\> dle  
atributu TYPE a  
elementů  
\<mets:fptr\> v sekci  
\<mets:structMap\>  
odpovídá Národnímu  
standardu.

Hodnota atributu TYPE chyba 452010 Hodnota atributu TYPE 32 dceřiného elementu dceřiného elementu  
\<mets:div\> elementu \<mets:div\> elementu  
\<mets:structMap\> \<mets:structMap\> není  
není rovna "spisový rovna "spisový plán".   
plán".

Element \<mets:div\> chyba 452020 Element \<mets:div\> s 32 s atributem atributem TYPE="spisový  
TYPE="spisový plán" plán" neobsahuje žádný  
neobsahuje žádný dceřiný element.   
dceřiný element.

Element \<mets:div\> chyba 452030 Element \<mets:div\> s 32 s atributem atributem TYPE="spisový  
TYPE="spisový plán" plán" obsahuje dceřiný  
obsahuje dceřiný element jiného typu než  
element jiného typu \<mets:div\>.  
než \<mets:div\>.

Hodnota atributu TYPE chyba 452040 Hodnota atributu TYPE 32 dceřiného elementu dceřiného elementu  
\<mets:div\> elementu \<mets:div\> elementu  
\<mets:div \<mets:div TYPE="spisový TYPE="spisový plán"\> není rovna  
plán"\> není rovna "věcná skupina".  
"věcná skupina".

Element \<mets:div\> chyba 452050 Element \<mets:div\> s 32 s atributem atributem TYPE="věcná  
TYPE="věcná skupina" neobsahuje  
skupina" neobsahuje žádný dceřiný element.  
žádný dceřiný  
element.

Element \<mets:div\> chyba 452060 Element \<mets:div\> s 32 s atributem atributem TYPE="věcná  
TYPE="věcná skupina" obsahuje  
skupina" obsahuje dceřiný element jiného  
dceřiný element typu než \<mets:div\>.  
jiného typu než  
\<mets:div\>.

Hodnota atributu TYPE chyba 452070 Hodnota atributu TYPE 32 dceřiného elementu dceřiného elementu  
\<mets:div\> elementu \<mets:div\> elementu  
\<mets:div \<mets:div TYPE="věcná  
TYPE="věcná skupina"\> není rovna  
skupina"\> není "věcná skupina",  
rovna "věcná "typový spis", "spis" skupina", "typový nebo "dokument".  
spis", "spis" nebo  
"dokument".

Element \<mets:div\> chyba 452080 Element \<mets:div\> s 32 s atributem atributem TYPE="spis"  
TYPE="spis" neobsahuje žádný dceřiný  
neobsahuje žádný element.  
dceřiný element.

Element \<mets:div\> chyba 452090 Element \<mets:div\> s 32 s atributem atributem TYPE="spis"  
TYPE="spis" obsahuje dceřiný element  
obsahuje dceřiný jiného typu než  
element jiného typu \<mets:div\>.  
než \<mets:div\>.

Hodnota atributu TYPE chyba 452100 Hodnota atributu TYPE 32 dceřiného elementu dceřiného elementu  
\<mets:div\> elementu \<mets:div\> elementu  
\<mets:div \<mets:div  
TYPE="spis"\> není TYPE="spis"\> není  
rovna "dokument". rovna "dokument".

Element \<mets:div\> chyba 452110 Element \<mets:div\> s 32 s atributem atributem TYPE="typový  
TYPE="typový spis" spis" neobsahuje žádný  
neobsahuje žádný dceřiný element.   
dceřiný element.

Element \<mets:div\> chyba 452120 Element \<mets:div\> s 32 s atributem atributem TYPE="typový  
TYPE="typový spis" spis" obsahuje dceřiný  
obsahuje dceřiný element jiného typu než  
element jiného typu \<mets:div\>.  
než \<mets:div\>.

Hodnota atributu TYPE chyba 452130 Hodnota atributu TYPE 32 dceřiného elementu dceřiného elementu  
\<mets:div\> elementu \<mets:div\> elementu  
\<mets:div \<mets:div TYPE="typový  
TYPE="typový spis"\> není rovna  
spis"\> není rovna "součást".  
"součást".

Element \<mets:div\> chyba 452140 Element \<mets:div\> s 32 s atributem atributem  
TYPE="součást" TYPE="součást"  
neobsahuje žádný neobsahuje žádný dceřiný  
dceřiný element. element.

Element \<mets:div\> chyba 452150 Element \<mets:div\> s 32 s atributem atributem  
TYPE="součást" TYPE="součást" obsahuje obsahuje dceřiný dceřiný element jiného  
element jiného typu typu než \<mets:div\>.  
než \<mets:div\>.

Hodnota atributu TYPE chyba 452160 Hodnota atributu TYPE 32 dceřiného elementu dceřiného elementu  
\<mets:div\> elementu \<mets:div\> elementu  
\<mets:div \<mets:div  
TYPE="součást"\> TYPE="součást"\> není  
není rovna "díl". rovna "díl".

Element \<mets:div\> chyba 452170 Element \<mets:div\> s 32 s atributem atributem TYPE="díl"  
TYPE="díl" neobsahuje žádný dceřiný  
neobsahuje žádný element.  
dceřiný element.

Element \<mets:div\> chyba 452180 Element \<mets:div\> s 32 s atributem atributem TYPE="díl"  
TYPE="díl" obsahuje obsahuje dceřiný element  
dceřiný element jiného typu než  
jiného typu než \<mets:div\>.  
\<mets:div\>.

Hodnota atributu TYPE chyba 452190 Hodnota atributu TYPE 32 dceřiného elementu dceřiného elementu  
\<mets:div\> elementu \<mets:div\> elementu  
\<mets:div \<mets:div TYPE="díl"\> TYPE="díl"\> není není rovna "dokument".  
rovna "dokument",  
„spis".

Element \<mets:div\> chyba 452200 Element \<mets:div\> s 32 s atributem atributem  
TYPE="dokument" TYPE="dokument"  
obsahuje dceřiný obsahuje dceřiný element  
element jiného typu jiného typu než  
než \<mets:div\>. \<mets:div\>.

Element \<mets:div chyba 452210 Element \<mets:div 32 TYPE="dokument"\> TYPE="dokument"\>  
obsahuje element obsahuje element  
\<mets:fptr\>. \<mets:fptr\>.

Hodnota atributu TYPE chyba 452220 Hodnota atributu TYPE 32 dceřiného elementu dceřiného elementu  
\<mets:div\> elementu \<mets:div\> elementu  
\<mets:div \<mets:div  
TYPE="dokument"\> TYPE="dokument"\> není  
není rovna rovna "komponenta".  
"komponenta".

## Element \<mets:div\> chyba 452230 Element \<mets:div\> s 32 s atributem atributem TYPE="komponenta" TYPE="komponenta" obsahuje dceřiný obsahuje dceřiný element element jiného typu jiného typu než než \<mets:fptr\>. \<mets:fptr\>.

1.  []{\#__RefHeading___Toc68435_439631637 .anchor}Kontrola, zda element \<nsesss:Dokument\>, jehož předkem je element \<nsesss:Spis\> nebo \<nsesss:Dil\> neobsahuje v sekci \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\>

Požadavek NSESSS, příloha 2, komentář k prvku MaterskeEntity: Prvek je povinný pouze v případě, že je entita "dokument" použita jako základní entita.

výsledek stav kód vypsané hlášení následující stavu krok

Element \<nsesss:Dokument\>, v pořádku 23 jehož předkem je element  
\<nsesss:Spis\> nebo  
\<nsesss:Dil\> neobsahuje v  
sekci \<nsesss:Trideni\>  
element  
\<nsesss:MaterskeEntity\>.

Element \<nsesss:Dokument\>, chyba 453010 Element \<nsesss:Dokument\>, 32 jehož předkem je element jehož předkem je element  
\<nsesss:Spis\> nebo \<nsesss:Spis\> nebo  
\<nsesss:Dil\>, obsahuje v \<nsesss:Dil\>, obsahuje v  
sekci \<nsesss:Trideni\> sekci \<nsesss:Trideni\>  
element element  
\<nsesss:MaterskeEntity\>. \<nsesss:MaterskeEntity\>.  
Hodnota atributu ID elementu Hodnota atributu ID elementu \<nsesss:Dokument\> je ... \<nsesss:Dokument\> je ...

1.  []{\#__RefHeading___Toc68437_439631637 .anchor}Porovnání zda část spisového plánu od entity spisový plán po entitu dokument uvedená v sekci \<mets:structMap\> se shoduje s částí spisového plánu uvedeného ve jmenném prostoru nsesss v sekci \<mets:dmdSec\>

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Část spisového plánu v pořádku 24 od entity spisový  
plán po entitu  
dokument uvedená v  
sekci  
\<mets:structMap\>  
se shoduje s částí  
spisového plánu  
uvedeného ve jmenném  
prostoru nsesss v  
sekci  
\<mets:dmdSec\>.

Nesoulad mezi dmdSec chyba 454010 Nesoulad mezi dmdSec a 32 a structMap. element structMap. element ... s  
... s atributem ID= atributem ID= .. v části  
.. v části dmdSec dmdSec není, element  
není, element \<mets:div\> s atributy  
\<mets:div\> s TYPE=... a DMDID=.... v  
atributy TYPE=... a části structMap je  
DMDID=.... v části  
structMap je

Nesoulad mezi dmdSec chyba 454020 Nesoulad mezi dmdSec a 32 a structMap. element structMap. element ... s  
... s atributem ID= atributem ID= .. v části  
.. v části dmdSec dmdSec je, element  
je, element \<mets:div\> s atributy  
\<mets:div\> s TYPE=... a DMDID=.... v  
atributy TYPE=... a části structMap není.  
DMDID=.... v části  
structMap není.

Nesoulad mezi dmdSec chyba 454030 Nesoulad mezi dmdSec a 32 a structMap. element structMap. Element  
\<nsesss:...\> s \<nsesss:...\> s  
atributem ID=... s atributem ID=... s  
podřízeným element podřízeným element em  
em \<nsesss:...\> s \<nsesss:...\> s  
atributem ID=... v atributem ID=... v části  
části dmdSec není, dmdSec není, element  
element \<mets:div\> \<mets:div\> s atributy  
s atributy TYPE=... TYPE=... a DMDID=... s  
a DMDID=... s podřízeným element em  
podřízeným element \<mets:div\> s atributy  
em \<mets:div\> s TYPE=... a DMDID=... v  
atributy TYPE=... a části structMap je.   
DMDID=... v části  
structMap je.

## Nesoulad mezi dmdSec chyba 454040 Nesoulad mezi dmdSec a 32 a structMap. element structMap. Element \<nsesss:...\> s \<nsesss:...\> s atributem ID=... s atributem ID=... s podřízeným elementem podřízeným elementem \<nsesss:...\> s \<nsesss:...\> s atributem ID=... v atributem ID=... v části části dmdSec je, dmdSec je, element element \<mets:div\> \<mets:div\> s atributy s atributy TYPE=... TYPE=... a DMDID=... s a DMDID=... s podřízeným elementem podřízeným elementem \<mets:div\> s atributy \<mets:div\> s TYPE=... a DMDID=... v atributy TYPE=... a části structMap není.  DMDID=... v části structMap není.

1.  []{\#__RefHeading___Toc53729_1795861371 .anchor}Kontrola, zda přiložený soubor uvedený v sekci \<mets:file\> patří do stejné nsesss:Komponenta jako jeho obraz uveden ve strukturální mapě v tagu \<mets:div\>

Test se provádí jen v případě, kdy je přítomna sekce \<mets:fileSec\>.

výsledek stav kód vypsané hlášení následující stavu krok

Přiložený soubor v pořádku 25 uvedený v sekci  
\<mets:file\> patří  
do stejného  
nsesss:Komponenta  
jako její obraz  
uvedený ve  
strukturální mapě v  
tagu \<mets:div\>

Přiložený soubor chyba 455050 Komponenta uvedená v 32 uvedený v sekci sekci \<mets:file\>  
\<mets:file\> nepatří do stejného  
nepatří do stejného dokumentu jako její obraz nsesss:Komponenta uvedený ve strukturální  
jako její obraz mapě v elementu  
uvedený ve \<mets:div\>. Atribut ID  
strukturální mapě v elementu \<mets:file\> je tagu \<mets:div\> ...

1.  []{\#__RefHeading___Toc19712_1687973178 .anchor}Testy obsahu

Kapitola obsahuje testy faktického vyplnění některých elementů. Kompletní testování může skončit dvěma výsledky a zahajuje se testem 25.1 Kontrola duplicity identifikátorů (včetně zdroje).

Požadavek NSESSS, bod 2.7.1.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Kontroly proběhly v pořádku 26 bez chyb

Při kontrole byly chyba Při kontrole obsahu byly 32 nalezeny chyby nalezeny chyby.

1.  []{\#__RefHeading___Toc1829_1121532968 .anchor}Kontrola duplicity identifikátorů (včetně zdroje)

V SIPu se nesmí vyskytovat dvě entity, které mají stejný identifikátor pocházející ze stejného zdroje, ale rozdílný obsah. Dle přílohy č.2 NSeSSS má být \<nsesss:Identifikátor\> jedinečný v celém systému spisové služby a v rámci jednoho spisového plánu. Dvě entity se stejným identifikátorem ze stejného zdroje a rozdílným obsahem tedy nemohou existovat. Tato kontrola se netýká elementů typu \<nsesss:tOdkaz\>: OdkazVstup, OdkazPuvodniKomponenta, OdkazPuvodniDokument, OdkazVystup, OdkazVytah, OdkazZtvarneni, OdkazVyrizujiciDokument, OdkazVyrizovanyDokument, KrizovyOdkaz

Požadavek NSESSS, bod 2.7.1.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Nevyskytují se v pořádku 25.2 duplicitní  
identifikátory

Nejméně dvě entity chyba 471010 Nejméně dvě entity mají 32 mají shodný shodný identifikátor a  
identifikátor a zdroj  
zdroj, ale rozdílný (nsesss:Identifikator) a  
obsah. rozdílný obsah.

1.  []{\#__RefNumPara__16020_2978758429 .anchor}Kontrola vyplnění identifikátorů

Každá entita ve spisové službě musí mít jedinečný identifikátor.

Požadavek NSESSS, bod 2.7.1.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Všechny elementy v pořádku 25.3 \<nsesss:Identifikator\>  
mají hodnotu.

Alespoň jeden element chyba 471020 Nejméně jeden element 32 \<nsesss:Identifikator\> \<nsesss:Identifikator\>  
je prázdný. nemá hodnotu.

1.  []{\#__RefNumPara__17921_2978758429 .anchor}Kontrola vyplnění zdroje u \<nsesss:Identifikator\>

U každého identifikátoru by měl být vyplněn zdroj.

Požadavek NSESSS, Příloha 2, komentář k atributu \<zdroj\>: *„Povinný prvek pro zaznamenání názvu zdroje identifikátoru. V případě identifikace entit nebo některých objektů je zdrojem ERMS, v případě identifikace subjektů může být zdrojem například rodné číslo, klientské číslo, zaměstnanecké označení, služební číslo oprávněné úřední osoby (fyzické osoby) nebo IČ, DIČ (právnické osoby)."*

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Všechny elementy v pořádku 25.4 \<nsesss:Identifikator\>  
mají neprázdný atribut  
zdroj.

Alespoň jeden element upozornění 471030 Nejméně jeden element 25.4 \<nsesss:Identifikator\> \<nsesss:Identifikator\>  
postrádá atribut zdroj nemá uveden zdroj.  
nebo ho má prázdný.

1.  []{\#__RefHeading___Toc47763_1706364036 .anchor}Kontrola vyplnění evidenčního čísla spisu a dokumentu.

Evidenční číslo může být vynecháno pro spisy uzavřené před 1. 8. 2012.

Požadavek podle Vyhlášky 259/2012 Sb. § 11, § 12; příloha 2 NSESSS, komentář prvku \<EvidencniCislo\>

*výsledek* *stav* *kód vypsané hlášen následující stavu krok*

Element \<nsesss: v pořádku 25.5 EvidencniCislo\> je  
vyplněn

Element \<nsesss: chyba nová Element \<nsesss: 32 EvidencniCislo\> je EvidencniCislo\> není  
přítomen a je vyplněn  
prázdný

Element \<nsesss: chyba nová Chybí element \<nsesss: 32 EvidencniCislo\> EvidencniCislo\>  
není přítomen

1.  []{\#__RefHeading___Toc47765_1706364036 .anchor}Kontrola vyplnění pořadového čísla dokumentu, pod nímž je evidován v elektronickém systému spisové služby

Pořadové číslo musí být vyplněno, pokud se nejedná o samostatnou evidenci.

Požadavek Vyhlášky 259/2012 Sb., § 10 odst. 1 písm. a), příloha 2

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Element \<nsesss: v pořádku 25.6 PoradoveCislo\> je  
vyplněn

Element \<nsesss: chyba nová Element \<nsesss: 32 PoradoveCislo\> je PoradoveCislo \> není  
přítomen a je vyplněn  
prázdný

Element \<nsesss: chyba nová Chybí element \<nsesss: 32 PoradoveCislo\> PoradoveCislo \>  
není přítomen

1.  []{\#__RefHeading___Toc47769_1706364036 .anchor}Kontrola vyplnění jména ze jmenného rejstříku
-   

Při použití prvku "NazevFyzickeOsoby" je nutné vyplnit skutečné jméno osoby, nikoliv bezvýznamový identifikátor. Může se vyskytovat jako Subjekt v prvku- Zpracovatel, Posuzovatel, Odesilatel, Autor, Prijemce, Konzultant.

Požadavek Vyhlášky 259/2012 Sb. § 10 odst. 2 písm. f)

Kontrola předpokládá, že ve jméně se bude vyskytovat alespoň jedna mezera, zatímco identifikátor bude bez mezery.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

V elementu v pořádku 25.7 \<nsesss:  
NazevFyzickeOsoby  
\> je vyplněno  
jméno osoby

V elementu upozornění nová Místo jména fyzické osoby 32 \<nsesss: je použit bezvýznamový  
NazevFyzickeOsoby identifikátor  
\> je použit  
identifikátor

1.  []{\#__RefNumPara__36744_2057745147 .anchor}Kontrola ukládací jednotky u analogových dokumentů

Je-li dokument označen jako analogový, musí být uvedena ukládací jednotka. (podle přílohy č. 2 NSeSSS).

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně.

Kontrola se provádí pouze, pokud je dokument základní entitou.

Požadavek NSESSS, příloha 2 (ManipulaceDokumentu/UkladaciJednotka )

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Ukládací jednotka je v pořádku 25.8 uvedena

Element je prázdný upozornění 471120 Element 25.8 \<nsesss:UkladaciJednotka\>  
je prázdný.

Element není upozornění 471130 Element 25.8 \<nsesss:UkladaciJednotka\>  
není uveden.

1.  []{\#__RefHeading___Toc23966_527687288 .anchor}Kontrola umístění u spisu

Pokud jsou ve spisu analogové dokumenty, v části Spis/EvidencniUdaje/Manipulace se v prvku \<nsesss: Umisteni"\> uvádí údaj o ukládací jednotce pro spis.

Požadavek Vyhlášky 259/2012 SB. § 12 odst. 6 písm. i); NSESSS, bod. 6.2.3

Veřejnoprávní původce vede v elektronickém systému spisové služby nebo v samostatné evidenci dokumentů vedené v elektronické podobě informace o tom, zda spis obsahuje dokumenty v analogové podobě a jejich fyzické umístění,(Vyhláška 259/2012 SB. § 12 odst. 6 písm. i; Příloha 2 NSESSS

ESSL vždy zaznamená v datovém balíčku SIP vazbu na uložení analogových částí dokumentů a spisů, pokud existují.

Kontrola se neprovádí, pokud byl spis vyřízen/uzavřen do 31. 7. 2012 včetně.

Kontrola se provádí pouze, pokud jsou ve spisu analogové dokumenty.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Prvek \<Umisteni\> je v pořádku 25.9 v hierarchii  
Spis/evidencniUdaje/Manipulace  
uveden a je vyplněn

Element \<Umisteni\> je prázdný. chyba nová Ve spisu ....... se 32 vyskytují analogové  
dokumenty, ale element  
\<nsesss:Umisteni\> je  
prázdný.

Element \<Umisteni\> není chyba nová Ve spisu ....... se 32 uveden. vyskytují analogové  
dokumenty, ale element  
\<nsesss:Umisteni\> není  
uveden,.

1.  []{\#__RefNumPara__16443_2978758429 .anchor}Dokument bez komponent musí být označen jako analogový

Neobsahuje-li dokument žádné komponenty, musí být analogový dokument = ano.

Vyhláška 259/2012 Sb., § 10 odst. 2 písm. b - analogový dokument musí být vyznačen).

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Dokument neobsahuje v pořádku 25.10 komponenty a je označen  
jako analogový

Dokument neobsahuje chyba 471140 Dokument neobsahuje 32 komponenty a není označen komponenty a zároveň není jako analogový (element označen jako analogový.  
nsesss:AnalogovyDokument  
není uveden nebo nemá  
hodnotu ano.

1.  []{\#__RefHeading___Toc1837_1121532968 .anchor}Seskupení obsahující analogový dokument musí mít element \<nsesss:AnalogovyDokument\> s hodnotou ano

Obsahuje-li seskupení (věcná skupina, spis, typový spis, součást a díl) alespoň jeden analogový dokument, musí mít element nsesss:AnalogovyDokument hodnotu ano.

Požadavek Vyhlášky 259/2012 SB. § 12 odst. 6 písm. i); NSESSS, bod. 6.2.3

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Seskupení obsahuje v pořádku 25.11 analogový dokument a je  
označeno jako analogové

Seskupení obsahuje upozornění 471150 Seskupení obsahuje 25.11 analogový dokument a není analogový dokument a není označeno jako analogové označeno jako analogové.  
(element  
nsesss:AnalogovyDokument  
není uveden nebo nemá  
hodnotu ano.

Seskupení neobsahuje v pořádku 25.11 analogový dokument a není  
označeno jako analogové

## Seskupení neobsahuje v pořádku 25.11 analogový dokument a je označeno jako analogové

1.  []{\#__RefNumPara__66258_439631637 .anchor}Kontrola komponent u digitálního dokumentu

Pokud element \<nsesss:Dokument\> obsahuje v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Manipulace\> element \<nsesss:AnalogovyDokument\> s hodnotou „ne" musí každá jeho komponenta obsahovat dceřiným element \<mets:fptr\>. Atribut DMDID se musí rovnat atributu ID elementu \<nsesss:Komponenta\>

Dále musí mít element \<mets:fptr\> atribut FILEID odkazující na element \<mets:file\> s atributem DMDID rovnajícím se atributu ID elementu \<nsesss:Komponenta\>.

Kontrola se provádí jen v případě, kdy je přítomna sekce \<mets:fileSec\>.

Požadavek Vyhlášky 259/2012 Sb., § 10 odst. 2 písm. b - analogový dokument musí být vyznačen; NSESSS bod 1.1 , 5.2.6

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Dokument je v pořádku 25 analogový

Není odkaz z chyba 472510 Dokument je deklarován 32 \<mets:file\> jako digitální, ale na  
jeho komponentu  
neexistuje odkaz z  
nějakého \<mets:file\>.

Je více než jeden chyba 472520 Dokument je deklarován 32 odkaz z jako digitální, ale na  
\<mets:file\> jeho komponentu je více  
než jeden odkaz z objektu \<mets:file\>.

Není odkaz z chyba 472530 Dokument je deklarován 32 \<mets:div\> jako digitální, ale na  
jeho komponentu  
neexistuje odkaz z  
nějakého \<mets:div\>  
TYPE="komponenta".

Je několik odkazů chyba 472540 Dokument je deklarován 32 \<mets:div\> jako digitální, ale na  
jeho komponentu existuje  
více než jeden odkaz z  
některého \<mets:div\>  
TYPE="komponenta".

Není odkaz z chyba 472550 Dokument je deklarován 32 \<mets:fptr\> na jako digitální, na jeho  
\<mets:file\> komponentu existují  
odkazy z \<mets:div\>  
TYPE="komponenta",  
kterému není podřízen  
\<mets:fptr\>.

## Není odkazů z chyba 472560 Dokument je deklarován 32 \<mets:fptr\> na jako digitální, na jeho \<mets:file\> komponentu je odkaz z \<mets:div\> TYPE="komponenta", z \<mets:fptr\> podřízených tomu \<mets:div\> jsou odkazy na více než jeden \<mets:file\>

1.  []{\#__RefHeading___Toc19720_1687973178 .anchor}Kontroly související se skartační lhůtou
    1.  []{\#__RefHeading___Toc53733_1795861371 .anchor}Kontrola, zda je u základní entity uveden tag \<nsesss:DataceVyrazeni\>

Dle NSeSSS musí být u základní entity uveden tag \<nsesss:DataceVyrazeni\> (EvidencniUdaje→Vyrazovani→DataceVyrazeni)

Datace vyřazení musí být jen u základní entity (Díl/Spis/Dokument)

*výsledek* *Stav* *kód vypsané hlášení následující stavu krok*

Tag DataceVyrazeni v pořádku 26.2 je u základní entity  
uveden

Tag DataceVyrazeni chyba 472005 U základní entity není 32 není u základní uvedena datace vyřazení.  
entity uveden.

1.  []{\#__RefHeading___Toc19722_1687973178 .anchor}Kontrola, zda je správně uveden rok skartační operace Dokumentu

V hierarchii dětských elementů \<nsesss:Dokument\>, \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\>, \<nsesss:DataceVyrazeni\> obsahuje element \<nsesss:RokSkartacniOperace\> hodnotu, která je součtem hodnoty elementu \<nsesss:RokSpousteciUdalosti\>, 1 a hodnoty elementu \<nsesss:SkartacniLhuta\> uvedeného v elementu \<nsesss:SkartaniRezim\>.

*výsledek* *Stav* *kód vypsané hlášení následující stavu krok*

Hodnota elementu v pořádku 26.3 \<nsesss:RokSkartacniOperace\> je  
rovna součtu hodnot elementu  
\<nsesss:RokSpousteciUdalosti\>, 1  
a hodnoty elementu  
\<nsesss:SkartacniLhuta\>  
uvedeného v elementu  
\<nsesss:SkartaniRezim\>

Hodnota elementu upozornění 472010 Rok skartační operace 32 \<nsesss:RokSkartacniOperace\> neodpovídá (počítá se  
není rovna součtu hodnot elementu jako rok spouštěcí  
\<nsesss:RokSpousteciUdalosti\>, 1 události + 1 + skartační  
a hodnoty elementu lhůta).  
\<nsesss:SkartacniLhuta\>  
uvedeného v elementu  
\<nsesss:SkartaniRezim\>

1.  []{\#__RefNumPara__85019_1786938960 .anchor}Kontrola, zda je správně uveden rok skartační operace Dílu nebo Spisu

Pokud je základní entitou díl (\<nsesss:Dil\>) nebo spis (\<nsesss:Spis\>), potom v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\>, \<nsesss:DataceVyrazeni\> obsahuje element \<nsesss:RokSkartacniOperace\> hodnotu, která je rovna vyšší hodnotě, přičemž jednou hodnotou je součet hodnoty elementu \<nsesss:RokSpousteciUdalosti\>, 1 a hodnoty elementu \<nsesss:SkartacniLhuta\> uvedeného v rodičovském elementu \<nsesss:SkartacniRezim\> a druhou hodnotou nejvyšší hodnota roku skartační operace dětské entity dokument (nsesss:Dokument\>).

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Hodnota elementu v pořádku 26.4 \<nsesss:RokSkartacniOperace\>  
dílu nebo spisu, pokud jsou  
základní entitou, je rovna vyšší  
hodnotě

## Hodnota elementu upozornění 472020 Je chybně uveden rok 32 \<nsesss:RokSkartacniOperace\> skartační operace u dílu dílu nebo spisu, pokud jsou nebo spisu (počítá se jak základní entitou, není rovna podle roku spouštěcí vyšší hodnotě události + 1 + skartační lhůta, tak podle roku skartační operace u dokumentů - záleží na tom, co je vyšší)

1.  []{\#__RefHeading___Toc19726_1687973178 .anchor}Kontrola, zda nastal rok skartační operace základní entity

Pokud je základní entitou díl (\<nsesss:Dil\>), spis (\<nsesss:Spis\> nebo dokument (\<nsesss:Dokument\>), potom v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\>, \<nsesss:DataceVyrazeni\> obsahuje element \<nsesss:RokSkartacniOperace\> hodnotu, která je menší nebo rovna aktuálnímu roku.

*výsledek* *Stav* *kód vypsané hlášení následující stavu krok*

Hodnota elementu v pořádku 27.1 \<nsesss:RokSkartacniOperace\>  
základní entity je menší nebo  
rovna aktuálnímu roku.

Hodnota elementu chyba 472030 U dílu, spisu nebo 32 \<nsesss:RokSkartacniOperace\> dokumentu nelze provést  
základní entity je větší než skartační řízení, protože aktuální rok. ještě nenadešel uváděný  
rok skartační operace.

1.  []{\#__RefHeading___Toc53735_1795861371 .anchor}Kontroly související se skartačním řízením
    1.  []{\#__RefHeading___Toc19728_1687973178 .anchor}Kontrola, zda jsou vyřešeny konflikty skartačních režimů -- skartační znaky

Pokud je základní entitou díl (\<nsesss:Dil\>) nebo spis (\<nsesss:Spis\>), potom v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\>, \<nsesss:SkartacniRezim\> obsahuje element \<nsesss:SkartacniZnak\> hodnotu, která je rovna nejvyššímu skartačnímu znaku dětské entity dokument (\<nsesss:Dokument\>) nebo spis (\<nsesss:Spis\>), přičemž priorita skartačních znaků od nejvyšší po nejnižší je v pořadí A, V, S.

*výsledek* *Stav* *kód vypsané hlášení následující stavu krok*

Hodnota elementu v pořádku 27.2 \<nsesss:SkartacniZnak\>  
Dílu nebo Spisu je rovna  
nejvyššímu skartačnímu  
znaku dětské entity spis  
nebo dokument  
(\<nsesss:Dokument\>),  
přičemž priorita  
skartačních znaků od  
nejvyšší po nejnižší je v  
pořadí A, V, S.

Hodnota elementu chyba 473010 U dílu nebo spisu je 32 \<nsesss:SkartacniZnak\> chybně uveden skartační  
není rovna nejvyššímu znak (stanovuje se podle  
skartačnímu znaku dětské nejvyššího skartačního  
entity spis nebo dokument znaku dokumentu).  
(\<nsesss:Dokument\>),  
přičemž priorita  
skartačních znaků od  
nejvyšší po nejnižší je v  
pořadí A, V, S.

1.  []{\#__RefHeading___Toc19730_1687973178 .anchor}Kontrola, zda mateřská entita obsahuje skartační režim

Entita věcná skupina (\<nsesss:VecnaSkupina\>), která je rodičovskou entitou dílu (\<nsesss:Dil\>), spisu (\<nsesss:Spis\>) nebo dokumentu (\<nsesss:Dokument\>), obsahuje v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\> element \<nsesss:SkartacniRezim\>.

*výsledek* *Stav* *kód vypsané hlášení následující stavu krok*

Entita věcná skupina v pořádku 27.3 (\<nsesss:VecnaSkupina\>)  
obsahuje v elementu  
\<nsesss:Vyrazovani\>  
element  
\<nsesss:SkartacniRezim\>.

## Entita věcná skupina chyba 473020 Chybí skartační režim 32 (\<nsesss:VecnaSkupina\>) věcné skupiny neobsahuje v elementu \<nsesss:Vyrazovani\> element \<nsesss:SkartacniRezim\>.

1.  []{\#__RefHeading___Toc19732_1687973178 .anchor}Kontrola, zda dokument jako základní entita obsahuje element Vyřízení

Pokud je základní entitou dokument (\<nsesss:Dokument\>), potom její element \<nsesss:EvidencniUdaje\> obsahuje dětský element \<nsesss:Vyrizeni\>.

*výsledek* *Stav* *kód vypsané hlášení následující stavu krok*

Základní entita dokument v pořádku 27.4 (\<nsesss:Dokument\>)  
obsahuje v elementu  
\<nsesss:EvidencniUdaje\>  
element \<nsesss:Vyrizeni\>

Základní entita dokument chyba 473030 Chybí vyřízení dokumentu 32 (\<nsesss:Dokument\>)  
neobsahuje v elementu  
\<nsesss:EvidencniUdaje\>  
element \<nsesss:Vyrizeni\>

1.  []{\#__RefHeading___Toc19734_1687973178 .anchor}Kontrola souslednosti data otevření a uzavření entity

V elementu \<nsesss:Manipulace\> obsahuje dětský element \<nsesss:DatumOtevreni\> stejnou nebo menší hodnotu, než je hodnota elementu \<nsesss:DatumUzavreni\>, pokud poslední uvedený element existuje.

*výsledek* *Stav* *kód vypsané hlášení následující stavu krok*

Element v pořádku 27.5 \<nsesss:DatumOtevreni\> má  
stejnou nebo menší hodnotu,  
než je hodnota elementu  
\<nsesss:DatumUzavreni\>,  
pokud poslední uvedený  
element existuje

## Element chyba 473040 Není v souladu datum 32 \<nsesss:DatumOtevreni\> otevření a datum uzavření nemá stejnou nebo menší spisového plánu, věcné hodnotu, než je hodnota skupiny, typového spisu, elementu součásti, dílu nebo \<nsesss:DatumUzavreni\>, spisu. pokud poslední uvedený element existuje

1.  []{\#__RefHeading___Toc19736_1687973178 .anchor}Kontrola použití elementu SkartacniRizeni u základní entity

Element \<nsesss:SkartacniRizeni\> je uveden v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\> základní entity.

*výsledek* *Stav* *kód vypsané hlášení následující stavu krok*

Element v pořádku 27.6 \<nsesss:SkartacniRizeni\>  
je uveden v hierarchii  
dětských elementů  
\<nsesss:EvidencniUdaje\>,  
\<nsesss:Vyrazovani\>  
základní entity a jedná se o  
posouzení pro předání do  
archivu.

Element v pořádku 27.6 \<nsesss:SkartacniRizeni\>  
není uveden v hierarchii  
dětských elementů  
\<nsesss:EvidencniUdaje\>,  
\<nsesss:Vyrazovani\>  
základní entity a jedná se o  
posouzení pro skartační  
řízení

## Element chyba 473050 Chybí informace o 32 \<nsesss:SkartacniRizeni\> skartačním řízení není uveden v hierarchii základní entity dětských elementů (dokument, spis, díl) \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\> základní entity a jedná se o posouzení pro předání do archivu.

1.  []{\#__RefHeading___Toc19738_1687973178 .anchor}Kontrola souladu datace elementu SkartacniRizeni vs. RokSkartacniOperace

V elementu \<nsesss:SkartacniRizeni\> obsahuje element \<nsesss:Datum\> hodnotu, v níž je uvedený rok větší nebo roven hodnotě uvedené v elementu \<nsesss:RokSkartacniOperace\> uvnitř rodičovského elementu \<nsesss:DataceVyrazeni\> stejné entity.

*výsledek* *Stav* *kód vypsané hlášení následující stavu krok*

V elementu v pořádku 27.7 \<nsesss:SkartacniRizeni\>  
obsahuje element  
\<nsesss:Datum\> hodnotu, v níž  
je uvedený rok větší nebo roven  
hodnotě uvedené v elementu  
\<nsesss:RokSkartacniOperace\>  
uvnitř rodičovského elementu  
\<nsesss:DataceVyrazeni\> stejné  
entity.

V elementu chyba 473070 Není v souladu datum 32 \<nsesss:SkartacniRizeni\> skartačního řízení a roku neobsahuje element skartační operace.  
\<nsesss:Datum\> hodnotu, v níž  
je uvedený rok větší nebo roven  
hodnotě uvedené v elementu  
\<nsesss:RokSkartacniOperace\>  
uvnitř rodičovského elementu  
\<nsesss:DataceVyrazeni\> stejné  
entity.

1.  []{\#__RefHeading___Toc19740_1687973178 .anchor}Kontrola roku skartačního řízení

V elementu \<nsesss:SkartacniRizeni\> obsahuje element \<nsesss:Datum\> hodnotu, která je menší nebo rovna aktuálnímu roku.

*výsledek* *Stav* *kód vypsané hlášení následující stavu krok*

V elementu v pořádku 27.8.1 \<nsesss:SkartacniRizeni\>  
obsahuje element  
\<nsesss:Datum\> hodnotu, v níž  
je uvedený rok větší nebo roven  
hodnotě uvedené v elementu  
\<nsesss:RokSkartacniOperace\>  
uvnitř rodičovského elementu  
\<nsesss:DataceVyrazeni\> stejné  
entity.

V elementu chyba 473080 Není v souladu datum 32 \<nsesss:SkartacniRizeni\> skartačního řízení a  
neobsahuje element aktuální rok.  
\<nsesss:Datum\> hodnotu, v níž  
je uvedený rok větší nebo roven  
hodnotě uvedené v elementu  
\<nsesss:RokSkartacniOperace\>  
uvnitř rodičovského elementu  
\<nsesss:DataceVyrazeni\> stejné  
entity.

1.  []{\#__RefHeading___Toc19742_1687973178 .anchor}Kontrola časových údajů Určeného časového období
    1.  []{\#__RefNumPara__62218_3243952077 .anchor}Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:DatumDo\>, potom je jeho hodnota větší než \<nsesss:DatumOd\>.

*výsledek* *Stav* *kód vypsané hlášení následující stavu krok*

Pokud je v elementu v pořádku 27.8.2 \<nsesss:UrceneCasoveObdobi\>  
uveden dětský element  
\<nsesss:DatumDo\>, je jeho  
hodnota větší než  
\<nsesss:DatumOd\>.

## Pokud je v elementu chyba 474010 Není v souladu rozsah 32 \<nsesss:UrceneCasoveObdobi\> určeného časového období. uveden dětský element \<nsesss:DatumDo\>, jeho hodnota není větší než \<nsesss:DatumOd\>.

1.  []{\#__RefNumPara__63003_3243952077 .anchor}Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:MesicDo\>, potom je jeho hodnota větší než \<nsesss:MesicOd\>.

*výsledek* *Stav* *kód vypsané hlášení následující stavu krok*

Pokud je v elementu v pořádku 27.8.3 \<nsesss:UrceneCasoveObdobi\>  
uveden dětský element  
\<nsesss:MesicDo\>, je jeho  
hodnota větší než  
\<nsesss:MesicOd\>.

Pokud je v elementu chyba 474020 Není v souladu rozsah 32 \<nsesss:UrceneCasoveObdobi\> určeného časového období. uveden dětský element  
\<nsesss:MesicDo\>, jeho  
hodnota není větší než  
\<nsesss:MesicOd\>.

1.  []{\#__RefNumPara__63005_3243952077 .anchor}Pokud je v elementu \<nsesss:UrceneCasoveObdobi\> uveden dětský element \<nsesss:RokDo\>, potom je jeho hodnota větší než \<nsesss:RokOd\>.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Pokud je v elementu v pořádku 27.9 \<nsesss:UrceneCasoveObdobi\>  
uveden dětský element  
\<nsesss:RokDo\>, je jeho  
hodnota větší než  
\<nsesss:RokOd\>.

## Pokud je v elementu chyba 474030 Není v souladu rozsah 32 \<nsesss:UrceneCasoveObdobi\> určeného časového období. uveden dětský element \<nsesss:RokDo\>, jeho hodnota není větší než \<nsesss:RokOd\>.

1.  []{\#__RefHeading___Toc19746_1687973178 .anchor}Kontrola, zda je Dokument jako základní entita zatříděn

Pokud je základní entitou dokument (\<nsesss:Dokument\>), obsahuje v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\>.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Základní entita dokument v pořádku 27.10.1 (\<nsesss:Dokument\>),  
obsahuje v hierarchii  
dětských elementů  
\<nsesss:EvidencniUdaje\>,  
\<nsesss:Trideni\> element  
\<nsesss:MaterskeEntity\>.

Základní entita dokument chyba 474060 Chybí zatřídění 32 (\<nsesss:Dokument\>) dokumentu.  
neobsahuje v hierarchii  
dětských elementů  
\<nsesss:EvidencniUdaje\>,  
\<nsesss:Trideni\> element  
\<nsesss:MaterskeEntity\>.

1.  []{\#__RefHeading___Toc19748_1687973178 .anchor}Kontrola vyplnění příjemce u odeslaného dokumentu

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do

1.  2012 včetně.
2.  []{\#__RefNumPara__63011_3243952077 .anchor}Pokud existuje element \<nsesss:Vyrizeni\> a obsahuje dětský element \<nsesss:DatumOdeslani\>, pak současně obsahuje i element \<nsesss:Prijemce\>.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

V elementu v pořádku 27.10.2 \<nsesss:Vyrizeni\>, který  
obsahuje dětský element  
\<nsesss:DatumOdeslani\>,  
je i element  
\<nsesss:Prijemce\>.

V elementu chyba 474070 Chybí příjemce odeslaného 32 \<nsesss:Vyrizeni\>, který dokumentu.  
obsahuje dětský element  
\<nsesss:DatumOdeslani\>,  
není element  
\<nsesss:Prijemce\>.

1.  []{\#__RefNumPara__63013_3243952077 .anchor}Pokud existuje element \<nsesss:Vyrizeni\> a obsahuje dětský element \<nsesss:Prijemce\>, je uveden i element \<nsesss:DatumOdeslani\>.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

V elementu v pořádku 27.11.1 \<nsesss:Vyrizeni\>, který  
obsahuje dětský element  
\<nsesss:Prijemce\>, je i  
element  
\<nsesss:DatumOdeslani\>.

V elementu chyba 474080 Chybí datum odeslaného 32 \<nsesss:Vyrizeni\>, který dokumentu.  
obsahuje dětský element  
\<nsesss:Prijemce\>, není  
element  
\<nsesss:DatumOdeslani\>.

1.  []{\#__RefHeading___Toc19756_1687973178 .anchor}Kontrola ověření autentizačních prvků

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do

1.  2012 včetně.
2.  []{\#__RefNumPara__63023_3243952077 .anchor}Kontrola přítomnosti strojového zápisu času opatření komponenty (počítačového souboru) elektronickým podpisem, elektronickou značkou nebo časovým razítkem.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Element v pořádku 27.11.2 \<nsesss:CasPouziti\>  
obsahuje atribut datum

Element chyba 475040 Chybí strojový zápis času 32 \<nsesss:CasPouziti\> opatření komponenty  
neobsahuje atribut (počítačového souboru)  
datum elektronickým podpisem,  
elektronickou značkou  
nebo časovým razítkem.

1.  []{\#__RefNumPara__63025_3243952077 .anchor}Kontrola přítomnosti strojový zápis času ověření elektronického podpisu, elektronické značky nebo časového razítka.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Element v pořádku 27.11.3 \<nsesss:CasOvereni\>  
obsahuje atribut datum.

Element chyba 475050 Chybí strojový zápis času 32 \<nsesss:CasOvereni\> ověření elektronického  
neobsahuje atribut podpisu, elektronické  
datum. značky nebo časového  
razítka.

1.  []{\#__RefNumPara__63027_3243952077 .anchor}Kontrola přítomnosti strojového zápisu času, k němuž je vztaženo posuzování platnosti elektronického podpisu, elektronické značky nebo časového razítka.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Element v pořádku 27.11.4 \<nsesss:PosuzovanyOkamzik\>  
obsahuje atribut datum.

Element chyba 475060 Chybí strojový zápis 32 \<nsesss:PosuzovanyOkamzik\> času, k němuž je vztaženo neobsahuje atribut datum. posuzování platnosti  
elektronického podpisu,  
elektronické značky nebo  
časového razítka.

1.  []{\#__RefNumPara__63029_3243952077 .anchor}Kontrola souladu rozsahu platnosti certifikátu elektronického podpisu, elektronické značky nebo časového razítka.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

V elementu v pořádku 27.12 \<nsesss:Platnost\>  
obsahuje dětský element  
\<nsesss:PlatnostOd\>  
menší hodnotu, než je  
hodnota elementu  
\<nsesss:PlatnostDo\>

V elementu chyba 475070 Není v souladu rozsah 32 \<nsesss:Platnost\> platnosti certifikátu  
neobsahuje dětský elektronického podpisu,  
element elektronické značky nebo  
\<nsesss:PlatnostOd\> časového razítka.  
menší hodnotu, než je  
hodnota elementu  
\<nsesss:PlatnostDo\>

1.  []{\#__RefHeading___Toc19760_1687973178 .anchor}Kontrola vyplnění hodnot názvu

Tag \<nsesss:nazev\> musí být vyplněn -- u entit Komponenta, Dokument, Spis, Věcná skupina, Skartační režim, Spisový plán, Typový spis: Název obsahuje krátký popis entity nebo objektu vystihující jejich stručný obsah.

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Tag \<nsesss:nazev\> v pořádku 27.13 není prázdný u entit  
Komponenta,  
Dokument, Spis,  
Věcná skupina,  
Skartační režim,  
Spisový plán, Typový  
spis

Tag \<nsesss:nazev\> upozornění 475090 U entit Komponenta, 27.13 je prázdný u entit Dokument, Spis, Věcná  
Komponenta, skupina, Skartační režim, Dokument, Spis, Spisový plán nebo Typový  
Věcná skupina, spis není vyplněn název  
Skartační režim, (krátký popis entity nebo Spisový plán, Typový objektu vystihující  
spis jejich stručný obsah).

1.  []{\#__RefHeading___Toc19762_1687973178 .anchor}Upozornění na použití prvku neevidence

Použití elementu \<nsesss:neevidence\> je možné pouze ve výjimečných případech: „Sada elementů pro popis entit, které neprošly evidencí dokumentů (např. jde o nalezené dokumenty, dokumenty politických představitelů, publikace). Tento prvek řeší výjimečné případy podchycení neevidovaných entit."

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Element v pořádku 27.14 \<nsesss:neevidence\>  
není uveden.

Element upozornění 475100 Jde o neevidovaný 27.14 \<nsesss:neevidence\> dokument.  
je uveden.

1.  []{\#__RefHeading___Toc19764_1687973178 .anchor}Kontrola, zda jsou vyřešeny konflikty skartačních režimů -- skartační lhůty

Pokud je základní entitou díl (\<nsesss:Dil\>) nebo spis (\<nsesss:Spis\>), potom v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Vyrazovani\>, \<nsesss:SkartacniRezim\> obsahuje element \<nsesss:SkartacniLhuta\> hodnotu, která je rovna nejvyšší skartační lhůtě dětské entity dokument (\<nsesss:Dokument\>) nebo v případě dílu i entity spis (\<nsesss:Spis\>).

*výsledek* *stav* *kód vypsané hlášení následující stavu krok*

Hodnota elementu v pořádku 27.15 \<nsesss:SkartacniLhuta\>  
Dílu nebo Spisu je rovna  
nejvyšší skartační lhůtě  
dětské entity spis nebo  
dokument  
(\<nsesss:Dokument\>).

Hodnota elementu chyba 476010 U dílu, spisu nebo 32 \<nsesss:SkartacniLhuta\> dokumentu je chybně  
Dílu nebo Spisu není rovna uvedena skartační lhůta  
nejvyšší skartační lhůtě (nebyl vyřešen konflikt  
dětské entity spis nebo skartačních režimů při  
dokument přetřídění)  
(\<nsesss:Dokument\>).

1.  []{\#__RefHeading___Toc19766_1687973178 .anchor}Kontrola spisových znaků v seskupení

Pokud je základní entitou díl (\<nsesss:Dil\>) nebo spis (\<nsesss:Spis\>), potom v hierarchii dětských elementů \<nsesss:EvidencniUdaje\>, \<nsesss:Trideni\>, obsahují elementy \<nsesss:JednoduchySpisovyZnak\> a \<nsesss:PlneUrcenySpisovyZnak\> hodnotu, která je shodná s příslušnými hodnotami dětské entity dokument (\<nsesss:Dokument\>).

výsledek stav kód vypsané hlášení následující stavu krok

Hodnoty elementů v pořádku 28.1 \<nsesss:JednoduchySpisovyZnak\> a  
\<nsesss:PlneUrcenySpisovyZnak\>  
základních entit Díl nebo Spis se  
shodují s příslušnými hodnotami  
dětské entity dokument  
(\<nsesss:Dokument\>)

## Hodnoty elementů chyba 476020 Dílu nebo spis má odlišný 32 \<nsesss:JednoduchySpisovyZnak\> a spisový znak než \<nsesss:PlneUrcenySpisovyZnak\> zatříděný dokument. základních entit Díl nebo Spis se neshodují s příslušnými hodnotami dětské entity dokument (\<nsesss:Dokument\>)

1.  []{\#__RefHeading___Toc199151_1622069679 .anchor}Kontrola spisového znaku

Při kontrole spisového znaku je uzavřená množina oddělovačů

„ " (mezera),

b) „--" (pomlčka),

c) „/" (lomítko),

d) „." (tečka).

podle NSESSS bod 3.1.12. Dále se předpokládá, že znak používaný v jedné eSSl jako oddělovač tento význam v jiné eSSl mít nemusí. V důsledku toho bude kontrola probíhat jako ověření, že spisový znak entity začíná řetězcem A, který je roven spisovému znaku nadřazené věcné skupiny nebo součásti, a končí řetězcem B, který je roven jednoduchému spisovému znaku entity. Celková délka spisového znaku pak musí být větší než součet délek řetězců A a B. U nejvýše postavené věcné skupiny je spisový znak roven jednoduchému spisovému znaku.

1.  []{\#__RefHeading___Toc199153_1622069679 .anchor}Kontrola vyplnění jednoduchého spisového znaku u věcných skupin

Element \<nsesss:JednoduchySpisovyZnak\> a nesmí být prázdný.

Výsledek stav kód vypsané hlášení následující stavu krok

Hodnoty elementů v pořádku 28.2.1 \<nsesss:JednoduchySpisovyZnak\> a  
\<nsesss:PlneUrcenySpisovyZnak\>  
jsou vyplněny.

Element chyba 476030 Některá z entit nemá uvedený 32 \<nsesss:JednoduchySpisovyZnak\> jednoduchý spisový znak (některý  
není vyplněn. z elementů  
\<nsesss:JednoduchySpisovyZnak\>  
není vyplněn).

1.  []{\#__RefHeading___Toc199155_1622069679 .anchor}Kontrola plně určeného spisového znaku u věcné skupiny
    1.  []{\#__RefHeading___Toc26936_4049285487 .anchor}Kontrola spisového znaku u nejvýše postavené věcné skupiny

Jednoduchý spisový znak musí být roven spisovému znaku.

výsledek stav kód vypsané hlášení následující stavu krok

Spisový znak je v pořádku 28.2.2 roven jednoduchému  
spisovému znaku

Spisový znak není chyba 476060 Spisový znak věcné 32 roven jednoduchému skupiny *„skupinaX"*  
spisovému znaku neodpovídá jejímu  
postavení v hierarchické  
struktuře spisového  
plánu.

1.  []{\#__RefHeading___Toc26938_4049285487 .anchor}Kontrola spisového znaku dceřiné věcné skupiny

Pro každou dceřinou věcnou skupinu uvedenou ve strukturální mapě musí spisový znak vyhovovat následujícím podmínkám:

a) Začíná řetězcem, který se roven spisovému znaku nadřazené věcné skupiny

b) Končí řetězcem, který se roven jednoduchému spisovému znaku.

c) Je delší než součet spisového znaku nadřazené věcné skupiny a jednoduchému spisovému znaku.

výsledek stav kód vypsané hlášení následující stavu krok

Spisový znak věcné v pořádku 28.3 skupiny splňuje  
definované podmínky

Spisový znak věcné chyba 476060 Spisový znak věcné 32 skupiny nesplňuje skupiny *„skupinaX"*  
definované podmínky neodpovídá jejímu  
postavení v hierarchické  
struktuře spisového  
plánu.

1.  []{\#__RefHeading___Toc199157_1622069679 .anchor}Kontrola struktury spisového znaku u součásti

Pro každou součást uvedenou ve strukturální mapě musí spisový znak vyhovovat následujícím podmínkám:

a) Začíná řetězcem, který se roven spisovému znaku nadřazené věcné skupiny

b) Končí řetězcem, který se roven jednoduchému spisovému znaku.

c) Je delší než součet spisového znaku nadřazené věcné skupiny a jednoduchému spisovému znaku.

výsledek stav kód vypsané hlášení následující stavu krok

Spisový znak v pořádku 28.4 součásti odpovídá  
definovaným  
podmínkám

Spisový znak chyba 476070 Spisový znak součásti 32 součásti neodpovídá *„součástX"* neodpovídá  
definovaným jejímu postavení v  
podmínkám hierarchické struktuře  
spisového plánu.

1.  []{\#__RefHeading___Toc199159_1622069679 .anchor}Kontrola spisového znaku u typového spisu

Jednoduchý spisový znak a spisový znak typového spisu musí být shodný se spisovým znakem a jednoduchým spisovým znakem nejbližší nadřazené věcné skupiny.

výsledek stav kód vypsané hlášení následující stavu krok

Spisové znaky entity v pořádku 28.5 typový spis jsou  
stejné jako u  
nejbližší nadřazené  
věcné skupiny

Spisové znaky entity chyba 476080 Spisové znaky entity 32 typový spis a typový spis a nejbližší  
nejbližší nadřazené nadřazené věcné skupiny  
věcné skupiny se se liší.  
liší.

1.  []{\#__RefHeading___Toc23968_527687288 .anchor}Kontrola přítomnosti tagu UrcenoProTypovéSpisy

Jedná-li se o věcnou skupinu určenou pro typové spisy, musí být uveden v hierarchnii VecnaSkupina/EvidencniUdaje atribut \<UrcenoProTypoveSpisy\>. Jinak se předpokládá, že věná skupina neobsahuje typové spisy.

Požadavek NSESSS, bod 1.51

Výsledek stav kód vypsané hlášení následující stavu krok

Jedná se o věcnou skupinu v pořádku 28.6 obsahující typové spisy a  
je označena tagem  
\<UrcenoProTypoveSpisy\>

Ve věcné skupině nejsou chyba nová Věcná skupina je určena 32 typové spisy a je označena pro typové spisy, ale  
tagem obsahuje pouze spisy nebo \<UrcenoProTypoveSpisy\> dokumenty.

‍Ve věcné skupině jsou chyba nová Věcná skupina, která není 32 typové spisy a není určena pro typové spisy,  
označena tagem je obsahuje.  
\<UrcenoProTypoveSpisy\>

1.  []{\#__RefHeading___Toc199161_1622069679 .anchor}Kontrola spisového znaku u základní entity

Jednoduchý spisový znak a spisový znak základní entity musí být shodný se spisovým znakem a jednoduchým spisovým znakem nejbližší nadřazené entity (věcné skupiny pro spis a dokument nebo součásti pro díl).

výsledek stav kód vypsané hlášení následující stavu krok

Spisové znaky v pořádku 28.7 základní entity a  
nejbližší nadřazené  
entity jsou shodné.

Spisové znaky chyba 476090 Spisové znaky základní 32 základní entity a entity a nejbližší  
nejbližší nadřazené nadřazené entity se liší. entity se liší.

1.  []{\#__RefNumPara__14706_2589438302 .anchor}Kontrola existence křížového odkazu

Dle NSESSS, ustanovení 9.2.2. , obsahuje balíček SIP mimo jiné všechny pevnými křížovými odkazy propojené spisy. Je proto třeba ověřit, zda každý pevný křížový odkaz odkazuje na entitu umístěnou v SIP.

Požadavek NSESSS 4.1.2 („ESSL umožňuje uživatelské roli vytvořit pevný křížový odkaz v případě připojení spisu k jinému spisu")

Požadavek NSESSS 4.1.3 („ESSL nedovolí vytvářet pevné křížové odkazy na spisy v dílu typového spisu")

výsledek stav kód vypsané hlášení následující stavu krok

Pevné křížové odkazy v pořádku 28.8 odkazují na entity,  
které jsou v SIP

Pevný křížový odkaz chyba 476100 Pevný křížový odkaz 32 odkazuje na entitu, odkazuje na entitu,která  
která se v SIP se v SIP nevyskytuje  
nevyskytuje

Pevný křížový odkaz chyba xxxxxx Pevný křížový odkaz nelze 32 je umístěn na použít na dokument.  
dokumentu

## Pevný křížový odkaz chyba xxxxxx Pevným křížovým odkazem 32 je připojen ke nelze propojovat spisy spisu, který je vložené do typových vložený do dílu spisů. typového spisu.

1.  []{\#__RefHeading___Toc26425_2995305414 .anchor}Kontrola spisového znaku entit spojených křížovým odkazem

ESSL nejpozději při uzavření spisu obsahujícího pevný křížový odkaz přetřídí jeden ze spisů do věcné skupiny ke druhému spisu. Spisy spojené pevným křížovým odkazem, tudíž mají stejný spisový znak.

Požadavek NSESSS, body 4.1.4, 4.1.5 ,

výsledek stav kód vypsané hlášení následující stavu krok

Entity spojené v pořádku 29.1 pevným křížovým  
odkazem mají stejný  
spisový znak

Entity spojené chyba 476110 Entity spojené pevným 32 pevným křížovým křížovým odkazem mají  
odkazem mají odlišný odlišný spisový znak  
spisový znak

1.  []{\#__RefHeading___Toc31671_2037256604 .anchor}Kontrola komponent

Při validaci probíhá kontrola přiložených komponent z hlediska popisných metadat a identifikovaných datových formátů.

Každá komponenta musí být alespoň v jedné své verzi ve formátu, který odpovídá Formátovým pravidlům Národního archivu; tzn. buď ve výstupním datovém formátu dle § 23 vyhlášky 259/2012 Sb., o podrobnostech výkonu spisové služby v platném znění, pokud výstupní datový formát pro daný typ dokumentu existuje, nebo ve formátu nativním ev. ve formátu doporučeném Formátovými pravidly NA.

1.  []{\#__RefHeading___Toc31673_2037256604 .anchor}Pořadí komponent

Pořadí komponent v rámci jednoho dokumentu tvoří vzestupnou a souvislou řadu počínaje 1. Nuly na začátku se tolerují.

Uplatní se i pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně; platí pro digitální i analogové dokumenty; platí pro výběr archiválií i pro předání do archivu.

výsledek stav kód vypsané hlášení následující stavu krok

Alespoň jedna z v pořádku 29.2 uvedených komponent  
dokumentu má číslo  
pořadí 1.

Žádná z uvedených chyba 480010 V rámci jednoho dokumentu 32 komponent dokumentu v komponentě s nejnižší  
nemá číslo pořadí 1. hodnotou attributu  
"poradi" není hodnota  
atributu "poradi" rovna 1.

1.  []{\#__RefHeading___Toc31675_2037256604 .anchor}Pořadí a verze komponenty

Všechny verze jedné komponenty musí mít stejné číslo pořadí.

Uplatní se i pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně; platí pro digitální i analogové dokumenty; platí pro výběr archiválií i pro předání do archivu.

výsledek stav kód vypsané hlášení následující stavu krok

Všechny komponenty s v pořádku 29.3 totožným číslem  
pořadí se v rámci  
jednoho dokumentu  
liší číslem verze.

## V rámci jednoho chyba 480020 V rámci jednoho dokumentu 32 dokumentu se se vyskytuje více vyskytuje více komponent se stejnou komponent se stejným hodnotou atributu číslem pořadí a "poradi", které se neliší se číslem neliší hodnotou atributu verze. "verze".

1.  []{\#__RefHeading___Toc31677_2037256604 .anchor}Pořadí a druh komponenty

Všechny komponenty se stejným číslem pořadí jsou označeny shodným textem druhu komponenty. Druh komponenty musí být vyplněn.

Uplatní se i pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně; platí pro digitální i analogové dokumenty; platí pro výběr archiválií i pro předání do archivu.

výsledek stav kód vypsané hlášení následující stavu krok

Atribut „druh" prvku chyba 480030 Atribut „druh" není 32 „Komponenta" je vyplněn.  
prázdný.

Všechny komponenty v pořádku 29.4 se stejným číslem  
pořadí obsahují  
stejný text v  
atributu „druh" v  
rámci jednoho  
dokumentu.

## Všechny komponenty chyba 480040 V rámci jednoho dokumentu 32 se stejným číslem se vyskytuje více pořadí neobsahují komponent se stejnou stejný text v hodnotou atributu atributu „druh" v „poradi" a různými rámci jednoho hodnotami atributu dokumentu. „druh"*.*

1.  []{\#__RefHeading___Toc31679_2037256604 .anchor}Forma uchování a identifikace Výstupních datových formátů

Nejedná-li se o formu uchování „*kontejner*" nebo „*digitalizát*" nejnovější verze komponenty digitálního dokumentu v SIP musí být ve výstupním datovém formátu, pokud je stanoven (srv. Formátová pravidla NA), a musí být označena formou uchování jako „*Originál*" nebo „*Originál ve výstupním datovém formátu*".

Jedná-li se o formu uchování „*kontejner*", pak musí být v dokumentu přítomna alespoň jedna další komponenta s jiným pořadím (NSESSS, bod 2.4.3). (Z kontejneru musí být vždy samostatně zpracovány všechny komponenty). Nejnovější verze této další komponenty/komponent digitálního dokumentu v SIP musí být ve výstupním datovém formátu, pokud je stanoven (srv. Formátová pravidla NA), a musí být označena/označeny formou uchování jako „*Originál*" nebo „*Originál ve výstupním datovém formátu*".

Jedná-li se o formu uchování „*digitalizát*", musí jeho nejnovější verze být ve výstupním datovém formátu, pokud je stanoven (srv. Formátová pravidla NA).

Do SIP se povinně přidává verze s označením formy uchování „*Originál*" a nejméně poslední verze komponenty.

„*Originál ve výstupním datovém formátu*" musí být skutečně ve výstupním datovém formátu.

Není-li „*Originál*" ve výstupním datovém formátu, musí existovat „*Originál ve výstupním datovém formátu*".

Jestliže je „*Originál*" ve výstupním datovém formátu, nemusí být přidána verze s formou uchování „*Originál ve výstupním datovém formátu*".

„*Koncept*" nemusí být ve výstupním datovém formátu.

Pokud pro komponentu neexistuje výstupní datový formát dle § 23 Vyhlášky, označí se jako „*Originál*".

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně; platí pro digitální dokumenty; platí pro předání do archivu.

**Použití Formátových pravidel NA:**

Odpovídá Formátovým pravidlům = tzn. ve Formátových pravidlech je alespoň v jednom ze sloupců „Výstupní formát" nebo „Výstupní formát alternativně" označeno jako výstupní datový formát nebo možno ponechat.

Neodpovídá Formátovým pravidlům = tzn. ve Formátových pravidlech je ve všech sloupcích „Výstupní formát" a „Výstupní formát alternativně", pokud jsou vyplněny, uveden odkaz na odstavec §23 vyhlášky 259/2012 Sb., podle nějž je nutné daný formát převést na výstupní datový formát; nebo je uveden jiný doporučený formát; nebo je vyžadováno rozbalení a poté převedení jednotlivých komponent.

Očekávaný formát nebo akce = formát nebo akce, které jsou uvedeny ve Formátových pravidlech ve sloupcích „Výstupní formát" a „Výstupní formát alternativně"

Individuální posouzení archivářem = uplatní se, pokud se v jednom ze sloupců „Výstupní formát" nebo „Výstupní formát alternativně" vyskytuje hodnota Individuální posouzení archivářem. Archiv musí posoudit hodnost uložení komponenty v předloženém formátu ad hoc.

1.  []{\#__RefHeading___Toc25240_527687288 .anchor}Kontejnerové formáty v SIPUKontejnerovými formáty jsou např. ASiC, FO/ZFO, EML, ISDOCX, ZIP, PDF/A a lze je přidávat do SIP jako samostatnou komponentu s vyznačením formy uchování „*kontejner*"

Požadavky NSESSS kapitoly 2.4.

výsledek stav kód vypsané hlášení následující stavu krok

Komponenta má formu v pořádku 29.4.2 uchování  
„*kontejner*" a  
jedná se o  
kontejnerový formát  
(srv. Formátová  
pravidla NA)

Komponenta má formu chyba nová Komponenta má formu 32 uchování uchování „kontejner" a  
„*kontejner*" a nejedná se o kontejnerový nejedná se o formát (srv. Formátová  
kontejnerový formát pravidla NA)  
(srv. Formátová  
pravidla NA)

‍Komponenta má formu V pořádku Přeskočit u uchování „kontejneru „*kontejner*" a v kontroly dokumentu je alespoň Chyba: zdroj jedna další odkazu komponenta s jiným nenalezen pořadím, formou  
uchování  
„*Originál*" nebo  
„*Originál ve  
výstupním datovém  
formátu*"

## ‍‍Komponenta má formu chyba nová Kontejner xxxnázev 32 uchování souboruxxx není rozbalen. „*kontejner*" a v dokumentu není alespoň jedna další komponenta s jiným pořadím, formou uchování „*Originál*" nebo „*Originál ve výstupním datovém formátu*"

1.  []{\#__RefHeading___Toc25242_527687288 .anchor}Kontrola formy uchování

\+-------------------+-----+-----+-------------------------+-----------+ \| výsledek \| s \| kód \| vypsané hlášení \| ná \| \| \| tav \| st \| \| sledující \| \| \| \| avu \| \| krok \| +===================+=====+=====+=========================+===========+ \| Hodnota atributu \| v \| \| \| 31 \| \| \\ \| p \| \| \| \| \| \<forma_uchovani\> \| ořá \| \| \| \| \| je *Originál* \| dku \| \| \| \| \| nebo \| \| \| \| \| \| *digitalizát* a \| \| \| \| \| \| příslušný soubor \| \| \| \| \| \| odpovídá \| \| \| \| \| \| Formátovým \| \| \| \| \| \| pravidlům \| \| \| \| \| +-------------------+-----+-----+-------------------------+-----------+ \| Hodnota atributu \| v \| \| \| 31 \| \| \\ \| p \| \| \| \| \| \<forma_uchovani\> \| ořá \| \| \| \| \| je *Originál ve \| dku \| \| \| \| \| výstupním datovém \| \| \| \| \| \| formátu* a \| \| \| \| \| \| příslušný soubor \| \| \| \| \| \| odpovídá \| \| \| \| \| \| Formátovým \| \| \| \| \| \| pravidlům (tzn. \| \| \| \| \| \| je ve výstupním \| \| \| \| \| \| datovém formátu). \| \| \| \| \| +-------------------+-----+-----+-------------------------+-----------+ \| Hodnota atributu \| ch \| 480 \| Komponenta ...., poradi \| 32 \| \| \\ \| yba \| 110 \| = ... s formou \| \| \| \<forma_uchovani\> \| \| \| uchování "originál ve \| \| \| je *Originál ve \| \| \| výstupním datovém \| \| \| výstupním datovém \| \| \| formátu" není ve \| \| \| formátu* a \| \| \| výstupním datovém \| \| \| příslušný soubor \| \| \| formátu: identifikovaný \| \| \| neodpovídá \| \| \| formát/ očekávaný \| \| \| Formátovým \| \| \| formát \| \| \| pravidlům (tzn. \| \| \| \| \| \| není ve výstupním \| \| \| popř. \| \| \| datovém formátu \| \| \| \| \| \| nebo nutno \| \| \| Komponentu ..., poradi \| \| \| rozbalit). \| \| \| = ... nutno rozbalit. \| \| +-------------------+-----+-----+-------------------------+-----------+ \| Hodnota atributu \| v \| \| \| 32 \| \| \\ \| p \| \| \| \| \| \<forma_uchovani\> \| ořá \| \| \| \| \| je *Originál,* \| dku \| \| \| \| \| příslušný soubor \| \| \| \| \| \| neodpovídá \| \| \| \| \| \| Formátovým \| \| \| \| \| \| pravidlům a k \| \| \| \| \| \| dané komponentě \| \| \| \| \| \| existuje vyšší \| \| \| \| \| \| verze s \| \| \| \| \| \| \< \| \| \| \| \| \| formou_uchování\> \| \| \| \| \| \| *Originál* nebo \| \| \| \| \| \| *Originál ve \| \| \| \| \| \| výstupním datovém \| \| \| \| \| \| formátu*, která \| \| \| \| \| \| odpovídá \| \| \| \| \| \| Formátovým \| \| \| \| \| \| pravidlům \| \| \| \| \| +-------------------+-----+-----+-------------------------+-----------+ \| Hodnota atributu \| ch \| 480 \| Komponenta ..., poradi \| 32 \| \| \\ \| yba \| 120 \| = ... s formou \| \| \| \<forma_uchovani\> \| \| \| uchování "originál" \| \| \| je *Originál*, \| \| \| nesplňuje Formátová \| \| \| příslušný soubor \| \| \| pravidla NA. Komponenta \| \| \| neodpovídá \| \| \| splňující Formátová \| \| \| Formátovým \| \| \| pravidla NA se stejným \| \| \| pravidlům a k \| \| \| "poradi" a formou \| \| \| dané komponentě \| \| \| uchování „originál" \| \| \| neexistuje vyšší \| \| \| nebo „originál ve \| \| \| verze s \| \| \| výstupním datovém \| \| \| \< \| \| \| formátu" v dokumentu \| \| \| formou_uchování\> \| \| \| není. \| \| \| *Originál* nebo \| \| \| \| \| \| *Originál ve \| \| \| identifikovaný \| \| \| výstupním datovém \| \| \| formát/očekávaný formát \| \| \| formátu.* \| \| \| \| \| \| \| \| \| popř. \| \| \| \| \| \| \| \| \| \| \| \| Komponentu ...., poradi \| \| \| \| \| \| = ... nutno rozbalit. \| \| +-------------------+-----+-----+-------------------------+-----------+ \| ‍Hodnota atributu \| V \| \| \| 31 \| \| \\ \| p \| \| \| \| \| \<forma_uchovani\> \| ořá \| \| \| \| \| je \| dku \| \| \| \| \| „*digitalizát",* \| \| \| \| \| \| příslušný soubor \| \| \| \| \| \| neodpovídá \| \| \| \| \| \| Formátovým \| \| \| \| \| \| pravidlům a k \| \| \| \| \| \| dané komponentě \| \| \| \| \| \| existuje vyšší \| \| \| \| \| \| verze s \| \| \| \| \| \| \< \| \| \| \| \| \| formou_uchování\> \| \| \| \| \| \| *digitalizát* \| \| \| \| \| \| nebo *Originál ve \| \| \| \| \| \| výstupním datovém \| \| \| \| \| \| formátu*, která \| \| \| \| \| \| odpovídá \| \| \| \| \| \| Formátovým \| \| \| \| \| \| pravidlům \| \| \| \| \| +-------------------+-----+-----+-------------------------+-----------+ \| ‍Hodnota atributu \| ch \| n \| \| 32 \| \| \\ \| yba \| ová \| \| \| \| \<forma_uchovani\> \| \| \| \| \| \| je \| \| \| \| \| \| „*digitalizát",* \| \| \| \| \| \| příslušný soubor \| \| \| \| \| \| neodpovídá \| \| \| \| \| \| Formátovým \| \| \| \| \| \| pravidlům a k \| \| \| \| \| \| dané komponentě \| \| \| \| \| \| existuje vyšší \| \| \| \| \| \| verze s \| \| \| \| \| \| \< \| \| \| \| \| \| formou_uchování\> \| \| \| \| \| \| d*igitalizát* \| \| \| \| \| \| nebo *Originál ve \| \| \| \| \| \| výstupním datovém \| \| \| \| \| \| formátu*, která \| \| \| \| \| \| odpovídá \| \| \| \| \| \| Formátovým \| \| \| \| \| \| pravidlům \| \| \| \| \| +-------------------+-----+-----+-------------------------+-----------+ \| Pro „*koncept*" \| ch \| 480 \| Pro komponentu ..., \| 32 \| \| není \| yba \| 130 \| poradi = ... v \| \| \| „*Originál*", \| \| \| dokumentu není \| \| \| není "*Originál \| \| \| komponenta se stejným \| \| \| ve výstupním \| \| \| "poradi" a formou \| \| \| datovém formátu*" \| \| \| uchování "originál" \| \| \| \| \| \| nebo "originál ve \| \| \| \| \| \| výstupním datovém \| \| \| \| \| \| formátu". \| \| \| \| \| \| \| \| \| \| \| \| identifikovaný \| \| \| \| \| \| formát/očekávaný formát \| \| +-------------------+-----+-----+-------------------------+-----------+ \| Hodnota atributu \| ch \| 480 \| U komponenty ... je \| 32 \| \| \\ \| yba \| 140 \| vyžadováno individuální \| \| \| \<forma_uchovani\> \| \| \| posouzení archivářem. \| \| \| je *Originál,* \| \| \| \| \| \| jedná se o \| \| \| identifikovaný formát/ \| \| \| nejvyšší verzi \| \| \| očekávaný formát \| \| \| dané komponenty a \| \| \| \| \| \| podle Formátových \| \| \| \| \| \| pravidel je \| \| \| \| \| \| vyžadováno \| \| \| \| \| \| individuální \| \| \| \| \| \| posouzení \| \| \| \| \| \| archivářem. \| \| \| \| \| +-------------------+-----+-----+-------------------------+-----------+ \| Formát nebyl \| ch \| 480 \| U komponenty ... se \| 32 \| \| identifikován \| yba \| 150 \| nepodařilo \| \| \| \| \| \| identifikovat formát, \| \| \| \| \| \| je vyžadováno \| \| \| \| \| \| individuální posouzení \| \| \| \| \| \| archivářem. \| \| +-------------------+-----+-----+-------------------------+-----------+

1.  []{\#__RefHeading___Toc31655_2721303823 .anchor}Validace pro potřeby skartačního řízení

Samostatná validace pro potřeby skartačního řízení vypuštěna. Odchylky od celé validace byly zapracovány do existujících testů.

1.  []{\#__RefNumPara__63037_3243952077 .anchor}SIP je validní
2.  []{\#__RefNumPara__19244_1687973178 .anchor}Konec
