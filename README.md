# 🍳 ItzStepix's – appka pro restauraci (Android)

Appka pro restauraci: **Zákazník** objednává z menu, **Zaměstnanec** dostává objednávky a nastavuje čas.
Jídlo se pak „vyrábí“ na barevném **jezdicím pásu**: nádoba jede od stanice ke stanici a stroje do ní přidávají přísady.

| Toast na pásu | Volská oka na pásu | Zaměstnanec |
|---|---|---|
| ![](docs/linka-toast.png) | ![](docs/linka-volska-oka.png) | ![](docs/zamestnanec.png) |

## 🍽️ Menu

| Jídlo | Cena | Stanice na pásu |
|---|---|---|
| Míchaná vajíčka | 45 Kč | vajíčka → sůl a máslo → míchání → pečení → pažitka |
| Volská oka | 40 Kč | máslo → vajíčka → sůl a pepř → pečení |
| Toast | 50 Kč | toast → kečup → půlka sýra → šunka → toast → zapékání |

## ⬇️ Stažení

**[Stáhnout nejnovější APK](https://github.com/ItzStepix/restaurace-apk/releases/latest)** (Android 7.0 a novější)

1. Na telefonu stáhni `restaurace.apk`.
2. Otevři ho. Když se Android zeptá, povol *Instalace neznámých aplikací*.
3. Udělej to na všech telefonech v restauraci.

## 📱 Jak to funguje

- 📶 Všechny telefony musí být na **stejné Wi-Fi**.
- 🙋 **Zákazník** nemá jméno. Sám se připojí k zaměstnanci, který má **nejmíň zákazníků**, a dostane číslo (Zákazník 1, 2…).
- 🧑‍🍳 **Zaměstnanec** se odemyká **heslem** a jmenuje se *Pan …* nebo *Paní …*.
- 🔒 Po **3 špatných heslech** se heslo zamkne (5 min, 15 min, 1 h) a **všem zaměstnancům** to cinkne.
- 🏠 Dole je **Home**, **Chaty** a **Profil**.
- ⏱️ Každá objednávka má předem **10 minut**. Zaměstnanec to upraví **−10 s / +10 s** a dá **Start**. Jídlo dojede na **Výdej**.
- 💬 V chatu jsou rychlé zprávy na jedno klepnutí.

## 📌 Telefon jen pro restauraci

- Appka se při spuštění **připne**. Android se zeptá „Připnout aplikaci?“, dej **OK**.
- Pak nejde odejít, stáhnout horní lištu ani přepnout na jinou appku.
- Vypnout ji umí jen zaměstnanec: tajným gestem a heslem.
- 💡 Tip: v nastavení telefonu zapni *Připnutí aplikace* a *Před odepnutím požádat o PIN*. Pak appku nikdo jiný neodepne ani tlačítky telefonu.

**Telefony se nevidí?** Některé Wi-Fi pro hosty telefony mezi sebou blokují. Pak použij domácí Wi-Fi nebo hotspot z telefonu.

---

Vytvořeno v [Godotu](https://godotengine.org), písmo [Nunito](https://github.com/googlefonts/nunito) (SIL Open Font License).
Bez reklam a bez účtů. Nic neodchází mimo vaši Wi-Fi. Zdrojový kód je v soukromém repozitáři.
