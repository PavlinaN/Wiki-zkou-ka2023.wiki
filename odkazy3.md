# Přehled změn

| verze    | datum       | popis změn                                                                                                                                                   |
|----------|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 45       |             | Výchozí podoba nové verze určené pro validaci SIP podle NSeSSS verze 4                                                                                       |
| ‍45.04    |             | Zaneseny podněty P. Nimrichtrové                                                                                                                             |
| ‍04.02.02 | 15. 9. 2023 | Změna označování verze Upraveny kontroly do Kontrola zda potomci elementu\<mets:mets\>, kromě elementu \<nssess:jineudaje\> neobsahují atribut xmlns včetně. |
| ‍04.02.03 | 22. 9. 2023 | Přijaty starší změny. Doplněny nové úpravy do kapitoly 19.x včetně                                                                                           |
| ‍04.02.04 |             |                                                                                                                                                              |
| ‍04.02.05 |             |                                                                                                                                                              |
| ‍04.02.06 |             |                                                                                                                                                              |
| ‍04.02.07 |             | Odstraněny komentáře. Vypořádány změny.                                                                                                                      |
| ‍04.02.08 |             | Upravena podmínka 25.6 Kontrola vyplnění jména ze jmenného rejstříku.                                                                                        |

1.  Kontrola, zda je posuzovaný SIP adresář nebo ZIP

Kontroluje se, zda má posuzovaný SIP podobu adresáře nebo je zabalen metodou ZIP.

Požadavek NSESSS 9.2.11.

| *výsledek*                     | *stav*    | *kód stavu* | *vypsané hlášení*                                    | *následující krok* |
|--------------------------------|-----------|-------------|------------------------------------------------------|--------------------|
| Posuzovaný SIP je adresář      | v pořádku |             |                                                      | 4                  |
| Posuzovaný SIP je ZIP          | v pořádku |             |                                                      | 3                  |
| Posuzovaný SIP má jinou podobu | chyba     | 400110      | Předložený SIP nemá podobu adresáře nebo ZIP balíku. | 32                 |

1.  Kontrola, zda lze ZIP rozbalit

Kontroluje se, zda je došlý soubor typu zip. Zároveň se kontroluje, zda přípona souboru odpovídá formátu.

| *výsledek*                 | *stav*    | *kód stavu* | *vypsané hlášení*                  | *následující krok* |
|----------------------------|-----------|-------------|------------------------------------|--------------------|
| ZIP se podařilo rozbalit   | v pořádku |             |                                    | 3                  |
| ZIP se nepodařilo rozbalit | chyba     | 400120      | Soubor ZIP se nepodařilo rozbalit. | 32                 |

1.  Kontrola, zda ZIP obsahuje právě jeden adresář

Požadavek NSESSS 9.2.11.

| *výsledek*                                                                                           | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                     | *následující krok* |
|------------------------------------------------------------------------------------------------------|-----------|-------------|-------------------------------------------------------------------------------------------------------|--------------------|
| Zip po rozbalení obsahuje v kořeni právě jeden adresář, jehož jméno je shodné s názvem ZIP souboru   | v pořádku |             |                                                                                                       | 4                  |
| Zip po rozbalení neobsahuje právě jeden adresář                                                      | chyba     | 400130      | Obsah zip souboru není v jediném adresáři.                                                            | 32                 |
| Zip po rozbalení obsahuje v kořeni právě jeden adresář, jehož jméno není shodné s názvem ZIP souboru | chyba     | 400140      | Jméno root adresáře v zip souboru musí být shodné se jménem zip souboru až na extenzi. Není tomu tak. | 32                 |

1.  Kontrola, zda SIP obsahuje soubor mets.xml

Požadavek NSESSS 9.2.6.

| *výsledek*              | *stav*    | *kód stavu* | *vypsané hlášení*                                  | *následující krok* |
|-------------------------|-----------|-------------|----------------------------------------------------|--------------------|
| SIP obsahuje mets.xml   | v pořádku |             |                                                    | 5                  |
| SIP neobsahuje mets.xml | chyba     | 400150      | Soubor mets.xml na očekávaném místě nebyl nalezen. | 32                 |

1.  Kontrola, zda SIP obsahuje mimo podadresář komponenty jiný soubor než mets.xml

Požadavek NSESSS 9.2.10.

| *výsledek*                                                         | *stav*    | *kód stavu* | *vypsané hlášení*                                                    | *následující krok* |
|--------------------------------------------------------------------|-----------|-------------|----------------------------------------------------------------------|--------------------|
| SIP neobsahuje mimo podadresář komponenty jiný soubor než mets.xml | v pořádku |             |                                                                      | 6                  |
| SIP obsahuje mimo podadresář komponenty jiný soubor než mets.xml   | chyba     | 400160      | Na adresářové úrovni souboru mets.xml je jiný soubor nežli mets.xml. | 32                 |

1.  Kontrola zda SIP obsahuje pouze jeden podadresář a zda se jmenuje komponenty

Požadavek NSESSS 9.2.10.

| *výsledek*                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                                       | *následující krok* |
|------------------------------------------------|-----------|-------------|-------------------------------------------------------------------------|--------------------|
| SIP neobsahuje žádný podadresář                | v pořádku |             |                                                                         | 7                  |
| SIP obsahuje právě jeden podadresář komponenty | v pořádku |             |                                                                         | 7                  |
| SIP obsahuje jiný podadresář než komponenty    | chyba     | 400170      | Na adresářové úrovni souboru mets.xml je jiný adresář nežli komponenty. | 32                 |

1.  Kontrola, zda není použit BOM (Byte Order Mark)

Dle NSeSSS je znakovou sadou souboru XML Unicode/UCS v kódování UTF 8 bez BOM (Byte order mark). Ověřuje se, zda soubor nezačíná skvencí bytů 0xEF 0xBB 0xBF (UTF-8), 0xFE 0xFF (UTF-16 big endian) nebo 0xFF 0xFE (UTF-16 little endian).

Požadavek NSESSS 9.2.9.

| *výsledek*    | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                                | *následující krok* |
|---------------|-----------|-------------|----------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Nenalezen BOM | v pořádku |             |                                                                                                                                  | 8                  |
| Nalezen BOM   | chyba     | 400310      | Nalezen BOM (Byte Order Mark). Dle NSeSSS (požadavek 9.2.9 ) je znakovou sadou souboru XML Unicode/UCS v kódování UTF 8 bez BOM. | 32                 |

1.  Zjištění verze NSeSSS dle XML

Zjišťuje se, zda je zaslaný SIP vytvořený dle verze 2, 3 či 4 NSESSS. Zjišťuje se výskyt řetězce xmlns:nsesss=“<http://www.mvcr.cz/nses>ss/v1“, xmlns:nsesss=“<http://www.mvcr.cz/nsesss/v2>“, xmlns:nsesss=“http://www.mvcr.cz/nsesss/v3“ v elementu \<mets:mets\> nebo xmlns:nsesss=“http://www.mvcr.cz/nsesss/v4“.

| *výsledek*                                                                                                                                                                                                           | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                                                                 | *následující krok*                                  |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------|
|                                                                                                                                                                                                                      | chyba     | 400400      | Nepodařilo se načíst mets.xml jako textový soubor.                                                                                                                | 32                                                  |
|                                                                                                                                                                                                                      | chyba     | 400410      | mets.xml neobsahuje element \<mets:mets\>.                                                                                                                        | 32                                                  |
| XML obsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v1“                                                                                                                                                     | chyba     | 400420      | SIP je vytvořen dle verze 1 NSESSS, což není přípustné.                                                                                                           | 32                                                  |
| XML obsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v2“                                                                                                                                                     | chyba     | 400430      | SIP je vytvořen dle verze 2 NSeSSS (VMV 64/2012), což není přípustné. Od 4. 7. 2018 musí být SIP tvořen dle aktuální verze NSeSSS (VMV 57/2017) nebo MV 42/2023). | 32                                                  |
| XML obsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v3“                                                                                                                                                     | v pořádku |             |                                                                                                                                                                   | Kontroly pokračují podle pravidel podle VMV 57/2017 |
| XML obsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v4“                                                                                                                                                     | v pořádku |             |                                                                                                                                                                   | 9                                                   |
| XML neobsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v1“, xmlns:nsesss=“http://www.mvcr.cz/nsesss/v2“, xmlns:nsesss=“http://www.mvcr.cz/nsesss/v3“ ani řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v4“ | chyba     | 400440      | Nepodařilo se zjistit verzi NSeSSS                                                                                                                                | 32                                                  |

1.  Kontrola délky názvu SIP

Kontrola názvu SIP, že obsahuje pouze pouze písmena latinské abecedy bez diakritiky, čísla a znaky „_“ (podtržítko) a „–“ (pomlčka) a jeho délka nepřekročí 64 znaků.

Požadavek NSESSS 9.2.12.

| *výsledek*                                                    | *stav*    | *kód stavu* | *vypsané hlášení*                                                 | *následující krok* |
|---------------------------------------------------------------|-----------|-------------|-------------------------------------------------------------------|--------------------|
| Název je kratší než 65 znaků a neobsahuje znaky s diakritikou | v pořádku |             |                                                                   | 10                 |
| Název je delší než 64 znaků                                   | chyba     | 400180      | Délka názvu SIP je delší než povolených 64 znaků (NSESSS 9.2.12). | 32                 |
| Zip obsahuje znaky s diakritikou                              | chyba     | 400190      | Jméno názvu SIP obsahuje nepovolené znaky.                        | 32                 |

1.  Načtení XML

Spolu s načtením dojde k validaci proti XSD. Pokud je ve schemaLocation správný odkaz, použijí se soubory z lokálního disku. V opačném případě se pokusí načíst soubory z odkazů.

| *výsledek*                                             | *stav*    | *kód stavu* | *vypsané hlášení*                                       | *následující krok* |
|--------------------------------------------------------|-----------|-------------|---------------------------------------------------------|--------------------|
| XML načteno                                            | v pořádku |             |                                                         | 11                 |
| XML se nepodařilo načíst z důvodu chybné struktury XML | chyba     | 400450      | Nepodařilo se načíst xml z důvodu chybné struktury xml. | 32                 |

1.  Kontrola, zda je deklarováno kódování (znaková sada) xml dokumentu v UTF-8

Požadavek 9.2.9

| *výsledek*                             | *stav*    | *kód stavu* | *vypsané hlášení*                                      | *následující krok* |
|----------------------------------------|-----------|-------------|--------------------------------------------------------|--------------------|
| Deklarováno kódování UTF-8             | v pořádku |             |                                                        | 12                 |
| Deklarováno je jiné kódování než UTF-8 | chyba     | 400210      | V dokumentu je deklarována jiná znaková sada než UTF8. | 32                 |

1.  Kontrola, zda XML obsahuje právě jeden kořenový element \<mets:mets\>

