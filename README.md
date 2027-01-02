# Spjall Desktop

Staðbundið Ollama-spjall og Word-, Excel-, PowerPoint- og PDF-skjalagerð í ljósu Windows-viðmóti.

## Setja upp á Windows

1. Sæktu **Spjall-Setup-1.5.0-Windows-x64.exe** úr [v1.5.0](https://github.com/arnarsmara/spjall-desktop/releases/tag/v1.5.0).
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

## Word-sniðmát, CSV og hönnunarleiðbeiningar

Veldu **＋ Word-sniðmát / CSV** undir spjallinu. Veldu `.docx` sniðmát, `.csv` gögn, ár og kafla sem líkanið má fylla. Smelltu á **Nota í þessu samtali** og biddu um Word-skjal. Hallmark Word-hönnun leiðbeinir um skipulag; sniðmátið ræður raunverulegu útliti. Ef Anthropic Word er uppsett og virkt er það einnig valið sjálfvirkt. Yfirfarðu tillöguna og vistaðu nýtt afrit.

Allar valdar CSV-línur þurfa að koma nákvæmlega einu sinni fyrir. Gildi fara beint úr CSV í tveggja dálka töflur; líkanið leggur til texta og kaflaskiptingu. Ár eru ekki færð sjálfkrafa. Sniðmát þarf Word-fyrirsagnastíla. Forsíða, myndir, haus/fótur, stílar og óvaldir kaflar haldast. Velja má að skipta út einföldum texta undir völdum fyrirsögnum, en fyrirliggjandi töflur og flóknir Word-hlutir haldast og þarf að yfirfara mögulegar tvítekningar í Word. Efnisyfirlit er merkt til uppfærslu við opnun.

Forskoðun sýnir efni en er ekki nákvæm Word-síðuforskoðun. Frumskrár haldast óbreyttar. Sniðmát og CSV fylgja ekki dreifingu appsins. Hámark: 20 MB sniðmát, 1 MB CSV, 500 gagnalínur, 12 dálkar og takmarkað heildartextamagn; stærri gögn eru ekki stytt hljóðlega.

## DeepSeek Harness

Veldu **DeepSeek Harness** í Spjall, veldu uppsett Ollama-módel og smelltu á **Ræsa og opna**. Sérstakt Harness-vafraviðmót opnast. Veldu eigin möppu undir **Workspaces** þar; fyrsta ræsing býr til tóma möppu í sérstöku gagnasvæði Spjall. **Opna aftur** opnar viðmótið og **Stöðva Harness** stöðvar keyrsluna. Lokun Spjall stöðvar einnig Harness og undirferli þess.

Opinber Windows-keyrsla DeepSeek Harness **0.3.0-rc.2** fylgir uppsetningunni ásamt innbyggðu Node-umhverfi. Þetta er valfrjáls forskoðunarútgáfa með verkfæraköllum og skráavinnu. Ollama-líkanið þarf að styðja verkfæraköll; gæði ráðast af líkani og vélbúnaði. Opinber verkefnissíða: https://github.com/deepseek-ai/deepseek-harness

Sjálfgefið notar Harness staðbundið Ollama, `workspace-write` og samþykktarbeiðnir. Sending samtalaskráa til DeepSeek og mæligagna er óvirk. Yfirfarðu leyfisbeiðnir í Harness. Breytingar á stillingum innan Harness geta breytt líkani, veitanda og heimildum; þær eru ekki yfirskrifaðar í prófíl þess.

Samtöl, skjalasafn, skill og Word-sniðmát úr Spjall flytjast ekki sjálfkrafa yfir. Word/Excel/PDF-vinnsla Spjall helst í venjulega viðmótinu. Viðbótar Office/Python-verkfæri Harness fylgja ekki þessum pakka. Harness-gögn geymast í `%LOCALAPPDATA%\ArnarSpjall\deepseek-harness` og fylgja aldrei dreifingu.


Sæktu fulla app-pakkann úr [Releases](https://github.com/arnarsmara/spjall-desktop/releases). Sjálfvirku Source code-viðhengin eru ekki uppsetningarpakki appsins.
