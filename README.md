# Spjall Desktop 1.0.0

Staðbundið spjall og skjalagerð fyrir Windows með Ollama. Ljóst viðmót með hvítum bakgrunni.

## Uppsetning

1. Settu upp **Python 3.12, 64-bita fyrir Windows**, með tkinter og Python á PATH.
2. Settu upp og opnaðu **Ollama fyrir Windows**. Microsoft Edge þarf að vera uppsett fyrir appgluggann; annars opnast sjálfgefinn vafri.
3. Sæktu `Spjall-Desktop-1.0.0-Windows-x64-Python312.zip` úr þessari Release og afþjappaðu í möppu sem þú hefur skrifaðgang að.
4. Tvísmelltu á `Raesa-spjall.bat`.
5. Veldu módel og smelltu á **Sækja / uppfæra** ef það hefur ekki þegar verið sótt. Módel fylgja ekki ZIP-pakkanum.

Þetta er Python-forritspakki, ekki sjálfstætt EXE-uppsetningarforrit. Python 3.12 64-bita er nauðsynlegt vegna meðfylgjandi Windows-fylgipakka. Fyrsta niðurhal módels notar net og getur verið stórt.

## Virkni

- Samhliða samtöl með staðbundnum Ollama-módelum.
- Búa til Word, Excel, PowerPoint og PDF úr spjallinu, yfirfara og vista í valinni möppu.
- Afmarkaðar breytingar á fyrirliggjandi Word- og Excel-skjölum með vistun í nýtt afrit.
- Sex uppsetjanleg skill: Hallmark, Frontend Design, Word, Excel, PowerPoint og PDF. Opnaðu **Skills**, settu upp þau sem þú vilt nota og veldu **Sjálfvirkt skill**.
- Dagleg athugun á nýjustu almennu GitHub Release meðan appið er opið. Uppfærslur eru tilkynntar en ekki settar upp sjálfkrafa.

## Gögn og uppfærsla

Engin samtöl, einkaskjöl, API-lyklar, vafrasnið eða persónulegar stillingar fylgja þessari dreifingu.
Appið býr til sín notendagögn í `%LOCALAPPDATA%\ArnarSpjall`. Fyrirliggjandi samtöl á sama Windows-aðgangi eru áfram tiltæk; ekki eyða þeirri möppu við uppfærslu.

Við uppfærslu: ljúktu vinnslu, lokaðu appinu og afþjappaðu nýju útgáfunni í nýja möppu. Ræstu þaðan. Endurgerðu eða festu flýtileið aftur ef hún vísar á gömlu forritsmöppuna.

Uppfærslur nota https://github.com/arnarsmara/spjall-desktop. Athugunin sendir ekki samtöl eða skjöl til GitHub. Niðurhal módela, uppfærsluathugun og valfrjálst Astryx nota net.

## Takmarkanir

Yfirfarðu efni frá líkaninu áður en þú notar það. Forskoðun skjala sýnir efni og er ekki nákvæm eftirlíking af Word eða PowerPoint. Excel-formúlur reiknast í Excel, ekki í appinu. Flóknir Excel-eiginleikar geta breyst við vistun afrits. PDF notar Arial úr Windows.

Skill-pakkarnir eru aðlagaðar textaleiðbeiningar fyrir Ollama, ekki fullur Claude-verkfærabúnaður. Astryx er valfrjálst og þarf sérstaka uppsetningu.

## Fylgipakkar

Skjalavinnslusöfn fylgja í `_vendor`; haltu möppunni með appinu. Leyfi þeirra eru í viðkomandi `.dist-info` möppum. Skill-leyfi og upprunaupplýsingar fylgja hverjum pakka í `skill-packages`.


Sæktu fulla app-pakkann úr [Releases](https://github.com/arnarsmara/spjall-desktop/releases). Sjálfvirku Source code-viðhengin eru ekki uppsetningarpakki appsins.