Požadavek NSESSS, příloha 2

Pakliže jde o elektronicky podepsaný XML soubor, posuzuje se až obsah elementu \<ds:Object\>.

| *výsledek*                                    | *stav*    | *kód stavu* | *vypsané hlášení*                        | *následující krok* |
|-----------------------------------------------|-----------|-------------|------------------------------------------|--------------------|
| XML obsahuje kořenový element \<mets:mets\>   | v pořádku |             |                                          | 13                 |
| XML neobsahuje kořenový element \<mets:mets\> | chyba     | 410010      | SIP XML neobsahuje element \<mets:mets\> | 32                 |

1.  Element \<mets:mets\> kontroly přítomnosti atributů a jejich hodnot

Kapitola obsahuje testy atributů elementu \<mets:mets\>. Kompletní testování může skončit dvěma výsledky a zahajuje se testem 13.1 Kontrola atributu xsi:schemaLocation.

1.  Kontrola atributu xsi:schemaLocation

Dle přílohy NSESSS č. 2, bod 1.1. má být hodnota atributu:

"<http://www.loc.gov/METS/> <http://www.loc.gov/standards/mets/mets.xsd>

<http://www.mvcr.cz/nsesss/v4> <https://www.mvcr.cz/nsesss/v4/nsesss.xsd>

http://www.mvcr.cz/nsesss/2023/log <https://www.mvcr.cz/nsesss/v4/nsesss-TrP.xsd>“

| *výsledek*                                   | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                                                                                                                                                                                                                     | *následující krok* |
|----------------------------------------------|-----------|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| SchemaLocation odpovídá výše uvedeným zněním | v pořádku |             |                                                                                                                                                                                                                                                                                                                       | 13.2               |
| SchemaLocation se liší.                      | chyba     | 410030      | Atribut xsi:schemaLocation je v elementu \<mets:mets\> uveden, ale jeho hodnota není rovna "http://www.loc.gov/METS/ http://www.loc.gov/standards/mets/mets.xsd http://www.mvcr.cz/nsesss/v4 http://www.mvcr.cz/nsesss/v4/nsesss.xsd http://www.mvcr.cz/nsesss/2023/log https://www.mvcr.cz/nsesss/v4/nsesss-TrP.xsd“ | 32                 |
| SchemaLocation není uvedeno                  | chyba     | 410020      | Atribut xsi:schemaLocation není v elementu \<mets:mets\> uveden                                                                                                                                                                                                                                                       | 32                 |

1.  Kontrola atributu xmlns:nsesss

Atribut má mít hodnotu "[http://www.mvcr.cz/nsesss/v4](https://www.mvcr.cz/nsesss/v4)".

Požadavek NSESSS, příloha č. 2, bod 1.1.

| *výsledek*                                         | *stav*    | *kód stavu* | *vypsané hlášení*                                                               | *následující krok* |
|----------------------------------------------------|-----------|-------------|---------------------------------------------------------------------------------|--------------------|
| Atribut má hodnotu "https://www.mvcr.cz/nsesss/v4" | v pořádku |             |                                                                                 | 13.3               |
| Atribut má jinou hodnotu                           | chyba     | 410050      | Atribut xmlns:nsesss je uveden, ale nemá hodnotu "http://www.mvcr.cz/nsesss/v4" | 32                 |
| Atribut není uveden                                | chyba     | 410040      | Atribut xmlns:nsesss není v elementu \<mets:mets\> uveden.                      | 32                 |

1.  Kontrola atributu xmlns:mets

Atribut má mít hodnotu "<http://www.loc.gov/METS/>".

Požadavek NSESSS, příloha č. 2, bod 1.1.

| *výsledek*                                    | *stav*    | *kód stavu* | *vypsané hlášení*                                                         | *následující krok* |
|-----------------------------------------------|-----------|-------------|---------------------------------------------------------------------------|--------------------|
| Atribut má hodnotu "http://www.loc.gov/METS/" | v pořádku |             |                                                                           | 13.4               |
| Atribut má jinou hodnotu                      | chyba     | 410070      | Atribut xmlns:mets je uveden, ale nemá hodnotu "http://www.loc.gov/METS/" | 32                 |
| Atribut není uveden                           | chyba     | 410060      | Atribut xmlns:mets není v elementu \<mets:mets\> uveden.                  | 32                 |

1.  Kontrola atributu xmlns:tp

Atribut má mít hodnotu " <http://www.mvcr.cz/nsesss/2023/log>".

Požadavek NSESSS, příloha č. 2bod 1.1.

| *výsledek*                                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                                                 | *následující krok* |
|----------------------------------------------------------------|-----------|-------------|-----------------------------------------------------------------------------------|--------------------|
| Atribut má hodnotu "http://www.w3.org/2001/XMLSchema-instance" | v pořádku |             |                                                                                   | 13.5               |
| Atribut má jinou hodnotu                                       | chyba     | 410150      | Atribut xmlns:tp je uveden, ale nemá hodnotu "http://www.mvcr.cz/nsesss/2023/log" | 32                 |
| Atribut není uveden                                            | chyba     | 410140      | Atribut xmlns:tp není v elementu \<mets:mets\> uveden.                            | 32                 |

1.  Kontrola atributu xmlns:xlink

Atribut má mít hodnotu "<http://www.w3.org/1999/xlink>".

Požadavek NSESSS, příloha č. 2,bod 1.1.

| *výsledek*                                        | *stav*    | *kód stavu* | *vypsané hlášení*                                                              | *následující krok* |
|---------------------------------------------------|-----------|-------------|--------------------------------------------------------------------------------|--------------------|
| Atribut má hodnotu "http://www.w3.org/1999/xlink" | v pořádku |             |                                                                                | 13.6               |
| Atribut má jinou hodnotu                          | chyba     | 410110      | Atribut xmlns:xlink je uveden, ale nemá hodnotu "http://www.w3.org/1999/xlink" | 32                 |
| Atribut není uveden                               | chyba     | 410100      | Atribut xmlns:xlink není v elementu \<mets:mets\> uveden.                      | 32                 |

1.  Kontrola atributu LABEL

Atribut má mít hodnotu „Datový balíček pro provedení skartačního řízení" nebo "Datový balíček pro předávání dokumentů a jejich metadat do archivu" . Požadavek NSESSS, příloha č. 2, bod 1.1.

| *výsledek*                                                                                                         | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                                                                     | *následující krok* |
|--------------------------------------------------------------------------------------------------------------------|-----------|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Atribut má hodnotu "Datový balíček pro předávání dokumentů a jejich metadat do archivu"                            | v pořádku |             |                                                                                                                                                                       | 13.7               |
| Atribut má hodnotu „Datový balíček pro provedení skartačního řízení" a jedná o posouzení SIPu pro skartační řízení | v pořádku |             |                                                                                                                                                                       | 13.7               |
| Atribut má hodnotu „Datový balíček pro provedení skartačního řízení" a jedná se o předání do archivu               | chyba     | 410180      | SIP je kontrolován jako SIP pro předání do archivu, podle hodnoty atributu LABEL je to skartační SIP (LABEL="Datový balíček pro provedení skartačního řízení").       | 32                 |
| Atribut má jinou hodnotu                                                                                           | chyba     | 410170      | Atribut LABEL je uveden, ale nemá hodnotu „Datový balíček pro provedení skartačního řízení" nebo "Datový balíček pro předávání dokumentů a jejich metadat do archivu" | 32                 |
| Atribut není uveden                                                                                                | chyba     | 410160      | Atribut LABEL není v elementu \<mets:mets\> uveden.                                                                                                                   | 32                 |

1.  Kontrola atributu OBJID

OBJID identifikuje balíček SIP. Jde o jedinečný identifikátor balíčku v rámci původce. Jeho konstrukce není předepsána.

Požadavek NSESSS, příloha č. 2, bod 1.1.

| *výsledek*                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                     | *následující krok* |
|------------------------------------------------|-----------|-------------|-------------------------------------------------------|--------------------|
| Atribut je uveden a jeho hodnota není prázdná  | v pořádku |             |                                                       | 14                 |
| Atribut je uveden, ale jeho hodnota je prázdná | chyba     | 410210      | Atribut OBJID je uveden, ale jeho hodnota je prázdná. | 32                 |
| Atribut není uveden                            | chyba     | 410200      | Atribut OBJID není v elementu \<mets:mets\> uveden.   | 32                 |

1.  Kontrola zda potomci elementu\<mets:mets\>, kromě elementu \<nssess:jineudaje\> neobsahují atribut xmlns

| *výsledek*                                                                                                | *stav*    | *kód stavu* | *vypsané hlášení*                                      | *následující krok* |
|-----------------------------------------------------------------------------------------------------------|-----------|-------------|--------------------------------------------------------|--------------------|
| Potomci elementu \<mets:mets\>, kromě elementu \<nssess:jineudaje\>, neobsahují atribut xmlns             | v pořádku |             |                                                        | 15                 |
| Alespoň jeden potomek elementu \<mets:mets\>, kromě elementu \<nssess:jineudaje\>, obsahuje atribut xmlns | chyba     | 410500      | Element *jmenoElementu* nesmí obsahovat atribut xmlns. | 32                 |

1.  Kontrola validity xml dokumentu proti schématům mets.xsd a nsesss.xsd

| *výsledek*                                                                          | *stav*     | *kód stavu* | *vypsané hlášení*                                                                   | *následující krok* |
|-------------------------------------------------------------------------------------|------------|-------------|-------------------------------------------------------------------------------------|--------------------|
| XML dokument je validní vůči xsd schématům                                          | v pořádku  |             |                                                                                     | 16                 |
| XML dokument není validní vůči xsd schématům                                        | chyba      | 417010      | Text hlášení poskytne Microsoft validátor a liší se případ od případu.              | 32                 |
| Upozornění během validace XML dokumentu vůči xsd schématům                          | upozornění | 417015      | Text hlášení poskytne Microsoft validátor a liší se případ od případu.              | 16                 |
| Digitální podpis XML dokument není validní vůči xsd schématům                       | chyba      | 417030      | Text hlášení poskytne Microsoft validátor a liší se případ od případu.              | 32                 |
| Upozornění během validace digitálního podpisu XML dokumentu vůči xsd schématům      | upozornění | 417040      | Text hlášení poskytne Microsoft validátor a liší se případ od případu.              | 32                 |
| Time out při kontrole v alidity xml dokumentu proti schématům mets.xsd a nsesss.xsd | chyba      | 417020      | Time out při kontrole v alidity xml dokumentu proti schématům mets.xsd a nsesss.xsd | 32                 |

1.  Kontroly podle pravidel uvedených v příloze č. 2, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající

Kapitola obsahuje podle pravidel uvedených v příloze č. 3, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající. Kompletní testování může skončit dvěma výsledky a zahajuje se testem 16.1 Kontrola zda element \<mets:mets\> obsahuje dceřiný element \<mets:metsHdr\>.

