# Spjall Desktop

Staðbundið Ollama-spjall og Word-, Excel-, PowerPoint- og PDF-skjalagerð í ljósu Windows-viðmóti.

## Setja upp á Windows

1. Sæktu **Spjall-Setup-1.3.0-Windows-x64.exe** úr [v1.3.0](https://github.com/arnarsmara/spjall-desktop/releases/tag/v1.3.0).
2. Keyrðu uppsetninguna og veldu íslensku eða ensku.
3. Ræstu **Spjall** úr Start-valmyndinni.
4. Settu upp **Ollama fyrir Windows** ef það er ekki til staðar og sæktu módel í appinu.

**Python þarf ekki að setja upp.** Python og nauðsynleg skjalavinnslusöfn fylgja forritinu. Ollama og módel fylgja ekki með.

Uppsetningin er fyrir Windows 10/11 x64 og núverandi notanda, án stjórnandaréttinda. Hún býr til Start-valmyndarflýtileið og býður valfrjálsa skjáborðsflýtileið. Edge er notað fyrir appgluggann, annars sjálfgefinn vafri.

## Gögn og uppfærslur

Samtöl og stillingar geymast í `%LOCALAPPDATA%\ArnarSpjall`. Hvorki uppsetning né fjarlæging eyðir þeirri möppu. Engin notendagögn, samtöl, vafrasnið eða einkaskjöl fylgja dreifingunni.

Appið athugar nýjar GitHub-útgáfur einu sinni á sólarhring meðan það er opið. Uppfærslur eru tilkynntar, en ekki settar upp sjálfkrafa. Lokaðu appinu áður en þú keyrir næstu uppsetningarskrá.

## Skill og skjöl

### Skjalasafn fyrir verkefni

Veldu verkefnamöppu til að skrá Word-, Excel- og PDF-skjöl (`.docx`, `.xlsx` og `.pdf`). Þegar skráningu lýkur geturðu spurt um efnið í spjallinu. Veldu safn undir **Skjalasafn samtals**; valið varðveitist með samtalinu. **Endurlesa safn** uppfærir eftir breytingar. **Staða safns** sýnir villur og skrár sem voru styttar.

Heimildabrot við svarið sýna skrá og staðsetningu, þar á meðal Excel-blað og línur. Leitin notar orð og orðstofna og sendir takmörkuð brot, ekki öll skjölin. Excel-formúlur eru ekki endurreiknaðar. Textasafnið er staðbundið og fylgir ekki dreifingu.

Sex aðlagaðir skill-pakkar fylgja: Hallmark, Frontend Design, Word, Excel, PowerPoint og PDF. Veldu **Skills → Setja upp** og **Sjálfvirkt skill**. Skjöl eru yfirfarin áður en þau eru vistuð í valinni möppu. Yfirfarðu alltaf líkanasvör og skjöl áður en þau eru notuð.

## Undirritun

Uppsetningarskráin er ekki undirrituð með útgefandaskírteini. Windows getur birt viðvörun um óþekktan útgefanda. SHA256-gátlisti fylgir hverri Release.

Leyfi fylgipakka og skill-pakka fylgja forritinu. Eldri v1.0.0 er Python-pakki og krefst sérstakrar Python-uppsetningar; nýja EXE-uppsetningin gerir það ekki.

PDF og OCR: Síður án textalags eru lesnar með innbyggðri Tesseract-textagreiningu á íslensku og ensku. Vinnslan er staðbundin, engin skjöl eru send í OCR-skýjaþjónustu. Heimildir sýna blaðsíðu og (OCR). Veldu Endurlesa safn eftir uppfærsluna. OCR getur ranglesið orð, tölur og töflur; yfirfarðu mikilvægar upplýsingar í frumskjalinu. Handrit og mjög óskýrar eða rangt snúnar síður geta lesist illa. Síður sem hafa þegar textalag eru ekki OCR-greindar. Lykilorðsvarin PDF eru ekki lesin.

OCR-mörk: allt að 300 PDF-síður innan almennra textamarka, 45 sekúndur á OCR-síðu og um 3 mínútna OCR-vinnsla á skjal (síðasta síða getur lokið eftir mörkin). Staða safns sýnir síður sem ekki tókst að lesa eða var sleppt. Tímabundnu PDF-afriti er eytt við venjuleg lok vinnslu; við óvænta lokun getur það setið eftir í %LOCALAPPDATA%\ArnarSpjall\ocr-work. Frumskjalið er aldrei endurskrifað.


Sæktu fulla app-pakkann úr [Releases](https://github.com/arnarsmara/spjall-desktop/releases). Sjálfvirku Source code-viðhengin eru ekki uppsetningarpakki appsins.
