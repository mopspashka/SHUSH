<div align="center">

<img src="assets/ui/icon.png" alt="SHUSH Icon" width="92" height="92" />

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-dark.svg" alt="SHUSH banner">
</picture>

# SHUSH — Ultimate Stealth

[English](#en) · [Русский](#ru)

</div>

---
<a id="en"></a>
A 2D top-down stealth heist game built with Python and Pygame, paired with an integrated JSON level editor. Sneak past patrol cones, surveillance cameras, and pulsing lasers, manage stamina and loot weight, pickpocket keycards, and extract before SWAT arrives.

### Screenshots

| Level 1 | Level 2 |
| :---: | :---: |
| ![SHUSH Level 1](assets/screenshots/level-1.jpg) | ![SHUSH Level 2](assets/screenshots/level-2.jpg) |

| Custom level | Hiding in cover |
| :---: | :---: |
| ![SHUSH Custom level](assets/screenshots/custom-level.jpg) | ![SHUSH Hiding in cover](assets/screenshots/hiding.jpg) |

### Gameplay Systems

- **10 handcrafted levels + custom slot**: `level_1.json`–`level_10.json` and `level_custom.json`, selectable from the main menu or via number shortcuts (`1–9`, `0`).
- **Noise, stamina & carry weight**:
  - Sneaking (`Left Ctrl`) makes zero noise and regenerates stamina.
  - Walking emits sound circles (`r = 140`); sprinting (`Left Shift`) drains stamina and doubles sound reach (`r = 260`).
  - Stolen items add weight (vases `15 kg / $1,000`, paintings `35 kg / $5,000`, cap `100 kg`), slowing movement and increasing stamina drain.
- **Stealth gadgets & security**:
  - **Hiding props**: tables, bushes, sofas, and chairs conceal the player (semi-transparent state) from guards, rotating cameras (`SecurityCamera`), and active lasers.
  - **Keycards & doors**: sneak up behind `normal_keycard` guards (`E`) to steal their keycard and unlock restricted doors.
  - **45-second `PANIC` timer**: raising an alarm starts a 45-second countdown; if you haven't escaped back to the entrance with loot by `0`, 4 `SWAT` units spawn at the exit.
  - **Guard types**: `normal`, `normal_keycard`, `fast`, `taser` (fires slowing taser projectiles), `random`, and `swat`.

### Controls

| Context | Input | Action |
| :--- | :--- | :--- |
| **Main Menu** | `1–9`, `0` / `P` | Launch level 1–10 / Launch Level Editor |
| **Gameplay** | `WASD` / Arrows | Move |
| **Gameplay** | `Left Ctrl` / `Left Shift` | Sneak (silent) / Sprint |
| **Gameplay** | `E` | Pickpocket keycard from behind, toggle door, grab loot |
| **Window** | `F11` / `Esc` | Toggle fullscreen (`1760×960` logical) / Back to menu |
| **Level Editor** | `M` / `Q` / `E` / `R` | Cycle 6 modes / Select asset / Rotate `90°` |
| **Level Editor** | `LMB` / `RMB` / `MMB` | Place / Erase / Pan (wheel zooms) |
| **Level Editor** | `Shift+LMB` / `Alt` / `K` | Box fill or keycard door / `8px` snap / Toggle guard keycard |
| **Level Editor** | `Ctrl+1..0`, `Ctrl+E`, `Ctrl+S` | Load `level_1..10` or `level_custom` / Save JSON |

### Setup & Launch

Requires **Python 3** and `pygame-ce` (recommended for Python 3.13–3.15+) or `pygame`.

```bash
git clone https://github.com/mopspashka/SHUSH.git
cd SHUSH
python -m venv .venv
```

- **Windows (PowerShell)**:
  ```powershell
  .\.venv\Scripts\Activate.ps1
  pip install -r requirements.txt
  python main.py
  ```
- **Linux / macOS**:
  ```bash
  source .venv/bin/activate
  pip install -r requirements.txt
  python main.py
  ```

Launch the standalone Level Editor (`src/editor.py`) directly:

```bash
python src/editor.py
```

---
<a id="ru"></a>
2D стелс-экшен с видом сверху на Python и Pygame со встроенным редактором карт. Обходите конусы зрения охраны, камеры и импульсные лазеры, контролируйте шум, выносливость и вес добычи, крадите ключ-карты и успейте уйти до прибытия спецназа.

### Скриншоты

| Уровень 1 | Уровень 2 |
| :---: | :---: |
| ![SHUSH Уровень 1](assets/screenshots/level-1.jpg) | ![SHUSH Уровень 2](assets/screenshots/level-2.jpg) |

| Собственный уровень | Персонаж прячется в укрытии |
| :---: | :---: |
| ![SHUSH Собственный уровень](assets/screenshots/custom-level.jpg) | ![SHUSH Персонаж прячется](assets/screenshots/hiding.jpg) |

### Игровые механики

- **10 готовых уровней + свой слот**: `level_1.json`–`level_10.json` и `level_custom.json`, запуск из меню или клавишами `1–9`, `0`.
- **Шум, выносливость и вес добычи**:
  - Тихий шаг (`Left Ctrl`) не создаёт шума и восстанавливает выносливость.
  - Ходьба даёт звуковую волну (`r = 140`), бег (`Left Shift`) тратит выносливость и увеличивает радиус шума (`r = 260`).
  - Добыча весит (вазы `15 кг / $1,000`, картины `35 кг / $5,000`, лимит `100 кг`), снижает скорость и ускоряет усталость.
- **Укрытия и системы безопасности**:
  - **Укрытия**: за столами, кустами и диванами персонаж становится полупрозрачным и не обнаруживается охраной, камерами и лазерами.
  - **Ключ-карты и двери**: подкрадитесь со спины к охраннику с картой (`normal_keycard`) и нажмите `E`, чтобы стащить пропуск для закрытых дверей.
  - **Таймер паники (`45 сек`)**: при обнаружении запускается обратный отсчёт; если не вернуться к точке входа с добычей до нуля, на входе появятся 4 бойца `SWAT`.
  - **Типы охраны**: `normal`, `normal_keycard`, `fast`, `taser` (стреляет замедляющими зарядами), `random` и `swat`.

### Управление

| Где | Клавиша / Мышь | Действие |
| :--- | :--- | :--- |
| **Меню** | `1–9`, `0` / `P` | Быстрый запуск уровня 1–10 / Открыть редактор уровней |
| **Игра** | `WASD` / Стрелки | Передвижение |
| **Игра** | `Left Ctrl` / `Left Shift` | Красться (без шума) / Бежать |
| **Игра** | `E` | Украсть ключ-карту со спины, открыть/закрыть дверь, взять лут |
| **Окно** | `F11` / `Esc` | Полный экран (`1760×960`) / Выход в меню |
| **Редактор** | `M` / `Q` / `E` / `R` | Сменить режим / Выбрать объект / Поворот `90°` |
| **Редактор** | `ЛКМ` / `ПКМ` / `СКМ` | Поставить / Удалить / Двигать камеру (колёсико — зум) |
| **Редактор** | `Shift+ЛКМ` / `Alt` / `K` | Заливка или дверь с картой / Сетка `8px` / Ключ-карта охране |
| **Редактор** | `Ctrl+1..0`, `Ctrl+E`, `Ctrl+S` | Загрузить `level_1..10` или `level_custom` / Сохранить JSON |

### Установка и запуск

Требуются **Python 3** и библиотека `pygame-ce` (актуальна для Python 3.13–3.15+) или `pygame`.

```bash
git clone https://github.com/mopspashka/SHUSH.git
cd SHUSH
python -m venv .venv
```

- **Windows (PowerShell)**:
  ```powershell
  .\.venv\Scripts\Activate.ps1
  pip install -r requirements.txt
  python main.py
  ```
- **Linux / macOS**:
  ```bash
  source .venv/bin/activate
  pip install -r requirements.txt
  python main.py
  ```

Отдельный запуск редактора уровней (`src/editor.py`):

```bash
python src/editor.py
```