1.  Kontrola zda element \<mets:mets\> obsahuje dceřiný element \<mets:metsHdr\>

Požadavek NSESSS, příloha 2, bod 1.2.

| *výsledek*                    | *stav*    | *kód stavu* | *vypsané hlášení*                                                | *následující krok* |
|-------------------------------|-----------|-------------|------------------------------------------------------------------|--------------------|
| \<mets:metsHdr\> je obsažen   | v pořádku |             |                                                                  | 16.2.1             |
| \<mets:metsHdr\> není obsažen | chyba     | 420010      | Element\<mets:mets\>neobsahuje dceřiný element \<mets:metsHdr\>. | 32                 |

1.  Kontrola atributů v \<mets:metsHdr\>

Požadavek NSESSS, příloha 2, bod 1.2.

1.  Kontrola atributu LASTMODDATE, zda je v elementu \<mets:metsHdr\> uveden.

| *výsledek*                                                                                      | *stav*    | *kód stavu* | *vypsané hlášení*                                            | *následující krok* |
|-------------------------------------------------------------------------------------------------|-----------|-------------|--------------------------------------------------------------|--------------------|
| Atribut LASTMODDATE je v elementu \<mets:metsHdr\> uveden a datum je validní dle normy ISO 8601 | v pořádku |             |                                                              | 16.2.2             |
| Atribut LASTMODDATE není v elementu \<mets:metsHdr\> uveden.                                    | chyba     | 421010      | Atribut LASTMODDATE není v elementu \<mets:metsHdr\> uveden. | 32                 |

1.  Kontrola atributu CREATEDATE, zda je v elementu \<mets:metsHdr\> uveden.

| *výsledek*                                                                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                           | *následující krok* |
|------------------------------------------------------------------------------------------------|-----------|-------------|-------------------------------------------------------------|--------------------|
| Atribut CREATEDATE je v elementu \<mets:metsHdr\> uveden a datum je validní dle normy ISO 8601 | v pořádku |             |                                                             | 16.3               |
| Atribut CREATEDATE není v elementu \<mets:metsHdr\> uveden.                                    | chyba     | 421030      | Atribut CREATEDATE není v elementu \<mets:metsHdr\> uveden. | 32                 |

1.  Kontrola atributu TYPE, že jeho hodnota je „ORGANIZATION“ nebo „INDIVIDUAL“

Požadavek NSESSS, příloha 2, bod 1.3.

| *výsledek*                                                                                 | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                    | *následující krok* |
|--------------------------------------------------------------------------------------------|-----------|-------------|------------------------------------------------------------------------------------------------------|--------------------|
| V elementu \<mets:agent\> je hodnota atributu TYPE rovna „ORGANIZATION“ nebo „INDIVIDUAL“. | v pořádku |             |                                                                                                      | 16.4               |
| V elementu \<mets:agent\> hodnota atributu TYPE není „ORGANIZATION“ nebo „INDIVIDUAL“.     | chyba     | 422030      | V elementu \<mets:agent\> není hodnota atributu TYPE rovna ani „ORGANIZATION“ ani nebo „INDIVIDUAL“. | 32                 |

1.  Kontrola atributu ROLE, že jeho hodnota je „CREATOR“

| *výsledek*                                                            | *stav*    | *kód stavu* | *vypsané hlášení*                                                     | *následující krok* |
|-----------------------------------------------------------------------|-----------|-------------|-----------------------------------------------------------------------|--------------------|
| V elementu \<mets:agent\> je hodnota atributu ROLE rovna „CREATOR“.   | v pořádku |             |                                                                       | 16.5               |
| V elementu \<mets:agent\> hodnota atributu ROLE není rovna „CREATOR“. | chyba     | 422040      | V elementu \<mets:agent\> hodnota atributu ROLE není rovna „CREATOR“. | 32                 |

1.  Kontrola, zda element \<mets:metsHdr\> obsahuje právě jeden dceřiný element \<mets:agent\> s atributy TYPE=“ORGANIZATION“ a ROLE=“CREATOR“

| *výsledek*                                                                                                      | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                               | *následující krok* |
|-----------------------------------------------------------------------------------------------------------------|-----------|-------------|-----------------------------------------------------------------------------------------------------------------|--------------------|
| Element \<mets:metsHdr\> obsahuje dceřiný element \<mets:agent\> s atributy TYPE=“ORGANIZATION a ROLE=CREATOR   | v pořádku |             |                                                                                                                 | 16.6               |
| Element \<mets:metsHdr\> neobsahuje dceřiný element \<mets:agent\> s atributy TYPE=“ORGANIZATION a ROLE=CREATOR | chyba     | 422010      | Element \<mets:metsHdr\> neobsahuje dceřiný element \<mets:agent\> s atributy TYPE=“ORGANIZATION a ROLE=CREATOR | 32                 |

1.  Kontrola, zda element \<mets:metsHdr\> obsahuje dceřiný element \<mets:agent\> s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“

| *výsledek*                                                                                                         | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                | *následující krok* |
|--------------------------------------------------------------------------------------------------------------------|-----------|-------------|------------------------------------------------------------------------------------------------------------------|--------------------|
| Element \<mets:metsHdr\> obsahuje dceřiný element \<mets:agent\> s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“     | v pořádku |             |                                                                                                                  | 16.7               |
| Element \<mets:metsHdr\> neobsahuje dceřiný element \<mets:agent\> s atributy TYPE=“ORGANIZATION“ a ROLE=“CREATOR“ | chyba     | 422020      | Element \<mets:metsHdr\> neobsahuje dceřiný element \<mets:agent\> s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“ | 32                 |

1.  Kontrola atributu ID, zda je v elementu \<mets:agent\> uveden a jeho hodnota není prázdný řetězec

| *výsledek*                                        | *stav*    | *kód stavu* | *vypsané hlášení*                                                                     | *následující krok* |
|---------------------------------------------------|-----------|-------------|---------------------------------------------------------------------------------------|--------------------|
| Atribut ID je v elementu \<mets:agent\> uveden    | v pořádku |             |                                                                                       | 16.8               |
| Atribut ID není v elementu \<mets:agent\> uveden. | chyba     | 422050      | V elementu \<mets:agent\> není uveden atribut ID nebo jeho hodnota je prázdný řetězec | 32                 |

1.  Kontrola, zda element \<mets:name\> obsahuje hodnotu

Element \<mets:name\> je dle NSESSS povinný a jako takový by měl obsahovat neprázdnou hodnotu.

Požadavek NSESSS, příloha 2, bod 1.4.

| *výsledek*                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                                 | *následující krok* |
|------------------------------------------------|-----------|-------------|-------------------------------------------------------------------|--------------------|
| Obsah elementu \<mets:name\> obsahuje hodnotu. | v pořádku |             |                                                                   | 17.1               |
| Obsah elementu \<mets:name\> je prázdný        | chyba     | 422060      | Element \<mets:name\> není uveden nebo obsahuje prázdnou hodnotu. | 32                 |

1.  Kontroly logických chyb obsahu xml dokumentu

Kapitola obsahuje kontroly podle pravidel uvedených v příloze č. 2, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající. Kompletní testování může skončit dvěma výsledky a zahajuje se testem 20

1.  Kontrola, zda element \<mets:mets\> obsahuje právě jeden dceřiný element \<mets:dmdSec\>

Požadavek NSESSS, příloha 2, bod 1.6.

| *výsledek*                                                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                                              | *následující krok* |
|--------------------------------------------------------------------------------|-----------|-------------|--------------------------------------------------------------------------------|--------------------|
| Element \<mets:mets\> obsahuje jeden dceřiný element \<mets:dmdSec\>           | v pořádku |             |                                                                                | 17.2               |
| Element \<mets:mets\> neobsahuje dceřiný element \<mets:dmdSec\>.              | chyba     | 423010      | Element \<mets:mets\> neobsahuje dceřiný element \<mets:dmdSec\>.              | 32                 |
| Element \<mets:mets\> obsahuje více než jeden dceřiný element \<mets:dmdSec\>. | chyba     | 423020      | Element \<mets:mets\> obsahuje více než jeden dceřiný element \<mets:dmdSec\>. | 32                 |

1.  Kontrola, zda element \<mets:dmdSec\> obsahuje právě jeden dceřiný element \<mets:mdWrap\>

Požadavek NSESSS, příloha 2, bod 1.6.

| *výsledek*                                                                      | *stav*    | *kód stavu* | *vypsané hlášení*                                                                | *následující krok* |
|---------------------------------------------------------------------------------|-----------|-------------|----------------------------------------------------------------------------------|--------------------|
| Element \<mets:dmdSec\> obsahuje jeden dceřiný element \<mets:mdWrap\>          | v pořádku |             |                                                                                  | 17.3.1             |
| Element \<mets:dmdSec\> neobsahuje dceřiný element \<mets:mdWrap\>.             | chyba     | 424000      | Element \<mets:dmdSec\> neobsahuje dceřiný element \<mets:mdWrap\>.              | 32                 |
| ‍Element \<mets:dmdSec\> obsahuje více než jeden dceřiný element \<mets:mdWrap\> | chyba     | 424010      | Element \<mets:dmdSec\> obsahuje více než jeden dceřiný element \<mets:mdWrap\>. | 32                 |

1.  Element \<mets:mdWrap\> - kontrola přítomnosti atributů a jejich hodnot

Požadavek NSESSS, příloha 2, bod 1.7.

1.  Kontrola atributu MDTYPEVERSION, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "4.0"

| výsledek                                                                                       | stav      | kód stavu | vypsané hlášení                                                                                | následující krok |
|------------------------------------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------------------|------------------|
| Atribut MDTYPEVERSION je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "4.0"             | v pořádku |           |                                                                                                | 17.3.2           |
| Atribut MDTYPEVERSION není v elementu \<mets:mdWrap\> uveden.                                  | chyba     | 424020    | Atribut MDTYPEVERSION není v elementu \<mets:mdWrap\> uveden.                                  | 32               |
| Atribut MDTYPEVERSION je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "4.0". | chyba     | 424030    | Atribut MDTYPEVERSION je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "4.0". | 32               |

1.  Kontrola atributu OTHERMDTYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "NSESSS"

| výsledek                                                                                        | stav      | kód stavu | vypsané hlášení                                                                                 | následující krok |
|-------------------------------------------------------------------------------------------------|-----------|-----------|-------------------------------------------------------------------------------------------------|------------------|
| Atribut OTHERMDTYPE je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "NSESSS"             | v pořádku |           |                                                                                                 | 17.3.3           |
| Atribut OTHERMDTYPE není v elementu \<mets:mdWrap\> uveden.                                     | chyba     | 424040    | Atribut OTHERMDTYPE není v elementu \<mets:mdWrap\> uveden.                                     | 32               |
| Atribut OTHERMDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "NSESSS". | chyba     | 424050    | Atribut OTHERMDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "NSESSS". | 32               |

