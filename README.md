# 🍳 ItzStepix's – appka pro restauraci (Android)

Appka pro restauraci: **Zákazník** objednává z menu, **Zaměstnanec** dostává objednávky a nastavuje čas.
Zákazník mezitím vidí v záložce **Čekání** velký odpočet.

| Čekání | Hodnocení | Zaměstnanec |
|---|---|---|
| ![](docs/uvod.png) | ![](docs/cekani.png) | ![](docs/zamestnanec.png) |

## 🍽️ Menu

| | Cena |
|---|---|
| 🍳 Míchaná vajíčka | 45 Kč |
| 🍳 Volská oka | 40 Kč |
| 🍞 Toast | 50 Kč |
| 💧 Voda | 10 Kč |

## ⬇️ Stažení

**[Stáhnout nejnovější APK](https://github.com/ItzStepix/restaurace-apk/releases/latest)** (Android 7.0 a novější)

1. Na telefonu stáhni `restaurace.apk`.
2. Otevři ho. Když se Android zeptá, povol *Instalace neznámých aplikací*.
3. Udělej to na všech telefonech v restauraci.

## 📱 Jak to funguje

- 📶 Všechny telefony musí být na **stejné Wi-Fi**.
- 👆 Telefon pro hosty je jako **objednávací tabule**: černý úvod s logem a jezdícími obrázky jídel, „Klikněte zde a objednejte“ → menu → Čekání. Když host odejde, zaměstnanec dá **Odešel**.
- 🙋 **Zákazník** nemá jméno. Sám se připojí k zaměstnanci, který má **nejmíň zákazníků**, a dostane číslo (Zákazník 1, 2…).
- 🧑‍🍳 **Zaměstnanec** se odemyká **heslem** a jmenuje se *Pan …* nebo *Paní …*.
- 🔒 Po **3 špatných heslech** se heslo zamkne (5 min, 15 min, 1 h) a **všem zaměstnancům** to zavibruje.
- 🏠 Záložky jsou ve sloupci vpravo. Host má **Menu**, **Čekání**, **Chaty** a **Hodnocení**, nahoře tlačítko **Zavolat**. Zaměstnanec má **Objednávky**, **Hosté** (i s obrazovkami telefonů), **Chaty**, **Hodnocení** a **Profil**.
- ⭐ **Hodnocení**: průměr nahoře a anonymní hosté s hvězdičkami. Host může jednou za návštěvu dát hvězdičky.
- 👆 Posouvání prstem nic nezmáčkne, seznamy jdou posouvat odkudkoliv.
- 🔢 Každá objednávka má **číslo** (#12) a zaměstnanec vidí, jak dlouho čeká („3 min“).
- 📶 Bez Wi-Fi host uvidí **„Špatné připojení“**.
- ⏸️ Objednávka jde dát na **pauzu**, host pak vidí „Chvilku…“.
- 🖼️ V Telefonech je **velký náhled** obrazovky hosta a telefon jde **zamknout**.
- ⏱️ Každá objednávka má předem **10 minut**. Zaměstnanec to upraví **−10 s / +10 s** a dá **Start**.
- ⏳ V **Čekání** host vidí černé dlaždice s bílým odpočtem a pod ním název jídla.
- 🗑️ Host může **zrušit objednávku**, dokud ji zaměstnanec nespustí.
- 💬 Host může za návštěvu napsat **5 zpráv**, zaměstnanec kolik chce. Nepřečtené zprávy: **Chaty (1)** … **Chaty (9+)**.
- 📡 Když se telefon hosta odpojí, zaměstnanci zavibruje **„Stůl 3 se odpojil“**. Po výpadku Wi-Fi se telefon vrátí ke stejnému zaměstnanci a nic se neztratí.
- 🔐 Host vidí jen **svoje** objednávky a svůj účet.
- 📳 Appka nemá zvuky, jen **vibrace**. Každá věc vibruje jinak: objednávka 1×, volání 2×, placení 3×.
- ⏱️ Objednávky jsou seřazené podle času, **nejmíň času nahoře**. Posledních 10 s karta jemně bliká červeně.
- ↩️ **Odešel** jde 10 s vrátit. **Nový den** začne čísla hostů zase od 1.
- 🎨 V Chatech má každý host barevné kolečko s číslem.
- ⚫ Černobílé ikony **Material Symbols** a plynulé přepínání záložek.
- 🛒 Menu jsou **dlaždice** s obrázky. Klepnutím se jídlo přidá do **košíku** a vše se objedná najednou.
- 🙋 Host vidí **„Číšník jde k vám“** a **„Číšník servíruje“**.
- 📱 V záložce **Hosté** je baterie a obrazovka každého telefonu pro hosty.
- ✏️ Zaměstnanec si v appce **přidá jídlo** a vlastní **rychlé odpovědi**.
- 🔔 Zákazník může **zavolat obsluhu** a po jídle dát **hodnocení**.
- 🚫 Zaměstnanec může označit jídlo jako **Došlo**.
- 🪑 Zaměstnanec nastaví telefonu **číslo stolu** a pak všude vidí „Stůl 3“.
- 🧾 Zaměstnanec vidí **účet** každého zákazníka. Tlačítko **Odešel** ukáže, kolik zaplatit, a telefon zákazníka připraví pro dalšího hosta.
- 💬 V chatu jsou rychlé zprávy na jedno klepnutí.

## 📌 Telefon jen pro restauraci

- Appka se při spuštění **připne**. Android se zeptá „Připnout aplikaci?“, dej **OK**.
- Pak nejde odejít, stáhnout horní lištu ani přepnout na jinou appku.
- Vypnout ji umí jen zaměstnanec: tajným gestem a heslem.
- 💡 Tip: v nastavení telefonu zapni *Připnutí aplikace* a *Před odepnutím požádat o PIN*. Pak appku nikdo jiný neodepne ani tlačítky telefonu.

**Telefony se nevidí?** Některé Wi-Fi pro hosty telefony mezi sebou blokují. Pak použij domácí Wi-Fi nebo hotspot z telefonu.

---

Vytvořeno v [Godotu](https://godotengine.org), písmo [Nunito](https://github.com/googlefonts/nunito) (SIL Open Font License), ikony [Material Symbols](https://github.com/google/material-design-icons) (Apache 2.0).
Bez reklam a bez účtů. Nic neodchází mimo vaši Wi-Fi. Zdrojový kód je v soukromém repozitáři.
