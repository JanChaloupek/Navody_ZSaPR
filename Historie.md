# Historie změn návodů pro studenty

Tento dokument popisuje, jak se návody kurzu *Základy stavby a programování robotů* (ZSaPR) vyvíjely od prvního běhu kurzu po dnešek. Je určený lektorům a správcům návodů, ale i studentům, kteří narazí na starší verzi návodu a chtějí vědět, co se od té doby změnilo.

Zdroje:

- PDF návody z let 2025 (běh 2 a běh 3). Nejsou součástí repozitáře, jsou ke stažení v [adresáři na OneDrive](https://1drv.ms/f/c/c957b235b7cc93a4/IgCkk8y3NbJXIIDJAhMFAAAAAf2g51bWuw-674OoRuOrwy0?e=I4STaM) (seznam v [kapitole 6](#6-seznam-pdf-návodů)).
- Git historie tohoto repozitáře ve všech větvích (43 commitů, 2025-12-15 – 2026-11-28).

Návody úzce souvisejí se šablonou projektu [vsc_init_circuitPythonProject](https://github.com/JanChaloupek/vsc_init_circuitPythonProject). Její historie je v [docs/Historie.md](https://github.com/JanChaloupek/vsc_init_circuitPythonProject/blob/develop/docs/Historie.md). U každé verze návodů je uvedeno, ke které verzi šablony patří.

---

## 1. Číslování verzí

Čísla verzí jsou **navržená zpětně** (2026-11-29). Rozdělení na řady odpovídá šabloně projektu:

| Řada | Období | Forma návodů | Šablona |
|---|---|---|---|
| **0** | běh 1 | žádné vlastní návody | – |
| **1.x** | běh 2 a běh 3 | PDF s „Verze: RRRR-MM-DD“ v záhlaví, nová minor verze = nové vydání PDF | 1.x (`copy.ps1`) |
| **2.x** | po běhu 3 | Markdown v tomto repozitáři (větev `develop`) | 1.7 – 2.x (`deska.py`) |

V gitu jsou tagem označené jen verze, které v gitu skutečně jsou: `v1.4` (první commit, větev `main`) a `v2.0` … `v2.6`. Ostatní verze 1.x existují jen jako PDF mimo repozitář.

## 2. Přehled

| Verze | Datum | Běh kurzu | Kde | V kostce | Šablona |
|---|---|---|---|---|---|
| 0 | 2024-08 – 2024-10 | **běh 1** | – | micro:bit, editor Mu, bez vlastních návodů | – |
| 1.0 | 2025-02-23 | před během 2 | PDF | první návod „Instalace a nastavení VS Code pro použití s pico:ed“ | 1.0 |
| 1.1 | 2025-02-24 | před během 2 | PDF | pracovní adresář, šablona ke stažení, klonování repozitáře kurzu, REPL | 1.0 |
| 1.2 | 2025-02-25 | **běh 2** | PDF | rozdělení na návody 1, 2, 3 | 1.0 |
| 1.3 | 2025-03-11 | běh 2 | PDF | návod 2: `.gitignore`, jak funguje `copy.ps1`, oprava konfigurace | 1.0.1 – 1.2 |
| 1.4 | 2025-12-01 | před během 3 | PDF, git `24a73d5` (větev **`main`**) | nová rozšíření (PlantUML, Output Colorizer), první verze v Markdownu | 1.3 |
| 1.5 | 2025-12-16 | **běh 3** | PDF | nejdřív pracovní adresář, `extensions.json`, CircuitPython v2 Cursor AI, `extraPaths` | 1.3 |
| 2.0 | 2026-11-22 | po běhu 3 | `2bf5e2c` – `99f4393` | kompletní nové návody v Markdownu: README, kapitoly 1–4, tipy, ovládání motorů | 1.7 |
| 2.1 | 2026-11-24 | po běhu 3 | `64afae7`, `be83aee` | fotodokumentace, univerzální `setup.bat`, simulace `_fake`, MicroPython | 1.8 |
| 2.2 | 2026-11-25 | po běhu 3 | `871b2ac` – `076cb29` | nová kapitola 5: montáž a zapojení JoyCaru | – |
| 2.3 | 2026-11-26 | po běhu 3 | `068c8dd` – `fdac43e` | návody podle `deska.py`: setup s `.venv`, panel, simulace a testy na PC, `select` | 2.0 – 2.3 |
| 2.4 | 2026-11-27 | po běhu 3 | `ed7e07f` – `7d39704` | `python-minifier`, specifika micro:bitu, odkazy na manuály JoyCaru | 2.6 |
| 2.5 | 2026-11-28 | po běhu 3 | `1907722` – `b30b669` | pravidla nahrávání `upload.toml`, `lib_cpy/`, `lib_mpy/`, historie změn | 2.7 – 2.9 |
| 2.6 | 2026-11-30 | po běhu 3 | od `2707204` (větev **`develop`**) | graf hodnot, monitor a ukládání do `data/`, opravy kapitoly 7 (mapy, displej, kostka) | 2.10 – 2.11 |

---

## 3. Verze 0 – běh 1 (2024-08-01 – 2024-10-29)

- Platforma **BBC micro:bit**, editor **Mu**. Vlastní návody pro tento běh nevznikly.
- Ze zkušeností z tohoto běhu vzniklo pro běh 2 prostředí ve VS Code s deskou **Pico:ed**, která je od běhu 2 hlavní platformou kurzu. Spolu s ním vznikly i první návody.

## 4. Řada 1.x – PDF návody (běh 2 a běh 3)

### 1.0 – 2025-02-23

Jediný návod **„Instalace a nastavení Visual Studio Code pro použití s pico:ed“** (PDF, druhá verze téhož dne):

- Instalace VS Code.
- Rozšíření: Python, CircuitPython v2 (wmerkens), MagicPython, IntelliCode Completion, Run on Save. Navíc doporučené GitLens a GitHub Pull Requests and Issues.
- Výběr desky. V první verzi přes *Python: Select Interpreter*, ve druhé verzi ten den už přes odkaz *Choose a board* → *ELECFREAKS: Pico:ed*.
- Automatické nahrávání: ruční vložení konfigurace Run on Save do `settings.json`, která volá `.vscode\copy.ps1`.
- Šablona se stahovala jako ZIP z větve `vsc_init_circuitPythonProject` repozitáře `Global-Classes-CZE/robot-programming2`. Obsahovala složky `.vscode`, `lib` a `lib_vsc_only`.
- Přihlášení ke GitHubu přímo ve VS Code (*GitHub: Sign In*).
- Druhá verze toho dne přidala kapitolu **Nastavení REPLu**: ikona zástrčky, `Ctrl+C` / `Ctrl+D`, co dělat, když se nic neděje.

### 1.1 – 2025-02-24

PDF 2025-02-24, PDF 2025-02-25. Druhé PDF má v záhlaví stále verzi 2025-02-24 a liší se jen drobnými formulacemi a odkazem na konfiguraci na OneDrive.

- Postup je rozdělený do očíslovaných kroků:
  1. pracovní adresář (např. `joyCarProjekt`);
  2. klonování repozitáře kurzu;
  3. výběr desky;
  4. automatické nahrávání;
  5. REPL.
- Šablona se poprvé stahuje z vlastního repozitáře [`JanChaloupek/vsc_init_circuitPythonProject`](https://github.com/JanChaloupek/vsc_init_circuitPythonProject) včetně `.gitignore`.
- Klonování repozitáře kurzu `Global-Classes-CZE/robot-programming2` přes GitHub Desktop (případně Sourcetree nebo VS Code).
- Delší popis GitLens (stačí edice Community) a GitHub Pull Requests. IntelliCode Completion je přejmenované na IntelliCode.
- Konfigurace Run on Save je ke stažení na OneDrive ([`settings_json.txt`](https://1drv.ms/t/s!AqSTzLc1slfJlKVh0B3EIe8knkWjQg?e=yEqB4S)), takže ji není nutné opisovat z PDF. Stejný odkaz uvádějí i pozdější verze návodu 2 (1.2 až 1.5).

### 1.2 – 2025-02-25: tři samostatné návody

1. **Instalace a nastavení Visual Studio Code** (PDF 2025-02-25):
   - instalace a rozšíření, nově i *micro:bit Python* (MAKinteract);
   - vytvoření pracovního adresáře a stažení šablony.
2. **Nastavení Visual Studio Code pro použití s Pico:ed** (PDF 2025-02-26):
   - úprava `python.analysis.extraPaths` v `.vscode\settings.json`. Šablona obsahovala absolutní cesty z lektorova počítače a každý si je musel přepsat na své;
   - výběr desky, Run on Save a REPL.
3. **Práce s GitHubem** (PDF 2025-02-25): rozpracovaná kostra (TODO). Hotový byl jen postup klonování repozitáře kurzu.

### 1.3 – 2025-03-01 a 2025-03-11 (návod 2)

PDF 2025-03-01, PDF 2025-03-11

- K čemu je `.gitignore`. Soubor teď ignoruje i sám sebe, aby se do odevzdaných úkolů nedostal seznam toho, co se odevzdávat nemá.
- Jak funguje automatické nahrávání ve Windows: Run on Save předá `copy.ps1` tři parametry. Skript zkontroluje výjimky, najde disk `CIRCUITPY`, založí chybějící složky a soubor zkopíruje. Při potížích je výpis v okně *Output* (filtr *Run On Save*).
- 2025-03-11: oprava konfigurace Run on Save (navíc uvozovka v `"cmd"`).

*Běh 2 skončil 2025-05-22.*

### 1.4 – 2025-12-01 (návod 1), větev `main`

PDF 2025-12-01. Commit `24a73d5` (2025-12-15) přepsal tuto verzi do Markdownu jako `1.md` a je to první commit repozitáře (větev `main`).

- Odebrané rozšíření *micro:bit Python*, přidané **PlantUML** (UML diagramy tříd).
- Nový seznam doporučených rozšíření: **Output Colorizer**, GitHub Pull Requests, GitLens.
- Obrázek `v1.4_2025-12-01_obrazek extraPaths.png`: v `extraPaths` musí být `./lib` a `./lib_vsc_only`. Rozšíření CircuitPython tam dopisuje vlastní absolutní cesty.

### 1.5 – 2025-12-15 a 2025-12-16 (běh 3 od 2025-12-02)

Návod 1 (PDF 2025-12-15, PDF 2025-12-16):

- Nové pořadí kroků: pracovní adresář a šablona, pak **File → Open Folder**, pak teprve rozšíření.
- VS Code nabídne doporučená rozšíření ze souboru `.vscode/extensions.json` v šabloně. Ruční instalace zůstává jako záložní postup.
- Rozšíření pro CircuitPython vyměněné za **CircuitPython v2 Cursor AI** (wmerkens).
- Jazyková korektura. Ve verzi 12-16 je odkaz na ZIP šablony vypsaný celý.

Návod 2 (PDF 2025-12-16):

- Výběr desky až po vytvoření `code.py`, které aktivuje rozšíření CircuitPython.
- `extraPaths` už neobsahují lektorovy cesty. Po výběru desky je ale rozšíření přepíše, a proto je potřeba do nich vrátit `./lib` a `./lib_vsc_only`.
- Odstavec o `.gitignore` vypuštěn. Korektura (VS Code místo VSC, skript místo script).

Tato verze PDF je stále v adresáři *JoyCar/Návody* na OneDrive. Návod 3 tam zůstal ve verzi 2025-02-25.

*Běh 3 skončil 2026-02-24.*

## 5. Řada 2.x – návody v Markdownu (po běhu 3, větev `develop`)

### 2.0 – 2026-11-22: nové návody

- **Kompletní přepis** do Markdownu se složkou `images/`. Struktura:
  - README s rozcestníkem;
  - kapitola 1: instalace VS Code;
  - kapitola 2: Pico:ed a CircuitPython;
  - kapitola 3: micro:bit a Mu Editor;
  - kapitola 4: práce s Gitem a Pull Requesty.
- „Semestr“ přejmenován na „kurz“. V README přibyl seznam vybavení.
- Kapitola **tipy, vybavení a mapy**:
  - šířka čáry 15 mm;
  - HW úpravy JoyCaru (kostka pro 6 senzorů čáry, piny EOUT expandéru, držák baterie, 3D tištěné servo, I²C LCD);
  - motory s kovovou osou a enkodérem, náhrada H-můstku (PCA9685, L298N).
- Kapitola **ovládání motorů JoyCaru**: budič PCA9633, kanály, původní tabulka Joy-IT (adresa 0x70). Kapitola 3 popisuje i MicroPython ve VS Code.
- Odkazy vedou na repozitář kurzu **`robot-programming3`**.
- README: popis JoyCaru a jeho role v kurzu, P a PID regulace, odstraněny neexistující světelné senzory.
- Pull Requesty se jmenují `<Jméno> <Příjmení> <duXX>`. Sjednocení identit na Discordu, v Classroomu a na Zoomu.
- Soubory kapitol nesou čísla (`1-instalace-vscode.md` …).
- Rozšíření **CodeSnap** (`codesnap-plus-fix`) a snímky kódu v Pull Requestech.

### 2.1 – 2026-11-24

- Fotodokumentace HW úprav, zmenšené obrázky, revize popisků.
- Návody podle šablony 1.8:
  - jeden univerzální `setup.bat`;
  - Run on Save nastavený automaticky;
  - simulace s falešným hardwarem (`_fake`);
  - MicroPython.

### 2.2 – 2026-11-25: montáž JoyCaru

- Nová **kapitola 5: Mechanická montáž a zapojení robota JoyCar**. Ovládání motorů je nově kapitola 6, tipy kapitola 7.
- Zapojení kabelů snímačů rychlosti, přesné barvy vodičů (třížilové, čtyřžilové, servo). Ultrazvuk se povinně montuje na servo.
- Deska **Rev 1.3** s piny EOUT0, EOUT1, EOUT7: diagram IO expandéru a fotografie lišty. Opraveno označení expandéru na PCF8574.
- Senzory čáry se montují přímo bez sloupků.
- Postup sladěný s českým návodem. Nově kalibrace a kontrola senzorů (LED a trimry).

### 2.3 – 2026-11-26: návody podle `deska.py`

- Kapitola 1: `setup.bat` / `setup.sh` s tabulkou kroků 1–8 a ruční postup pro případ, že skript selže (Python, `.venv`, panel z `.vsix`, rozšíření přes `@recommended`). Vyřazen MagicPython.
- Kapitola 2: Run on Save = `cpy save`, tlačítka panelu.
- **Simulace a testy na PC** (`cpy sim`, `cpy test`, složka `pc/`, blok panelu „Na PC bez desky“) a odkaz na metodiku [testování embedded kódu](https://github.com/JanChaloupek/pomucky/blob/main/testovani-embedded-kodu.md).
- Kapitola 3: tlačítka MicroPythonu, `mpy sim`, `mpy test`. `setup.sh` nabídne instalaci Pythonu.
- Výběr aktivní desky v panelu a příkazem `mpy select` / `cpy select`.

### 2.4 – 2026-11-27

- `python-minifier` v instalaci, specifika micro:bitu (plochý souborový systém, zmenšování souborů).
- Kapitola 5: odkaz na stránku manuálů výrobce Joy-IT. Český návod není od výrobce, je jen v materiálech kurzu.

### 2.5 – 2026-11-28

- Nahrávání podle `.vscode/upload.toml` místo `.ignoreCopy`.
- Knihovny `lib/`, `lib_cpy/`, `lib_mpy/` (`picoed_v2_lib` v `lib_mpy/`). Micro:bit nedostává knihovny ze složek.
- Zamčený disk `CIRCUITPY`: nejdřív restart desky (sám, nebo `.\cpy reset --hard`), teprve pak odpojit napájení.
- Kapitola 2: opravený popisek obrázku. Vlevo správné `code.py`, vpravo špatné `code` bez přípony.
- Tento dokument s historií změn.

### 2.6 – 2026-11-30 (větev `develop`)

- Kapitola 2: nová část **Jen sledování výstupů a graf hodnot** – `cpy monitor`, `cpy plot`, ukládání do `data/` (měření grafu `.csv`, záznam monitoru `.txt`), `plot --file`, `cpy excel` (šablona 2.10 – 2.11). Kapitola 3: totéž pro MicroPython (`mpy monitor`, `mpy plot`, `mpy excel`).
- Kapitola 7, mapy A1:
  - správný počet křižovatek: síť 4×5 čar (3×4 pole) má 20 křižovatek, `maps2.pdf` 25 a 20;
  - předlohy vznikly až pro 2. běh, v 1. běhu si každý dělal mapu sám;
  - fotka přejmenovaná na `mapa-a1-ovaly-a-krizovatky.jpg` (listy A1 položené na vlastní mapě z 1. běhu).
- Kapitola 7: LED matice Pico:ed má 17×7 bodů (5×5 má micro:bit).
- Kapitola 7: prodloužená kostka popsaná jen v 3.2 (zrušená duplicitní 3.6), fotky konektorů senzorů přesunuté do 3.1 s opravenými popisky.
- Odkazy na PDF návody a konfiguraci Run on Save na OneDrive (kapitola 6 tohoto dokumentu).

---

## 6. Seznam PDF návodů

PDF návody nejsou součástí repozitáře. Jsou ke stažení v **[adresáři Návody na OneDrive](https://1drv.ms/f/c/c957b235b7cc93a4/IgCkk8y3NbJXIIDJAhMFAAAAAf2g51bWuw-674OoRuOrwy0?e=I4STaM)**: všechny soubory jsou v jednom adresáři a jméno začíná verzí a datem, takže se řadí chronologicky. Číslo za datem je číslo návodu (1, 2, 3); verze 1.0 a 1.1 byly jediný společný návod.

| Verze | Soubor |
|---|---|
| 1.0 | `v1.0_2025-02-23a_Instalace a nastaveni VS Code pro Pico-ed.pdf` |
| 1.0 | `v1.0_2025-02-23b_Instalace a nastaveni VS Code pro Pico-ed.pdf` |
| 1.1 | `v1.1_2025-02-24_Instalace a nastaveni VS Code pro Pico-ed.pdf` |
| 1.1 | `v1.1_2025-02-25_Instalace a nastaveni VS Code pro Pico-ed.pdf` |
| 1.2 | `v1.2_2025-02-25_1_Instalace a nastaveni VS Code.pdf` |
| 1.2 | `v1.2_2025-02-25_3_Prace s GitHubem.pdf` |
| 1.2 | `v1.2_2025-02-26_2_Nastaveni VS Code pro Pico-ed.pdf` |
| 1.3 | `v1.3_2025-03-01_2_Nastaveni VS Code pro Pico-ed.pdf` |
| 1.3 | `v1.3_2025-03-11_2_Nastaveni VS Code pro Pico-ed.pdf` |
| 1.4 | `v1.4_2025-12-01_1_Instalace a nastaveni VS Code.pdf` |
| 1.4 | `v1.4_2025-12-01_obrazek extraPaths.png` |
| 1.5 | `v1.5_2025-12-15_1_Instalace a nastaveni VS Code.pdf` |
| 1.5 | `v1.5_2025-12-16_1_Instalace a nastaveni VS Code.pdf` |
| 1.5 | `v1.5_2025-12-16_2_Nastaveni VS Code pro Pico-ed.pdf` |

Soubor `PRECTI-ME.txt` v adresáři upozorňuje, že jde o neaktuální verze, a odkazuje na tento repozitář.

Konfigurace Run on Save, na kterou PDF verze 1.1 až 1.5 odkazují, není v adresáři *Návody*. Je to samostatný soubor [`settings_json.txt`](https://1drv.ms/t/s!AqSTzLc1slfJlKVh0B3EIe8knkWjQg?e=yEqB4S) v nadřazeném adresáři *JoyCar*. Naposledy byl změněný 2025-03-11, ve stejný den jako oprava uvozovky ve verzi 1.3.