1.  Kontrola atributu MDTYPE, zda je jeho hodnota "OTHER"

| výsledek                                                                                  | stav      | kód stavu | vypsané hlášení                                                                           | následující krok |
|-------------------------------------------------------------------------------------------|-----------|-----------|-------------------------------------------------------------------------------------------|------------------|
| Atribut MDTYPE je v elementu \<mets:mdWrap\> uveden a jeho hodna je "OTHER"               | v pořádku |           |                                                                                           | 17.3.4           |
| ‍Atribut MDTYPE není v elementu \<mets:mdWrap\> uveden                                     | chyba     | 424060    | Atribut MDTYPE není v elementu \<mets:mdWrap\> uveden.                                    | 32               |
| Atribut MDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "OTHER". | chyba     | 424070    | Atribut MDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "OTHER". | 32               |

1.  Kontrola atributu MIMETYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "text/xml"

| výsledek                                                                                       | stav      | kód stavu | vypsané hlášení                                                                                | následující krok |
|------------------------------------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------------------|------------------|
| Atribut MIMETYPE je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "text/xml"             | v pořádku |           |                                                                                                | 17.4             |
| Atribut MIMETYPE není v elementu \<mets:mdWrap\> uveden.                                       | chyba     | 424080    | Atribut MIMETYPE není v elementu \<mets:mdWrap\> uveden.                                       | 32               |
| Atribut MIMETYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "text/xml". | chyba     | 424090    | Atribut MIMETYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "text/xml". | 32               |

1.  Kontrola, zda element \<mets:mdWrap\> obsahuje právě jeden dceřiný element \<mets:xmlData\>

Požadavek NSESSS, příloha 2, bod 1.8.

| výsledek                                                                          | stav      | kód stavu | vypsané hlášení                                                                   | následující krok |
|-----------------------------------------------------------------------------------|-----------|-----------|-----------------------------------------------------------------------------------|------------------|
| Element \<mets:mdWrap\> obsahuje jeden dceřiný element \<mets:xmlData\>.          | v pořádku |           |                                                                                   | 17.5             |
| Element \<mets:mdWrap\> neobsahuje dceřiný element \<mets:xmlData\>.              | chyba     | 425000    | Element \<mets:mdWrap\> neobsahuje dceřiný element \<mets:xmlData\>.              | 32               |
| ‍Element \<mets:mdWrap\> obsahuje více než jeden dceřiný element \<mets:xmlData\>. | chyba     | 425010    | Element \<mets:mdWrap\> obsahuje více než jeden dceřiný element \<mets:xmlData\>. | 32               |

1.  Kontrola, zda element \<mets:xmlData\> obsahuje pouze elementy \<nsesss:Dokument\> nebo \<nsesss:Spis\> nebo \<nsesss:Dil\>

Požadavek NSESSS, bod 1.4; příloha 2, bod 1.8.

| Výsledek                                                                                                                              | stav      | kód stavu | vypsané hlášení                                                                                                                    | následující krok |
|---------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Element \<mets:xmlData\> neobsahuje jiný typ dceřiného elementu, než je \<nsesss:Dokument\> nebo \<nsesss:Spis\> nebo \<nsesss:Dil\>. | v pořádku |           |                                                                                                                                    | 18               |
| Element \<mets:xmlData\> obsahuje jiný typ elementu, než je element typu \<nsesss:Dokument\>, \<nsesss:Spis\> nebo \<nsesss:Dil\>.    | chyba     | 425020    | Element \<mets:xmlData\> obsahuje jiný typ elementu, než je element typu \<nsesss:Dokument\>, \<nsesss:Spis\> nebo \<nsesss:Dil\>. | 32               |

1.  Kontrola, zda element \<mets:mets\> obsahuje alespoň jeden dceřiný element \<mets:amdSec\>

Požadavek NSESSS, příloha 2, bod 1.9

| Výsledek                                                                      | stav      | kód stavu | vypsané hlášení                                                   | následující krok |
|-------------------------------------------------------------------------------|-----------|-----------|-------------------------------------------------------------------|------------------|
| Element \<mets:mets\> obsahuje alespoň jeden dceřiný element \<mets:amdSec\>. | v pořádku |           |                                                                   | 18.1             |
| Element \<mets:mets\> neobsahuje dceřiný element \<mets:amdSec\>.             | chyba     | 430010    | Element \<mets:mets\> neobsahuje dceřiný element \<mets:amdSec\>. | 32               |

1.  Kontrola, zda je atribut ID elementu \<mets:amdSec\> vyplněn

| Výsledek                                                 | stav      | kód stavu | vypsané hlášení                                              | následující krok |
|----------------------------------------------------------|-----------|-----------|--------------------------------------------------------------|------------------|
| Atribut ID TAGu \<mets:amdSec\> je vyplněn.              | v pořádku |           |                                                              | 18.2             |
| Atribut ID TAGu \<mets:amdSec\> chybí nebo není vyplněn. | chyba     | 430020    | Atribut ID elementu \<mets:amdSec\> chybí nebo není vyplněn. | 32               |

1.  Kontrola, zda element \<mets:amdSec\> obsahuje právě jeden dceřiný element \<mets:digiprovMD\>

Požadavek NSESSS, příloha 2, bod 1.10

| *výsledek*                                                                           | *stav*    | *kód stavu* | *vypsané hlášení*                                                                    | *následující krok* |
|--------------------------------------------------------------------------------------|-----------|-------------|--------------------------------------------------------------------------------------|--------------------|
| Element \<mets:amdSec\> obsahuje dceřiný element \<mets:digiprovMD\>.                | v pořádku |             |                                                                                      | 18.3               |
| Element \<mets:amdSec\> neobsahuje dceřiný element \<mets:digiprovMD\>.              | chyba     | 431010      | Element \<mets:amdSec\> neobsahuje dceřiný element \<mets:digiprovMD\>.              | 32                 |
| Element \<mets:amdSec\> obsahuje více než jeden dceřiný element \<mets:digiprovMD\>. | chyba     | 431020      | Element \<mets:amdSec\> obsahuje více než jeden dceřiný element \<mets:digiprovMD\>. | 32                 |

1.  Kontrola, zda element \<mets:digiprovMD\> obsahuje právě jeden dceřiný element \<mets:mdWrap\>

Požadavek NSESSS, příloha 2, bod 1.11

| *výsledek*                                                                            | *stav*    | *kód stavu* | *vypsané hlášení*                                                                     | *následující krok* |
|---------------------------------------------------------------------------------------|-----------|-------------|---------------------------------------------------------------------------------------|--------------------|
| Element \<mets:digiprovMD\> obsahuje jeden dceřiný element \<mets:mdWrap\>.           | v pořádku |             |                                                                                       | 18.3.1             |
| Element \<mets:digiprovMD\> neobsahuje dceřiný element \<mets:mdWrap\>.               | chyba     | 432000      | Element \<mets:digiprovMD\> neobsahuje dceřiný element \<mets:mdWrap\>.               | 32                 |
| ‍Element \<mets:digiprovMD\> obsahuje více než jeden dceřiný element \<mets:mdWrap\>.  | chyba     | 432010      | Element \<mets:digiprovMD\> obsahuje více než jeden dceřiný element \<mets:mdWrap\>.  | 32                 |

1.  Kontrola atributu MDTYPEVERSION, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "4.0"

| *výsledek*                                                                                     | *stav*    | *kód stavu* | *vypsané hlášení*                                                                              | *následující krok* |
|------------------------------------------------------------------------------------------------|-----------|-------------|------------------------------------------------------------------------------------------------|--------------------|
| Atribut MDTYPEVERSION je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "4.0".            | v pořádku |             |                                                                                                | 18.3.2             |
| Atribut MDTYPEVERSION není v elementu \<mets:mdWrap\> uveden.                                  | chyba     | 432020      | Atribut MDTYPEVERSION není v elementu \<mets:mdWrap\> uveden.                                  | 32                 |
| Atribut MDTYPEVERSION je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "4.0". | chyba     | 432030      | Atribut MDTYPEVERSION je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "4.0". | 32                 |

1.  Kontrola atributu OTHERMDTYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "TP"

| Výsledek                                                                                     | stav      | kód stavu | vypsané hlášení                                                                              | následující krok |
|----------------------------------------------------------------------------------------------|-----------|-----------|----------------------------------------------------------------------------------------------|------------------|
| Atribut OTHERMDTYPE je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "TP".             | v pořádku |           |                                                                                              | 18.3.3           |
| Atribut OTHERMDTYPE není v elementu \<mets:mdWrap\> uveden.                                  | chyba     | 432040    | Atribut OTHERMDTYPE není v elementu \<mets:mdWrap\> uveden.                                  | 32               |
| Atribut OTHERMDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "TP".  | chyba     | 432050    | Atribut OTHERMDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "TP".  | 32               |

1.  Kontrola atributu MDTYPE, zda je jeho hodnota "OTHER"

| Výsledek                                                                                  | stav      | kód stavu | vypsané hlášení                                                                           | následující krok |
|-------------------------------------------------------------------------------------------|-----------|-----------|-------------------------------------------------------------------------------------------|------------------|
| Atribut MDTYPE je v elementu \<mets:mdWrap\> uveden a jeho hodna je "OTHER".              | v pořádku |           |                                                                                           | 18.3.4           |
| ‍Atribut MDTYPE není v elementu \<mets:mdWrap\> uveden.                                    | chyba     | 432060    | Atribut MDTYPE není v elementu \<mets:mdWrap\> uveden.                                    | 32               |
| Atribut MDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "OTHER". | chyba     | 432070    | Atribut MDTYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "OTHER". | 32               |

1.  Kontrola atributu MIMETYPE, zda je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "text/xml"

| Výsledek                                                                                       | stav      | kód stavu | vypsané hlášení                                                                                | následující krok |
|------------------------------------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------------------|------------------|
| Atribut MIMETYPE je v elementu \<mets:mdWrap\> uveden a jeho hodnota je "text/xml".            | v pořádku |           |                                                                                                | 18.4             |
| Atribut MIMETYPE není v elementu \<mets:mdWrap\> uveden.                                       | chyba     | 432080    | Atribut MIMETYPE není v elementu \<mets:mdWrap\> uveden.                                       | 32               |
| Atribut MIMETYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "text/xml". | chyba     | 432190    | Atribut MIMETYPE je v elementu \<mets:mdWrap\> uveden, ale jeho hodnota není rovna "text/xml". | 32               |

1.  Kontrola, zda je obsažen transakční protokol

Požadavek NSESSS, příloha 2, bod 1.12

