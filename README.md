# 🍳 Restaurace – stažení appky (Android)

Appka pro restauraci se dvěma telefony: jeden má **host** (zákazník), druhý **kuchyně** (zaměstnanec).
Host si v menu objedná a kuchyni zazvoní oznámení. Kuchyně nastaví, za jak dlouho bude jídlo hotové.
Odpočet pak běží na obou telefonech a na telefonu hosta mezitím vaří pět 3D maskotů-kuchařů.

![Maskoti](docs/maskoti.png)

| Výběr telefonu | Menu | Vaření | Hotovo |
|---|---|---|---|
| ![](docs/1-vyber.png) | ![](docs/2-menu.png) | ![](docs/3-vareni.png) | ![](docs/4-hotovo.png) |

## ⬇️ Stažení

**[Stáhnout nejnovější APK](https://github.com/ItzStepix/restaurace-apk/releases/latest)** (Android 7.0 a novější)

1. Na telefonu stáhni `restaurace.apk`.
2. Otevři ho. Když se Android zeptá, povol *Instalace neznámých aplikací* pro prohlížeč nebo správce souborů.
3. Udělej to na obou telefonech.

## Jak to používat

1. Oba telefony připoj na **stejnou Wi-Fi**.
2. Na jednom telefonu vyber **KUCHYNĚ**, na druhém **HOST**. Appka si to zapamatuje.
3. Host se ke kuchyni připojí sám (nahoře svítí zelená tečka *spojeno*).
4. Host klikne na **Objednat**, kuchyni zazvoní a zavibruje telefon.
5. Kuchyně vybere čas (1–15 minut). Až doběhne, host uvidí **Hotovo!** a kuchyně klikne **Odneseno**.

**Nepřipojí se to?** Kuchyně ukazuje svoji adresu (třeba `192.168.1.5`). Napiš ji na telefonu hosta a klikni *Připojit*.
Některé Wi-Fi pro hosty telefony mezi sebou blokují. Pak použij domácí Wi-Fi nebo hotspot z telefonu.

## Maskoti

**Rajče** (šéfkuchař, míchá) · **Sluníčko** (rozbíjí vajíčka) · **Okurka** (solí) · **Borůvka** (hlídá stopky) · **Švestka** (nosí talíř)

---

Vytvořeno v [Godotu](https://godotengine.org). Bez reklam a bez účtů. Nic neodchází mimo vaši Wi-Fi.
Zdrojový kód je v soukromém repozitáři.
