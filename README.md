# Pasix-Pack

> ⚡ Rozbudowany modpack Fabric dla Minecraft 1.21.1 — optymalizacja, QOL i komfortowa rozgrywka

![Minecraft](https://img.shields.io/badge/Minecraft-1.21.1-brightgreen)
![Fabric](https://img.shields.io/badge/Loader-Fabric-orange)
![Mods](https://img.shields.io/badge/Mods-169-blue)
![License](https://img.shields.io/badge/License-GPL--3.0-blue)

## 📋 Spis treści

- [O modpacku](#-o-modpacku)
- [Filozofia](#-filozofia)
- [Lista modów](#-lista-modów)
- [Wymagania](#-wymagania)
- [Instalacja](#-instalacja)
- [Konfiguracja](#-konfiguracja)
- [Zrzuty ekranu](#-zrzuty-ekranu)
- [Licencja](#-licencja)
- [Autor](#-autor)

---

## 🎮 O modpacku

**Pasix-Pack** to kompleksowy modpack zawierający **169 modów** dla Minecraft 1.21.1, oparty na loaderze Fabric. Został zaprojektowany z myślą o komfortowej rozgrywce, zarówno dla singla, jak i trybów multiplayer.

### 📊 Statystyki modpacka

| Kategoria | Ilość modów |
|-----------|-------------|
| Optymalizacja & Performance | ~15 |
| Grafika & Shadery | ~12 |
| QOL (Quality of Life) | ~45 |
| Świat & Generacja | ~15 |
| Village & Trading | ~12 |
| Budowanie & Utility | ~25 |
| UI & HUD | ~20 |
| Biblioteki & Zależności | ~25 |

---

## 💡 Filozofia

Na podstawie zawartych modów można wywnioskować następujące priorytety:

### 1. 🔧 Optymalizacja (Performance First)
Stawiasz na **płynną rozgrywkę** z wysokim FPS:
- Sodium + Sodium Extra + Sodium Shadowy Path Blocks
- Lithium (fizyka/AI)
- FerriteCore (RAM)
- ImmediatelyFast
- BadOptimizations
- Concurrent Chunk Management Engine
- Dynamic FPS
- Clumps
- EntityCulling
- More Culling
- MixinTrace

### 2. 🌍 Ulepszone World Generation
Interesuje Cię **eksploracja i generacja świata**:
- **Voxy** + Voxy Extra + Voxy World Gen V2 — zaawansowana generacja biomy
- **Xaero WorldGen** — dodatkowa generacja
- **TerraBlender** + **Tectonic** — biome systemy
- **Iceberg** — ulepszone lodowce
- **BetterGrassify** + **Snow Under Trees** — estetyka natury
- **Superflat World No Slimes** — ulepszone superflat
- **Improved Village Placement** — lepsze lokalizacje wsi

### 3. 🏘️ Village & Trading Overhaul
Chcesz **lepsze wioski i handel**:
- **Infinite Trading** — nielimitowany handel
- **Trade Cycling** — przeskakiwanie ofert
- **Fast Trading** — szybki handel
- **VillagerProtection** — ochrona village
- **Visible Traders** — widoczni handlarze
- **Lootr** — per-player loot w strukturach

### 4. ⚡ Survival QOL
Ulepszenia **quality of life dla survivalu**:
- **Waystones** — szybka teleportacja
- **Mouse Tweaks** — lepsze zarządzanie myszą
- **Right Click Harvest** — zbieranie prawym przyciskiem
- **Tree Harvester** — automatyczny zbiór drzew
- **Ore Harvester** + **Ore Plus x4** — wydobycie rudy
- **Easy Anvils** + **Anvil Restoration** — ulepszone kowadła
- **Easy Shulker Boxes** — łatwe shulkery
- **Uncrafting Table** — rozbieranie przedmiotów
- **Terrastorage** — storage solutions
- **AppleSkin** — info o jedzeniu
- **Healing Campfire** — leczące ogniska
- **Held Item Info** — info o trzymanym przedmiocie

### 5. 🎨 Grafika & Kosmetyka
Dbasz o **wygląd i immersję**:
- **Iris** — shadery
- **3d-Skin-Layers** — 3D warstwy skóry
- **Cape Provider** + **Animatica** — peleryny i animacje
- **Entity Texture Features** + **Entity Model Features** — ulepszone entity
- **Continuity** — transparentne tekstury
- **OptiGUI** — custom GUI
- **Visuality** — wizualne efekty
- **Particle Rain** + **Cobweb** — cząsteczki
- **Skyboxify** — custom skyboxy
- **Sound Physics Remastered** — realistyczny dźwięk

### 6. 🗺️ Navigacja & Mapa
Chcesz **lepiej się orientować**:
- **Xaero's Minimap** — minimapa
- **Xaero's World Map** — mapa świata
- **XaeroZoomout** — zoom out
- **Explorer's Compass** + **Nature's Compass** — kompasy
- **Litematica** — builder mod (schematics)

### 7. 🔨 Budowanie & Utility
Lubisz **budować i używać narzędzi**:
- **Litematica** — schematics i builder
- **MaLiLib** — biblioteka dla Litematica
- **Smooth Swapping** — płynna zamiana
- **SmoothGui** — płynny interfejs
- **Zoomify** — zoom
- **Freecam** — free camera
- **Smooth Scroll** — płynne scrollowanie
- **Stack Refill** + **Stack Size Tweaks** — stosy
- **KleeSlabs** — half-bloki
- **Chiseled Bookshelf Visualizer** — bookshelfi
- **Visual Workbench** — wizualny crafting
- **TrashSlot** — slot na śmieci
- **Boat Item View** — widok przedmiotów w łodzi

### 8. 📊 HUD & Informacje
Chcesz **widzieć więcej informacji**:
- **BetterF3** — ulepszony F3
- **Jade** — najlepszy HUD dla informacji o blokach/encjach
- **Mod Menu** — menu modów
- **Better Statistics Screen** — statystyki
- **Better Advancements** + **Paginated Advancements** — advancementy
- **Pick Up Notifier** — powiadomienia o itemach
- **Durability Tooltip** — trwałość
- **EnchantmentDescriptions** — opisy enchantów
- **Searchables** — wyszukiwanie w GUI
- **Controlling** — kontrolki
- **EffectTimerPlus** — timery efektów
- **ThreatenGL** — ostrzeżenia OpenGL
- **ChatAnimation** — animacje czatu
- **More Chat History** — historia czatu
- **No Chat Reports** — wyłączenie raportów czatu

### 9. 🛠️ Developer & Debug
Przydatne narzędzia dla **rozwoju i debugowania**:
- **Debugify** — naprawa bugów
- **Not Enough Crashes** — lepsze crash reports
- **MixinTrace** — trace mixinów
- **Config Manager** + **Forge Config API Port** — zarządzanie config
- **In-Game Account Switcher** — switch konta
- **OfflineLAN** — tryb LAN offline
- **Fabrishot** — screenshoty
- **Skip backup screen** — pomijanie backupu
- **Startup Time** — czas startu
- **Main Menu Credits** — credits w menu

---

## 📦 Lista modów (169 modów)

### ⚙️ Rdzeń / Core

| Mod | Opis |
|-----|------|
| Fabric API | Oficjalne API Fabric |
| Fabric Language Kotlin | Wsparcie dla Kotlina |
| Architectury | Architektura API |
| GeckoLib 5 | Biblioteka animacji |
| Cloth Config v20 | GUI konfiguracji |
| YACL | YetAnotherConfigLib |
| Puzzles Lib | Biblioteka puzzli |
| Balm | Biblioteka API |
| CreativeCore | Biblioteka creative |
| Collective | Biblioteka kolektywna |
| Anvian's Lib | Biblioteka Anvian |
| CraterLib | Biblioteka Crater |
| JamLib | Biblioteka Jam |
| MCPitanLib | Biblioteka MCPitan |
| MossyLib | Biblioteka Mossy |
| Trinkets Canary | API dla Trinkets |
| oωo | Mała biblioteka |
| TCDCommons API | API TCDCommons |

### 🚀 Optymalizacja / Performance

| Mod | Opis |
|-----|------|
| Sodium | Główny optymalizator renderowania |
| Sodium Extra | Dodatkowe opcje Sodium |
| Sodium Extra Information | Info dla Sodium Extra |
| Sodium Shadowy Path Blocks | Shadowy path blocks |
| Lithium | Optymalizacja fizyki/AI |
| FerriteCore | Optymalizacja RAM |
| ImmediatelyFast | Szybkie operacje |
| BadOptimizations | Optymalizacje |
| Clumps | Grupowanie jednostek |
| Concurrent Chunk Management Engine | Zarządzanie chunkami |
| EntityCulling | Pomijanie encji poza widokiem |
| More Culling | Dodatkowe culling |
| Dynamic FPS | Dynamiczne FPS |
| More Culling | Więcej cullingu |
| MixinTrace | Debug Mixin |

### 🎨 Grafika & Shadery

| Mod | Opis |
|-----|------|
| Iris | Shadery dla Sodium |
| 3d-Skin-Layers | 3D warstwy skóry |
| Cape Provider | Dostawca peleryn |
| Animatica | Animacje modeli |
| Entity Texture Features | Funkcje tekstur entity |
| Entity Model Features | Funkcje modeli entity |
| Continuity | Lepsze transparenty |
| OptiGUI | Custom GUI |
| Visuality | Wizualne efekty |
| Particle Rain | Deszcz cząsteczek |
| Cobweb | Pajęczyny jako cząsteczki |
| Skyboxify | Custom skybox |
| Sound Physics Remastered | Realistyczny dźwięk |
| Litematica | Builder mod (wymaga MaLiLib) |
| MaLiLib | Biblioteka Litematica |

### 🌍 World Generation & Biomy

| Mod | Opis |
|-----|------|
| Voxy | Zaawansowana generacja |
| Voxy Extra | Dodatki Voxy |
| Voxy World Gen V2 | Generator świata Voxy |
| Xaero WorldGen | Dodatkowa generacja Xaero |
| TerraBlender | System biomy |
| Tectonic | Biomy tectonic |
| Iceberg | Ulepszone lodowce |
| BetterGrassify | Lepsza trawa |
| Snow Under Trees | Śnieg pod drzewami |
| vanilla-refresh-1.4.31 | Odświeżenie vanilla |

### 🏘️ Village & Trading

| Mod | Opis |
|-----|------|
| Infinite Trading | Nielimitowany handel |
| Trade Cycling | Przeskakiwanie ofert |
| Fast Trading | Szybki handel |
| VillagerProtection | Ochrona wsi |
| Visible Traders | Widoczni handlarze |
| Improved Village Placement | Lepsze lokalizacje wsi |
| Horseman | Konie z riderami |
| VillagerProtection | Ochrona |

### 📦 Storage & Items

| Mod | Opis |
|-----|------|
| Easy Shulker Boxes | Łatwe shulkery |
| Shulker Drops Two | 2x shulker drops |
| Nether Chested | Nether chest |
| Terrastorage | Storage solutions |
| TrashSlot | Slot na śmieci |
| Lootr | Per-player loot |
| Inventory Totem | Totem w ekwipunku |

### ⚡ Survival QOL

| Mod | Opis |
|-----|------|
| Waystones | Teleportacja przez waystone |
| Mouse Tweaks | Ulepszenia myszy |
| Right Click Harvest | Zbieranie PPM |
| Tree Harvester | Zbiór drzew |
| Ore Harvester | Wydobycie rudy |
| Ore Plus x4 | Więcej rudy |
| Easy Anvils | Łatwe kowadła |
| Anvil Restoration | Naprawa kowadeł |
| Uncrafting Table | Rozbieranie przedmiotów |
| AppleSkin | Info o jedzeniu |
| Healing Campfire | Leczące ogniska |
| Held Item Info | Info o przedmiocie |
| Animal Feeding Trough | Koryto dla zwierząt |
| Crops Love Rain | Rośliny kochają deszcz |
| Easy Magic | Łatwa magia |
| Starter Kit | Starter kit |
| Tax Free Levels | Darmowe poziomy XP |
| Elytra Trinket | Elytra jako trinket |
| Inventory Totem | Totem w ekwipunku |

### 🗺️ Navigacja & Mapa

| Mod | Opis |
|-----|------|
| Xaero's Minimap | Minimapa |
| Xaero's World Map | Mapa świata |
| XaeroZoomout | Zoom out |
| Explorer's Compass | Kompas explorera |
| Nature's Compass | Kompas natury |
| Jump Over Fences | Skakanie przez płoty |
| Freecam | Free camera |

### 📊 HUD & UI

| Mod | Opis |
|-----|------|
| BetterF3 | Lepszy F3 |
| Jade | Informacje o świecie |
| Mod Menu | Menu modów |
| Better Statistics Screen | Statystyki |
| Better Advancements | Advancementy |
| Paginated Advancements | Stronicowane advancementy |
| Pick Up Notifier | Powiadomienia |
| Durability Tooltip | Trwałość w tooltip |
| EnchantmentDescriptions | Opisy enchantów |
| Searchables | Wyszukiwanie |
| Controlling | Kontrolki |
| EffectTimerPlus | Timery efektów |
| SmoothGui | Płynny interfejs |
| Smooth Scroll | Płynne scrollowanie |
| ChatAnimation | Animacje czatu |
| More Chat History | Historia czatu |
| No Chat Reports | Wyłączone raporty |
| Better Mount HUD | HUD mount |
| ChatAnimation | Animacje |
| Inventory Totem | Totem |
| InvMove | Ruch w inventory |
| Smooth Swapping | Płynna zamiana |

### 🔨 Budowanie & Crafting

| Mod | Opis |
|-----|------|
| Litematica | Schematics & builder |
| MaLiLib | Biblioteka Litematica |
| Visual Workbench | Wizualny stół |
| KleeSlabs | Multi-height slabs |
| Chiseled Bookshelf Visualizer | Wizualizacja bookshelfi |
| Cut Through | Cięcie przez bloki |
| MasterCutter | Cięcie przedmiotów |
| Mineable Spawner | Wydobywanie spawnerów |
| RightClickDrag | Craftowanie drag |
| Cube's Without Borders | Cubes bez granic |
| Placeholder API | API dla placeholderów |
| Puzzle | Puzzle mod |
| Config Manager | Zarządzanie config |
| Forge Config API Port | Port API |

### 📝 Informacje & Ciekawostki

| Mod | Opis |
|-----|------|
| AttributeFix | Naprawa atrybutów |
| Axes Are Weapons | Topory jako bronie |
| Stack Refill | Uzupełnianie stosów |
| Stack Size Tweaks | Rozmiar stosów |
| NBT Autocomplete | Autouzupełnianie NBT |
| SuperFastMath | Szybka matma |
| Skip backup screen | Pomijanie backup |
| Startup Time | Czas startu |
| No Resource Pack Warnings | Bez ostrzeżeń RP |
| OfflineLAN | Tryb LAN offline |
| In-Game Account Switcher | Switch konta |
| Superflat World No Slimes | Superflat bez slimów |
| Projectiles Trajectory Prediction | Trajektoria pocisków |
| torch hit! | Nóż na torch |
| Visible Traders | Widoczni handlarze |
| ThreatenGL | Ostrzeżenia GL |
| Skip backup screen | Pomijanie |
| Startup Time | Czas |
| More Chat History | Historia |
| FastQuit | Szybkie wyjście |
| Fabrishot | Screenshots |
| ScalableLux | Skalowalne światło |

### 🛠️ Utility & Inne

| Mod | Opis |
|-----|------|
| Debugify | Naprawa bugów |
| Not Enough Crashes | Lepsze crash reports |
| Reese's Sodium Options | Opcje Sodium |
| Reind | Reind |
| Tectonic | Biomy |
| Visuality | Efekty wizualne |
| Visible Traders | Widoczni handlarze |
| Voxy | Generacja |
| Voxy Extra | Dodatki |
| Waystones | Teleportacja |
| XaeroZoomout | Zoom |
| Zoomify | Zoom |
| e4mc | e4mc |
| Simple RPC | Discord RPC |
| PrickleMC | PrickleMC |
| Too Many Paintings! | Za dużo obrazów |
| SuperMartijn642's Config Library | Config lib |

---

## 📥 Wymagania

### Minimalne
| Komponent | Wymaganie |
|-----------|-----------|
| Procesor | Intel Core i5 / AMD Ryzen 5 |
| RAM | 4 GB (6 GB zalecane) |
| GPU | Karta z OpenGL 3.2+ |
| Minecraft | 1.21.1 |
| Fabric | Najnowsza wersja |
| Java | 21 LTS |

### Zalecane
| Komponent | Wymaganie |
|-----------|-----------|
| Procesor | Intel Core i7 / AMD Ryzen 7 |
| RAM | 8 GB |
| GPU | GTX 1070 / RX 5700+ |
| Dysk | SSD |

---

## 🛠️ Instalacja

### Metoda 1: Przez Prism Launcher (zalecana)

1. Pobierz i zainstaluj [Prism Launcher](https://prismlauncher.org/)
2. Kliknij **"Add Instance"**
3. Wybierz **"Fabric"** jako loader
4. Wybierz wersję **1.21.1**
5. Kliknij **"OK"** i poczekaj na pierwsze uruchomienie
6. Przejdź do **"Edit Instance"** → **"Mods"**
7. Przeciągnij wszystkie pliki `.jar` z folderu `mods/` do okna

### Metoda 2: Przez MultiMC

1. Pobierz [MultiMC](https://multimc.org/)
2. Utwórz nową instancję → **Fabric** → **1.21.1**
3. Kliknij prawym → **"Edit Instance"** → **"Loader mods"**
4. Wklej pliki modów

### Metoda 3: Ręczna

1. Zainstaluj [Fabric Installer](https://fabricmc.net/use/installer/)
2. Uruchom installer, wybierz wersję **1.21.1**
3. Zainstaluj profil Fabric
4. Pobierz modpack
5. Umieść pliki `.jar` w folderze `mods`

---

## ⚙️ Konfiguracja

### Pierwsze uruchomienie — checklist

1. ✅ Uruchom Minecraft z Fabric
2. ✅ W **Mod Menu** sprawdź czy wszystkie mody się załadowały
3. ✅ Skonfiguruj **Sodium** w Video Settings
4. ✅ Włącz **Iris** jeśli chcesz shadery
5. ✅ Skonfiguruj **Jade** (domyślnie `F9`)
6. ✅ Skonfiguruj **Xaero's Minimap** i **World Map**
7. ✅ Skonfiguruj **Waystones** — zbinduj klawisz
8. ✅ Skonfiguruj **Litematica** dla schematics

### Konfiguracja Sodium (zalecane)
```
Render Distance: 12-16
Simulation Distance: 8-12
Particle Distance: 8
Quality: Fabulous (jeśli GPU pozwala)
Enable Clipping: ON
```

### Konfiguracja Jade
- Domyślny klawisz: `F9`
- Pokazuje: bloki, entity, enchanty, bossbary

### Konfiguracja Litematica
- Domyślny klawisz schematics: `Alt + S`
- Tryb placement: `Middle Click`

### Konfiguracja shaderów (opcjonalne)
- **Iris** aktywuje się automatycznie
- Folder shaderów: `.minecraft/shaderpacks`
- Zalecane: Complementary Reimagined, BSL, Sildur's

---

## 📸 Zrzuty ekranu

> *Dodaj screenshoty swojego modpacka do folderu `/screenshots`*

---

## 📄 Licencja

Ten projekt jest objęty licencją **GNU General Public License v3.0**.

> Zobacz [LICENSE](LICENSE) po szczegóły.

---

## 👤 Autor

**Pasix-Pack**
- GitHub: [@Pasix](https://github.com/Pasix)
- Email: lachaczm@sebakojot2115@gmail.com

---

## 🙏 Podziękowania

- [Fabric MC](https://fabricmc.net/) — niesamowity loader
- [Modrinth](https://modrinth.com/) — hosting modów i API
- [CaffeineMC](https://github.com/CaffeineMC/) — Sodium, Lithium, Indium
- [ roughlyenoughitems.org](https://roughlyenoughitems.org/) — JEI
- [Xaero](https://xiaeroe.github.io/) — minimapy i generacja
- [Frostbyte](https://modrinth.com/user/frostbyte) — Voxy
- Wszystkim autorom modów 💜

---

## 📌 Wskazówki

### 🎮 Skróty klawiszowe
| Klawisz | Funkcja |
|---------|---------|
| `F9` | Jade (informacje o bloku) |
| `Alt + S` | Litematica schematics |
| `Middle Click` | Litematica placement |
| `Z` / `Y` | Zoom (Zoomify) |
| `F3 + F` | Zmiana render distance |
| `Ctrl + Q` | Mouse Tweaks (wyrzucanie) |

### 🐛 Rozwiązywanie problemów
1. **Gra się nie uruchamia** — sprawdź czy masz Java 21
2. **Brak modów** — upewnij się że folder `mods` jest poprawny
3. **Konflikty** — sprawdź logi w `.minecraft/logs/`
4. **Nie ma shaderów** — włącz Iris w Sodium settings

---

*Made with ❤️ for the Minecraft community*
*169 modów • Fabric 1.21.1 • v1.0.0*