| Výsledek                                                                                                                                                         | stav      | kód stavu | vypsané hlášení                                                                                                                 | následující krok |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|---------------------------------------------------------------------------------------------------------------------------------|------------------|
| Element \<mets:digiprovMD\> obsahuje v hierarchii dětských elementů \<mets:mdWrap\>, \<mets:xmlData\> právě jeden dětský element \<tp:TransakcniLogObjektu\>.    | v pořádku |           |                                                                                                                                 | 19               |
| Element \<mets:digiprovMD\> neobsahuje v hierarchii dětských elementů \<mets:mdWrap\>, \<mets:xmlData\> právě jeden dětský element \<tp:TransakcniLogObjektu\>.  | chyba     | 432110    | Element \<tp:TransakcniLogObjektu\> není v hierarchii dětských elementů \<mets:mdWrap\>, \<mets:xmlData\> obsažen právě jednou. | 32               |

1.  Kontrola, zda se v \<mets:mets\> vyskytuje element \<mets:fileSec\>

Požadavek NSESSS, kapitola 6.2 Skartační řízení; příloha 2, bod 1.13

| výsledek                                                                                                                                                                                                                                               | stav      | kód stavu | vypsané hlášení                                    | následující krok |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|----------------------------------------------------|------------------|
| V \<mets:mets\> je uveden \<mets:fileSec\>                                                                                                                                                                                                             | v pořádku |           |                                                    | 19.1             |
| V \<mets:mets\> není uveden \<mets:fileSec\> a jedná se o kontrolu pro skartační řízení                                                                                                                                                                | v pořádku |           |                                                    | 20               |
| V \<mets:mets\> není uveden \<mets:fileSec\> a jedná se o kontrolu pro předání do archivu a SIP neobsahuje digitální dokument ani \<nsesss:Komponenta\>.                                                                                               | v pořádku |           |                                                    | 20               |
| V \<mets:mets\> není uveden \<mets:fileSec\> a jedná se o kontrolu pro předání do archivu a SIP obsahuje digitální dokument. (tj. v hierarchii sekce mets:dmdSec existuje element nsesss:AnalogovyDokument s hodnotou "ne").                           | chyba     | 441000    | Element \<mets:mets\> neobsahuje \<mets:fileSec\>. | 32               |
| V \<mets:mets\> není uveden \<mets:fileSec\> a jedná se o kontrolu pro předání do archivu, SIP obsahuje analogový dokument (tj. v hierarchii sekce mets:dmdSec existuje element nsesss:AnalogovyDokument s hodnotou "ano" a element nsesss:Komponenta. | chyba     | 441005    | Element \<mets:mets\> neobsahuje \<mets:fileSec\>. | 32               |

1.  Kontrola, zda element \<mets:fileGrp\> obsahuje alespoň jeden element \<mets:file\>

Požadavek NSESSS, příloha 2, body 1.14 a 1.15

| Výsledek                                                                              | stav      | kód stavu | vypsané hlášení                                                                       | následující krok |
|---------------------------------------------------------------------------------------|-----------|-----------|---------------------------------------------------------------------------------------|------------------|
| Element \<mets:fileGrp\> obsahuje element \<mets:file\>.                              | v pořádku |           |                                                                                       | 19.1.1           |
| Element \<mets:fileGrp\> musí obsahovat alespoň jeden dceřiný element \<mets:file\>.  | chyba     | 441010    | Element \<mets:fileGrp\> musí obsahovat alespoň jeden dceřiný element \<mets:file\>.  | 32               |

1.  Kontrola atributu ID elementu \<mets:file\>

| výsledek                                                                                                                           | stav      | kód stavu | vypsané hlášení                                                                              | následující krok |
|------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|----------------------------------------------------------------------------------------------|------------------|
| Atribut ID je v elementu \<mets:file\> uveden a jeho hodnota odpovídá hodnotě atributu FILEID v elementu \<mets:fptr\>.            | v pořádku |           |                                                                                              | 19.1.2           |
| Atribut ID je v elementu \<mets:file\> uveden a jeho hodnota neodpovídá žádné hodnotě atributu FILEID v elementech \<mets:fptr\>.  | chyba     | 441015    | Atribut ID elementu \<mets:file\> neodpovídá žádnému atributu FILEID elementů \<mets:fptr\>. | 32               |

1.  Kontrola atributu DMDID elementu \<mets:file\>

Hodnotě atributu DMDID právě jednoho elementu \<mets:file\> musí odpovídat hodnota atributu ID právě jednoho elementu \<nsesss:Komponenta\>.

| výsledek                                                                                                                           | stav      | kód stavu | vypsané hlášení                                                                                                          | následující krok |
|------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|--------------------------------------------------------------------------------------------------------------------------|------------------|
| Atribut DMDID je v elementu \<mets:file\> uveden a jeho hodnota odpovídá hodnotě atributu ID v elementu \<nsesss:Komponenta\>.     | v pořádku |           |                                                                                                                          | 19.1.3           |
| Atribut DMDID je v elementu \<mets:file\> uveden a jeho hodnota neodpovídá hodnotě atributu ID v elementech\<nsesss:Komponenta\>.  | chyba     | 441050    | Atribut DMDID elementu \<mets:file\> neodpovídá žádnému z atributu ID elementů \<nsesss:Komponenta\>.                    | 32               |
| Atribut DMDID několika elementů \<mets:file\> je rovno stejné hodnotě ID \<nsesss:Komponenta\>.                                    | chyba     | 441055    | Atributy DMDID = ... několika elementů \<mets:file\> jsou rovny hodnotě ID = ... jediného elementu \<nsesss:Komponenta\> | 32               |
| Atribut DMDID není v elementu \<mets:file\> uveden nebo je prázdný.                                                                | chyba     | 441040    | Atribut DMDID není v elementu \<mets:file\> uveden nebo je prázdný.                                                      | 32               |

1.  Kontrola atributu MIMETYPE elementu \<mets:file\>

Použitý mimetype musí být registrován IANA (http://www.iana.org/assignments/media-types/media-types.xhtml), obsažen ve formátovém registru PRONOM (<https://www.nationalarchives.gov.uk/PRONOM/Default.aspx>) nebo uveden v následujícím výčtu: application/dbase, application/x-shockwave-flash, application/vnd.etsi.asic-e+zip, application/vnd.etsi.asic-s+zip, application/vnd.ms-outlook, audio/x-wav, message/rfc822, video/mpeg, video/x-msvideo.

Neexistuje-li pro daný formát MIMETYPE, hodnota se neuvádí.

| výsledek                                                                                          | stav      | kód stavu | vypsané hlášení                                                                                                                                                                                                                | následující krok |
|---------------------------------------------------------------------------------------------------|-----------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Atribut MIMETYPE je v elementu \<mets:file\> uveden a jeho hodnota odpovídá povoleným hodnotám.   | v pořádku |           |                                                                                                                                                                                                                                | 19.1.4           |
| Atribut MIMETYPE je v elementu \<mets:file\> uveden a jeho hodnota neodpovídá povoleným hodnotám  | chyba     | 441030    | Atribut MIMETYPE elementu \<mets:file\> neodpovídá žádnému ze záznamů v registru IANA (http://www.iana.org/assignments/media-types/media-types.xhtml) nebo PRONOM (<https://www.nationalarchives.gov.uk/PRONOM/Default.aspx>). | 32               |
| Atribut MIMETYPE není v elementu \<mets:file\> uveden a MIMETYPE existuje..                       | chyba     | 441020    | Atribut MIMETYPE není v elementu \<mets:file\> uveden.                                                                                                                                                                         | 32               |

1.  Kontrola atributu CHECKSUMTYPE elementu \<mets:file\>

Povoleny jsou pouze hodnoty SHA-256 a SHA-512.

| výsledek                                                                                                       | stav      | kód stavu | vypsané hlášení                                                                                                 | následující krok |
|----------------------------------------------------------------------------------------------------------------|-----------|-----------|-----------------------------------------------------------------------------------------------------------------|------------------|
| Atribut CHECKSUMTYPE je v elementu \<mets:file\> uveden a jeho hodnota je SHA-256 nebo SHA-512.                | v pořádku |           |                                                                                                                 | 19.1.5           |
| Atribut CHECKSUMTYPE je v elementu \<mets:file\> uveden a jeho hodnota neodpovídá hodnotě SHA-256 nebo SHA-512 | chyba     | 441070    | Atribut CHECKSUMTYPE je v elementu \<mets:file\> uveden a jeho hodnota neodpovídá hodnotě SHA-256 nebo SHA-512. | 32               |
| Atribut CHECKSUMTYPE není v elementu \<mets:file\> uveden.                                                     | chyba     | 441060    | Atribut CHECKSUMTYPE není v elementu \<mets:file\> uveden.                                                      | 32               |

1.  Kontrola atributu CHECKSUM elementu \<mets:file\>

| výsledek                                               | stav      | kód stavu | vypsané hlášení                                        | následující krok |
|--------------------------------------------------------|-----------|-----------|--------------------------------------------------------|------------------|
| Atribut CHECKSUM je v elementu \<mets:file\> uveden    | v pořádku |           |                                                        | 19.1.6           |
| Atribut CHECKSUM není v elementu \<mets:file\> uveden. | chyba     | 441080    | Atribut CHECKSUM není v elementu \<mets:file\> uveden. | 32               |

1.  Kontrola atributu SIZE elementu \<mets:file\>

| výsledek                                           | stav      | kód stavu | vypsané hlášení                                    | následující krok |
|----------------------------------------------------|-----------|-----------|----------------------------------------------------|------------------|
| Atribut SIZE je v elementu \<mets:file\> uveden    | v pořádku |           |                                                    | 19.1.7           |
| Atribut SIZE není v elementu \<mets:file\> uveden. | chyba     | 441100    | Atribut SIZE není v elementu \<mets:file\> uveden. | 32               |

1.  Kontrola atributu CREATED elementu \<mets:file\>

| výsledek                                              | stav      | kód stavu | vypsané hlášení                                       | následující krok |
|-------------------------------------------------------|-----------|-----------|-------------------------------------------------------|------------------|
| Atribut CREATED je v elementu \<mets:file\> uveden    | v pořádku |           |                                                       | 19.2             |
| Atribut CREATED není v elementu \<mets:file\> uveden. | chyba     | 441120    | Atribut CREATED není v elementu \<mets:file\> uveden. | 32               |

1.  Kontrola, zda element \<mets:file\> obsahuje právě jeden dceřiný element \<mets:FLocat\>

Element \<mets:file\> musí obsahovat právě jeden dceřiný element a tím musí být \<mets:Flocat\>.

Požadavek NSESSS, příloha 2, bod 1.16

| výsledek                                                                    | stav      | kód stavu | vypsané hlášení                                                             | následující krok |
|-----------------------------------------------------------------------------|-----------|-----------|-----------------------------------------------------------------------------|------------------|
| Element \<mets:file\> obsahuje právě jeden element \<mets:FLocat\>          | v pořádku |           |                                                                             | 19.2.1           |
| Element \<mets:file\> obsahuje více než jeden jeden element \<mets:FLocat\> | chyba     | 442010    | Element \<mets:file\> obsahuje více než jeden jeden element \<mets:FLocat\> | 32               |
| Element \<mets:file\> neobsahuje element \<mets:FLocat\>                    | chyba     | 442030    | Element \<mets:file\> neobsahuje element \<mets:FLocat\>                    | 32               |

1.  Kontrola atributu xlink:type

| výsledek                                             | stav      | kód stavu | vypsané hlášení                                         | následující krok |
|------------------------------------------------------|-----------|-----------|---------------------------------------------------------|------------------|
| Atribut xlink:type je uveden a má hodnotu „simple“   | v pořádku |           |                                                         | 19.2.2           |
| Atribut xlink:type je uveden a nemá hodnotu „simple“ | chyba     | 443030    | Atribut xlink:type je uveden, ale nemá hodnotu „simple“ | 32               |
| Atribut xlink:type není uveden.                      | chyba     | 443020    | Atribut xlink:type není uveden.                         | 32               |

1.  Kontrola atributu xlink:href

Ověřuje se, zda je atribut uveden, zda obsahuje hodnotu a zda neobsahuje znaky nedovolené specifikací XSD:anyURI ([https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html\#anyURI](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#_blank)

)

z RFC 3986:

reserved = gen-delims / sub-delims

gen-delims = ":" / "/" / "?" / "\#" / "[" / "]" / "@"

sub-delims = "!" / "\$" / "&" / "'" / "(" / ")" / "\*" / "+" / "," / ";" / "="

Zakázané sekvence: ../, ./, //

| výsledek                                                          | stav      | kód stavu | vypsané hlášení                                                           | následující krok |
|-------------------------------------------------------------------|-----------|-----------|---------------------------------------------------------------------------|------------------|
| Atribut xlink:href je uveden                                      | v pořádku |           |                                                                           | 19.2.3           |
| Atribut xlink:href není uveden nebo je prázdný                    | chyba     | 443040    | Atribut xlink:href není uveden nebo je prázdný                            | 32               |
| Atribut xlink:href obsahuje nevhodné znaky *znak* (například "[") | chyba     | 443050    | Atribut xlink:href obsahuje nevhodný znak nebo sekvenci znaků *'znak'* .  | 32               |

1.  Kontrola atributu LOCTYPE

| výsledek                                       | stav      | kód stavu | vypsané hlášení                                   | následující krok |
|------------------------------------------------|-----------|-----------|---------------------------------------------------|------------------|
| Atribut LOCTYPE je uveden a má hodnotu „URL“   | v pořádku |           |                                                   | 19.3             |
| ‍Atribut LOCTYPE není uveden.                   | chyba     | 443010    | ‍Atribut LOCTYPE není uveden.                      | 32               |
| Atribut LOCTYPE je uveden a nemá hodnotu „URL“ | chyba     | 443015    | Atribut LOCTYPE je uveden, ale nemá hodnotu “URL“ | 32               |

1.  Kontrola, zda soubor uvedený v atributu xlink:href elementu FLocat existuje

Jako oddělovač v cestě k souboru se akceptuje pouze znak slash „/“. Neakcepuje se backslash „\\“.

Podle specifikace xlink, rfc 3986 (<https://www.ietf.org/rfc/rfc3986.txt>).

Požadavek NSESSS, příloha 2, bod 1.16

| výsledek          | stav      | kód stavu | vypsané hlášení                                                   | následující krok |
|-------------------|-----------|-----------|-------------------------------------------------------------------|------------------|
| Soubor existuje   | v pořádku |           |                                                                   | 19.4             |
| Soubor neexistuje | chyba     | 443060    | Soubor … uvedený v atributu xlink:href elementu FLocat neexistuje | 32               |

1.  Kontrola, zda je na soubor v adresáři komponenty odkazováno v atributu xlink:href některého z elementů \<mets:FLocat\>

V podadresáři komponenty nesmí být soubor, na který není odkazována z FLocat.

Požadavek NSESSS, příloha 2, bod 1.16.

| výsledek                   | stav      | kód stavu | vypsané hlášení                                                                          | následující krok |
|----------------------------|-----------|-----------|------------------------------------------------------------------------------------------|------------------|
| Na soubor je odkazováno    | v pořádku |           |                                                                                          | 19.5             |
| Na soubor neexistuje odkaz | chyba     | 443070    | Na soubor … v adresáři komponenty není odkazováno z atributu xlink:href elementu FLocat. | 32               |

1.  Ověření kontrolních součtů souborů

Kontrolní součet uvedený v atributu CHECKSUM se porovná s kontrolním součtem spočítaným metodou uvedenou v atributu CHECKSUMTYPE.

Požadavek NSESSS, příloha 2, bod 1.15

| výsledek                     | stav      | kód stavu | vypsané hlášení              | následující krok |
|------------------------------|-----------|-----------|------------------------------|------------------|
| Kontrolní součty souhlasí.   | v pořádku |           |                              | 19.6             |
| Kontrolní součty nesouhlasí. | chyba     | 444020    | Kontrolní součty nesouhlasí. | 32               |

1.  Ověření, zda je velikost souboru shodná s hodnotou v atributu SIZE

Požadavek NSESSS, příloha 2, bod 1.16

| výsledek                  | stav      | kód stavu | vypsané hlášení                                                                      | následující krok |
|---------------------------|-----------|-----------|--------------------------------------------------------------------------------------|------------------|
| Velikost souboru souhlasí | v pořádku |           |                                                                                      | 19.7             |
| Velikost souboru se liší. | chyba     | 444010    | Velikost souboru … v adresáři komponenty neodpovídá hodnotě uvedené v atributu SIZE. | 32               |

1.  Ověření, zda formát souboru odpovídá mimetype

Pomocí DROID se ověří, zda formát souboru odpovídá mimetype uvedené v atributu MIMETYPE.

Požadavek NSESSS, příloha 2, bod 1.15

| výsledek                  | stav      | kód stavu | vypsané hlášení                                                                          | následující krok |
|---------------------------|-----------|-----------|------------------------------------------------------------------------------------------|------------------|
| Mimetype souboru souhlasí | v pořádku |           |                                                                                          | 20               |
| Mimetype souboru se liší. | chyba     | 444030    | Mimetype souboru … v adresáři komponenty neodpovídá hodnotě uvedené v atributu MIMETYPE. | 32               |

1.  Kontrola, zda element \<mets:mets\> obsahuje právě jeden dceřiný element \<mets:structMap\>

Požadavek NSESSS, příloha 2, bod 1.1

| výsledek                                                                          | stav      | kód stavu | vypsané hlášení                                                                   | následující krok |
|-----------------------------------------------------------------------------------|-----------|-----------|-----------------------------------------------------------------------------------|------------------|
| Element \<mets:mets\> obsahuje právě jeden dceřiný element \<mets:structMap\>.    | v pořádku |           |                                                                                   | 20.1             |
| ‍Element \<mets:mets\> neobsahuje dceřiný element \<mets:structMap\>               | chyba     | 451000    | Element \<mets:mets\> neobsahuje dceřiný element \<mets:structMap\>.              | 32               |
| Element \<mets:mets\> obsahuje více než jeden dceřiný element \<mets:structMap\>. | chyba     | 451010    | Element \<mets:mets\> obsahuje více než jeden dceřiný element \<mets:structMap\>. | 32               |

1.  Kontrola, zda je v elementu \<mets:div\> obsažen atribut DMDID

Element \<mets:div\> musí obsahovat atribut DMDID. Hodnota DMDID musí odkazovat na existující element v části \<mets:dmdSec\> s atributem ID.

Požadavek NSESSS, příloha 2, bod 1.18

| výsledek                                                                                             | stav      | kód stavu | vypsané hlášení                                                                                        | následující krok |
|------------------------------------------------------------------------------------------------------|-----------|-----------|--------------------------------------------------------------------------------------------------------|------------------|
| V elementu \<mets:div\> je obsažen atribut DMDID                                                     | v pořádku |           |                                                                                                        | 20.2             |
| Hodnota atributu DMDID elementu \<mets:div\> není rovna ID nějakého objektu v části \<mets:dmdSec\>. | chyba     | 451015    | Hodnota atribut DMDID elementu \<mets:div\> není rovna ID nějakého objektu v části \<mets:dmdSec\>.    | 32               |
| Atribut DMDID několika elementů \<mets:div\> je rovno stejné hodnotě ID objektu v části \<dmdSec\>.  | chyba     | 451030    | Atributy DMDID několika elementů \<mets:div\> jsou rovny stejné hodnotě ID objektu v části \<dmdSec\>. | 32               |
| Element \<mets:div\> neobsahuje atribut DMDID.                                                       | chyba     | 451020    | Element \<mets:div\> neobsahuje atribut DMDID.                                                         | 32               |

1.  Kontrola, zda je v elementu \<mets:div\> obsažen atribut ADMID a jeho hodnoty

Kontrola, zda ID uvedené v ADMID odpovídá ID některému z elementů amdSec.

Požadavek NSESSS, příloha 2, bod 1.18

| výsledek                                                                                 | stav      | kód stavu | vypsané hlášení                                                                     | následující krok |
|------------------------------------------------------------------------------------------|-----------|-----------|-------------------------------------------------------------------------------------|------------------|
| V elementu \<mets:div\> je obsažen atribut ADMID odpovídající ID amdSecu                 | v pořádku |           |                                                                                     | 20.3             |
| V elementu \<mets:div\> je obsažen atribut ADMID, ale jeho hodnota neodpovídá ID amdSecu | chyba     | 451050    | Atribut ADMID elementu \<mets:div\> neodkazuje na amdSec.                           | 32               |
| ADMID několika elementů \<mets:div\> je rovno stejné hodnotě ID amdSecu                  | chyba     | 451055    | Atributy ADMID několika elementů \<mets:div\> jsou rovny stejné hodnotě ID amdSecu. | 32               |
| Element \<mets:div\> neobsahuje atribut ADMID.                                           | chyba     | 451040    | Element \<mets:div\> neobsahuje atribut ADMID.                                      | 32               |

1.  Kontrola, zda je v elementu \<mets:div\> obsažen atribut Type a obsahuje přípustnou hodnotu "spisový plán", "věcná skupina", "typový spis", "součást", "dil", "spis", "dokument", "komponenta"

Kontrola přípustných hodnot bude case sensitive. Všechny hodnoty musí být malými písmeny.

Hodnota atributu TYPE musí odpovídat typu objektu v \<mets:dmdSec\>, na který odkazuje atribut DMDID. Např. TYPE „spisový plán“ musí odpovídat element \<nsesss:SpisovyPlan\>.

Požadavek NSESSS, příloha 2, bod 1.18

| výsledek                                                                                                                                                                              | stav      | kód stavu | vypsané hlášení                                                                                                                                                                                       | následující krok |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Kontroly proběhly bez chyb.                                                                                                                                                           | v pořádku |           |                                                                                                                                                                                                       | 20.4             |
| Element \<mets:div\> neobsahuje atribut TYPE.                                                                                                                                         | chyba     | 451060    | Element \<mets:div\> neobsahuje atribut TYPE.                                                                                                                                                         | 32               |
| Element \<mets:div\> neobsahuje přípustnou hodnotu "spisový plán", "věcná skupina", "typový spis", "součást", "díl"", "spis", "dokument", "komponenta". Hodnotou atributu TYPE je ... | chyba     | 451070    | Element \<mets:div\> neobsahuje přípustnou hodnotu atributu TYPE ("spisový plán", "věcná skupina", "typový spis", "součást", "díl"", "spis", "dokument", "komponenta"). Hodnotou atributu TYPE je ... | 32               |
| Hodnota atributu TYPE neodpovídá typu objektu v \<mets:dmdSec\>, na který je odkazováno.                                                                                              | chyba     | 451085    | Hodnota atributu TYPE neodpovídá typu objektu v \<mets:dmdSec\>, na který je odkazováno. Hodnota atributu TYPE je …, ale objekt je ...                                                                | 32               |

1.  Kontrola, zda mateřskou entitou elementu \<mets:fprt\> je element \<mets:div\> s atributem Type=“komponenta“

Požadavek NSESSS, příloha 2, bod 1.19

| výsledek                                                                                         | stav      | kód stavu | vypsané hlášení                                                                                      | následující krok |
|--------------------------------------------------------------------------------------------------|-----------|-----------|------------------------------------------------------------------------------------------------------|------------------|
| Mateřskou entitou elementu \<mets:fprt\> je element \<mets:div\> s atributem Type=“komponenta“   | v pořádku |           |                                                                                                      | 20.5             |
| Mateřskou entitou elementu \<mets:fprt\> není element \<mets:div\> s atributem Type=“komponenta“ | chyba     | 451090    | Mateřskou entitou elementu \<mets:fprt\> musí být element \<mets:div\> s atributem Type=“komponenta“ | 32               |

1.  Kontrola atributu FILEID v elementu \<mets:fptr\>

Požadavek NSESSS, příloha 2, bod 1.19

| výsledek                                                                                                         | stav      | kód stavu | vypsané hlášení                                                                               | následující krok |
|------------------------------------------------------------------------------------------------------------------|-----------|-----------|-----------------------------------------------------------------------------------------------|------------------|
| Element \<mets:fptr\> obsahuje atribut FILEID odkazující na existující ID elementu \<mets:file\>                 | v pořádku |           |                                                                                               | 21               |
| Element \<mets:fptr\> obsahuje atribut FILEID, který neodkazuje na existující ID elementu \<mets:file\>          | chyba     | 451100    | Atribut FILEID elementu \<mets:fptr\> odkazuje na neexistujíc element \<mets:file\>           | 32               |
| Více než jeden element \<mets:fptr\> obsahuje atribut FILEID, který odkazuje na stejné ID elementu \<mets:file\> | chyba     | 451110    | Atributy FILEID několika elementů \<mets:fptr\> jsou rovny ID jediného elementu \<mets:file\> | 32               |
| Element \<mets:fptr\> neobsahuje atribut FILEID.                                                                 | chyba     | 451080    | Element \<mets:fptr\> neobsahuje atribut FILEID.                                              | 32               |

1.  Kontrola, zda zanoření elementů v sekci \<mets:structMap\> odpovídá NS. Spisový plán má více věcných skupin. Věcné skupiny maj spisy nebo typové spisy nebo dokumenty. Typové spisy mají díly. Spisy a díly mají dokumenty. Dokumenty mají bin. Komponenty

Zejména podle § 65 odst. 1 Zákona; NSESSS, body 1.19, 1.37, 1.39, 1.47, 1.51.

| výsledek                                                                                                                                                            | stav      | kód stavu | vypsané hlášení                                                                                                                                                     | následující krok |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Zanoření elementů \<mets:div\> dle atributu TYPE a elementů \<mets:fptr\> v sekci \<mets:structMap\> odpovídá Národnímu standardu.                                  | v pořádku |           |                                                                                                                                                                     | 22               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:structMap\> není rovna "spisový plán".                                                        | chyba     | 452010    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:structMap\> není rovna "spisový plán".                                                        | 32               |
| Element \<mets:div\> s atributem TYPE="spisový plán" neobsahuje žádný dceřiný element.                                                                              | chyba     | 452020    | Element \<mets:div\> s atributem TYPE="spisový plán" neobsahuje žádný dceřiný element.                                                                              | 32               |
| Element \<mets:div\> s atributem TYPE="spisový plán" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                         | chyba     | 452030    | Element \<mets:div\> s atributem TYPE="spisový plán" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                         | 32               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="spisový plán"\> není rovna "věcná skupina".                                         | chyba     | 452040    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="spisový plán"\> není rovna "věcná skupina".                                         | 32               |
| Element \<mets:div\> s atributem TYPE="věcná skupina" neobsahuje žádný dceřiný element.                                                                             | chyba     | 452050    | Element \<mets:div\> s atributem TYPE="věcná skupina" neobsahuje žádný dceřiný element.                                                                             | 32               |
| Element \<mets:div\> s atributem TYPE="věcná skupina" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                        | chyba     | 452060    | Element \<mets:div\> s atributem TYPE="věcná skupina" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                        | 32               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="věcná skupina"\> není rovna "věcná skupina", "typový spis", "spis" nebo "dokument". | chyba     | 452070    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="věcná skupina"\> není rovna "věcná skupina", "typový spis", "spis" nebo "dokument". | 32               |
| Element \<mets:div\> s atributem TYPE="spis" neobsahuje žádný dceřiný element.                                                                                      | chyba     | 452080    | Element \<mets:div\> s atributem TYPE="spis" neobsahuje žádný dceřiný element.                                                                                      | 32               |
| Element \<mets:div\> s atributem TYPE="spis" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                                 | chyba     | 452090    | Element \<mets:div\> s atributem TYPE="spis" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                                 | 32               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="spis"\> není rovna "dokument".                                                      | chyba     | 452100    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="spis"\> není rovna "dokument".                                                      | 32               |
| Element \<mets:div\> s atributem TYPE="typový spis" neobsahuje žádný dceřiný element.                                                                               | chyba     | 452110    | Element \<mets:div\> s atributem TYPE="typový spis" neobsahuje žádný dceřiný element.                                                                               | 32               |
| Element \<mets:div\> s atributem TYPE="typový spis" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                          | chyba     | 452120    | Element \<mets:div\> s atributem TYPE="typový spis" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                          | 32               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="typový spis"\> není rovna "součást".                                                | chyba     | 452130    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="typový spis"\> není rovna "součást".                                                | 32               |
| Element \<mets:div\> s atributem TYPE="součást" neobsahuje žádný dceřiný element.                                                                                   | chyba     | 452140    | Element \<mets:div\> s atributem TYPE="součást" neobsahuje žádný dceřiný element.                                                                                   | 32               |
| Element \<mets:div\> s atributem TYPE="součást" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                              | chyba     | 452150    | Element \<mets:div\> s atributem TYPE="součást" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                              | 32               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="součást"\> není rovna "díl".                                                        | chyba     | 452160    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="součást"\> není rovna "díl".                                                        | 32               |
| Element \<mets:div\> s atributem TYPE="díl" neobsahuje žádný dceřiný element.                                                                                       | chyba     | 452170    | Element \<mets:div\> s atributem TYPE="díl" neobsahuje žádný dceřiný element.                                                                                       | 32               |
| Element \<mets:div\> s atributem TYPE="díl" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                                  | chyba     | 452180    | Element \<mets:div\> s atributem TYPE="díl" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                                  | 32               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="díl"\> není rovna "dokument".                                                       | chyba     | 452190    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="díl"\> není rovna "dokument".                                                       | 32               |
| Element \<mets:div\> s atributem TYPE="dokument" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                             | chyba     | 452200    | Element \<mets:div\> s atributem TYPE="dokument" obsahuje dceřiný element jiného typu než \<mets:div\>.                                                             | 32               |
| Element \<mets:div TYPE="dokument"\> obsahuje element \<mets:fptr\>.                                                                                                | chyba     | 452210    | Element \<mets:div TYPE="dokument"\> obsahuje element \<mets:fptr\>.                                                                                                | 32               |
| Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="dokument"\> není rovna "komponenta".                                                | chyba     | 452220    | Hodnota atributu TYPE dceřiného elementu \<mets:div\> elementu \<mets:div TYPE="dokument"\> není rovna "komponenta".                                                | 32               |
| Element \<mets:div\> s atributem TYPE="komponenta" obsahuje dceřiný element jiného typu než \<mets:fptr\>.                                                          | chyba     | 452230    | Element \<mets:div\> s atributem TYPE="komponenta" obsahuje dceřiný element jiného typu než \<mets:fptr\>.                                                          | 32               |

1.  Kontrola, zda element \<nsesss:Dokument\>, jehož předkem je element \<nsesss:Spis\> nebo \<nsesss:Dil\> neobsahuje v sekci \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\>

Požadavek NSESSS, příloha 2, komentář k prvku MaterskeEntity: Prvek je povinný pouze v případě, že je entita "dokument" použita jako základní entita.

| výsledek                                                                                                                                                                                                                   | stav      | kód stavu | vypsané hlášení                                                                                                                                                                                                            | následující krok |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Element \<nsesss:Dokument\>, jehož předkem je element \<nsesss:Spis\> nebo \<nsesss:Dil\> neobsahuje v sekci \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\>.                                                         | v pořádku |           |                                                                                                                                                                                                                            | 23               |
| Element \<nsesss:Dokument\>, jehož předkem je element \<nsesss:Spis\> nebo \<nsesss:Dil\>, obsahuje v sekci \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\>. Hodnota atributu ID elementu \<nsesss:Dokument\> je ...  | chyba     | 453010    | Element \<nsesss:Dokument\>, jehož předkem je element \<nsesss:Spis\> nebo \<nsesss:Dil\>, obsahuje v sekci \<nsesss:Trideni\> element \<nsesss:MaterskeEntity\>. Hodnota atributu ID elementu \<nsesss:Dokument\> je ...  | 32               |

1.  Porovnání zda část spisového plánu od entity spisový plán po entitu dokument uvedená v sekci \<mets:structMap\> se shoduje s částí spisového plánu uvedeného ve jmenném prostoru nsesss v sekci \<mets:dmdSec\>

| *výsledek*                                                                                                                                                                                                                                                                                                  | *stav*    | *kód stavu* | *vypsané hlášení*                                                                                                                                                                                                                                                                                           | *následující krok* |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Část spisového plánu od entity spisový plán po entitu dokument uvedená v sekci \<mets:structMap\> se shoduje s částí spisového plánu uvedeného ve jmenném prostoru nsesss v sekci \<mets:dmdSec\>.                                                                                                          | v pořádku |             |                                                                                                                                                                                                                                                                                                             | 24                 |
| Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v části dmdSec není, element \<mets:div\> s atributy TYPE=... a DMDID=.… v části structMap je                                                                                                                                              | chyba     | 454010      | Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v části dmdSec není, element \<mets:div\> s atributy TYPE=... a DMDID=.… v části structMap je                                                                                                                                              | 32                 |
| Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v části dmdSec je, element \<mets:div\> s atributy TYPE=... a DMDID=.… v části structMap není.                                                                                                                                             | chyba     | 454020      | Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v části dmdSec je, element \<mets:div\> s atributy TYPE=... a DMDID=.… v části structMap není.                                                                                                                                             | 32                 |
| Nesoulad mezi dmdSec a structMap. element \<nsesss:...\> s atributem ID=... s podřízeným element em \<nsesss:...\> s atributem ID=... v části dmdSec není, element \<mets:div\> s atributy TYPE=... a DMDID=... s podřízeným element em \<mets:div\> s atributy TYPE=... a DMDID=... v části structMap je.  | chyba     | 454030      | Nesoulad mezi dmdSec a structMap. Element \<nsesss:...\> s atributem ID=... s podřízeným element em \<nsesss:...\> s atributem ID=... v části dmdSec není, element \<mets:div\> s atributy TYPE=... a DMDID=... s podřízeným element em \<mets:div\> s atributy TYPE=... a DMDID=... v části structMap je.  | 32                 |
| Nesoulad mezi dmdSec a structMap. element \<nsesss:...\> s atributem ID=... s podřízeným elementem \<nsesss:...\> s atributem ID=... v části dmdSec je, element \<mets:div\> s atributy TYPE=... a DMDID=... s podřízeným elementem \<mets:div\> s atributy TYPE=... a DMDID=... v části structMap není.    | chyba     | 454040      | Nesoulad mezi dmdSec a structMap. Element \<nsesss:...\> s atributem ID=... s podřízeným elementem \<nsesss:...\> s atributem ID=... v části dmdSec je, element \<mets:div\> s atributy TYPE=... a DMDID=... s podřízeným elementem \<mets:div\> s atributy TYPE=... a DMDID=... v části structMap není.    | 32                 |

1.  Kontrola, zda přiložený soubor uvedený v sekci \<mets:file\> patří do stejné nsesss:Komponenta jako jeho obraz uveden ve strukturální mapě v tagu \<mets:div\>

Test se provádí jen v případě, kdy je přítomna sekce \<mets:fileSec\>.

| výsledek                                                                                                                                              | stav      | kód stavu | vypsané hlášení                                                                                                                                                                       | následující krok |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Přiložený soubor uvedený v sekci \<mets:file\> patří do stejného nsesss:Komponenta jako její obraz uvedený ve strukturální mapě v tagu \<mets:div\>   | v pořádku |           |                                                                                                                                                                                       | 25               |
| Přiložený soubor uvedený v sekci \<mets:file\> nepatří do stejného nsesss:Komponenta jako její obraz uvedený ve strukturální mapě v tagu \<mets:div\> | chyba     | 455050    | Komponenta uvedená v sekci \<mets:file\> nepatří do stejného dokumentu jako její obraz uvedený ve strukturální mapě v elementu \<mets:div\>. Atribut ID elementu \<mets:file\> je ... | 32               |

1.  Testy obsahu

Kapitola obsahuje testy faktického vyplnění některých elementů. Kompletní testování může skončit dvěma výsledky a zahajuje se testem 25.1 Kontrola duplicity identifikátorů (včetně zdroje).

Požadavek NSESSS, bod 2.7.1.

| *výsledek*                       | *stav*    | *kód stavu* | *vypsané hlášení*                        | *následující krok* |
|----------------------------------|-----------|-------------|------------------------------------------|--------------------|
| Kontroly proběhly bez chyb       | v pořádku |             |                                          | 26                 |
| Při kontrole byly nalezeny chyby | chyba     |             | Při kontrole obsahu byly nalezeny chyby. | 32                 |

1.  Kontrola duplicity identifikátorů (včetně zdroje)

V SIPu se nesmí vyskytovat dvě entity, které mají stejný identifikátor pocházející ze stejného zdroje, ale rozdílný obsah. Dle přílohy č.2 NSeSSS má být \<nsesss:Identifikátor\> jedinečný v celém systému spisové služby a v rámci jednoho spisového plánu. Dvě entity se stejným identifikátorem ze stejného zdroje a rozdílným obsahem tedy nemohou existovat. Tato kontrola se netýká elementů typu \<nsesss:tOdkaz\>: OdkazVstup, OdkazPuvodniKomponenta, OdkazPuvodniDokument, OdkazVystup, OdkazVytah, OdkazZtvarneni, OdkazVyrizujiciDokument, OdkazVyrizovanyDokument, KrizovyOdkaz

Požadavek NSESSS, bod 2.7.1.

| *výsledek*                                                                | *stav*    | *kód stavu* | *vypsané hlášení*                                                                             | *následující krok* |
|---------------------------------------------------------------------------|-----------|-------------|-----------------------------------------------------------------------------------------------|--------------------|
| Nevyskytují se duplicitní identifikátory                                  | v pořádku |             |                                                                                               | 25.2               |
| Nejméně dvě entity mají shodný identifikátor a zdroj, ale rozdílný obsah. | chyba     | 471010      | Nejméně dvě entity mají shodný identifikátor a zdroj (nsesss:Identifikator) a rozdílný obsah. | 32                 |

1.  Kontrola vyplnění identifikátorů

Každá entita ve spisové službě musí mít jedinečný identifikátor.

Požadavek NSESSS, bod 2.7.1.

| *výsledek*                                                 | *stav*    | *kód stavu* | *vypsané hlášení*                                            | *následující krok* |
|------------------------------------------------------------|-----------|-------------|--------------------------------------------------------------|--------------------|
| Všechny elementy \<nsesss:Identifikator\> mají hodnotu.    | v pořádku |             |                                                              | 25.3               |
| Alespoň jeden element \<nsesss:Identifikator\> je prázdný. | chyba     | 471020      | Nejméně jeden element \<nsesss:Identifikator\> nemá hodnotu. | 32                 |

1.  Kontrola vyplnění zdroje u \<nsesss:Identifikator\>

U každého identifikátoru by měl být vyplněn zdroj.

Požadavek NSESSS, Příloha 2, komentář k atributu \<zdroj\>: *„Povinný prvek pro zaznamenání názvu zdroje identifikátoru. V případě identifikace entit nebo některých objektů je zdrojem ERMS, v případě identifikace subjektů může být zdrojem například rodné číslo, klientské číslo, zaměstnanecké označení, služební číslo oprávněné úřední osoby (fyzické osoby) nebo IČ, DIČ (právnické osoby).“*

| *výsledek*                                                                                | *stav*     | *kód stavu* | *vypsané hlášení*                                                 | *následující krok* |
|-------------------------------------------------------------------------------------------|------------|-------------|-------------------------------------------------------------------|--------------------|
| Všechny elementy \<nsesss:Identifikator\> mají neprázdný atribut zdroj.                   | v pořádku  |             |                                                                   | 25.4               |
| Alespoň jeden element \<nsesss:Identifikator\> postrádá atribut zdroj nebo ho má prázdný. | upozornění | 471030      | Nejméně jeden element \<nsesss:Identifikator\> nemá uveden zdroj. | 25.4               |

1.  Kontrola vyplnění evidenčního čísla spisu a dokumentu.

Evidenční číslo může být vynecháno pro spisy uzavřené před 1. 8. 2012.

Požadavek podle Vyhlášky 259/2012 Sb. § 11, § 12; příloha 2 NSESSS, komentář prvku \<EvidencniCislo\>

| *výsledek*                                                  | *stav*    | *kód stavu* | *vypsané hlášen*                                | *následující krok* |
|-------------------------------------------------------------|-----------|-------------|-------------------------------------------------|--------------------|
| Element \<nsesss: EvidencniCislo\> je vyplněn               | v pořádku |             |                                                 | 25.5               |
| Element \<nsesss: EvidencniCislo\> je přítomen a je prázdný | chyba     | nová        | Element \<nsesss: EvidencniCislo\> není vyplněn | 32                 |
| Element \<nsesss: EvidencniCislo\> není přítomen            | chyba     | nová        | Chybí element \<nsesss: EvidencniCislo\>        | 32                 |

1.  Kontrola vyplnění pořadového čísla dokumentu, pod nímž je evidován v elektronickém systému spisové služby

Pořadové číslo musí být vyplněno, pokud se nejedná o samostatnou evidenci.

Požadavek Vyhlášky 259/2012 Sb., § 10 odst. 1 písm. a), příloha 2

| *výsledek*                                                 | *stav*    | *kód stavu* | *vypsané hlášení*                               | *následující krok* |
|------------------------------------------------------------|-----------|-------------|-------------------------------------------------|--------------------|
| Element \<nsesss: PoradoveCislo\> je vyplněn               | v pořádku |             |                                                 | 25.6               |
| Element \<nsesss: PoradoveCislo\> je přítomen a je prázdný | chyba     | nová        | Element \<nsesss: PoradoveCislo \> není vyplněn | 32                 |
| Element \<nsesss: PoradoveCislo\> není přítomen            | chyba     | nová        | Chybí element \<nsesss: PoradoveCislo \>        | 32                 |

1.  Kontrola vyplnění jména ze jmenného rejstříku
-   

Při použití prvku "NazevFyzickeOsoby“ je nutné vyplnit skutečné jméno osoby, nikoliv bezvýznamový identifikátor. Může se vyskytovat jako Subjekt v prvku- Zpracovatel, Posuzovatel, Odesilatel, Autor, Prijemce, Konzultant.

Požadavek Vyhlášky 259/2012 Sb. § 10 odst. 2 písm. f)

| *výsledek*                                                         | *stav*    | *kód stavu* | *vypsané hlášení*                                              | *následující krok* |
|--------------------------------------------------------------------|-----------|-------------|----------------------------------------------------------------|--------------------|
| V elementu \<nsesss: NazevFyzickeOsoby \> je vyplněno jméno osoby  | v pořádku |             |                                                                | 25.7               |
| V elementu \<nsesss: NazevFyzickeOsoby \> je použit identifikátor  |           | nová        | Místo jména fyzické osoby je použit bezvýznamový identifikátor | 32                 |
