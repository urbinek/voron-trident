# Profil ABS dla Orca Slicer — Voron Trident 300 (A4T / Orbiter 2.5 / 0.4 mm)

Wartości wyprowadzone z pomiarów WobbleScope z 2026-12-22 (`_wobblescope_results/`) i z
aktualnego `printer.cfg`. Wszystko poniżej zakłada **warstwę 0.2 mm** i **dyszę 0.4 mm**.

## Z czego wynikają te liczby

| Źródło | Wartość | Konsekwencja dla slicera |
|---|---|---|
| `[printer] max_accel` | 5700 | żadne przyspieszenie w Orca nie ma sensu powyżej 5700 — Klipper i tak utnie |
| Rezonans Y | 42.7 Hz, MZV 45 Hz, tłumienie 0.106 | to Y ogranicza przyspieszenie; X zniósłby ~10700, ale Klipper ma jeden limit |
| Rezonans X | 57.9 Hz, MZV 60 Hz, tłumienie 0.160 | oś X jest sztywniejsza i lepiej wytłumiona |
| `square_corner_velocity` | 9.0 | narożnik 90° przejeżdżany z 9 mm/s; skok prędkości na rogu nie jest filtrowany przez input shaper |
| Test drgań (12 kątów × 175 prędkości) | patrz niżej | wybór prędkości w „cichych" pasmach |
| Orbiter 2.5, `max_extrude_only_velocity: 120` | ~288 mm³/s | nie ogranicza niczego, limitem jest hotend |

### Pasma prędkości zmierzone jako głośne i ciche

Po odjęciu trendu (drgania rosną z prędkością same z siebie) lokalne maksima wypadają przy:

| Prędkość | Nadwyżka nad tłem | Dominująca częstotliwość | Interpretacja |
|---|---|---|---|
| 14, 16, 28 mm/s | ×2.5–2.7 | 120–195 Hz | VFA silników, słychać jako brzęczenie |
| 76–80 mm/s | ×1.5–2.1 | **42.5 Hz** | zbieżność z rezonansem gantry Y |
| 104–112 mm/s | ×1.2–1.3 | 118–190 Hz | — |
| 150–166 mm/s | — (wysokie bezwzględnie) | 57–64 Hz | okolice rezonansu X |
| 208–216 mm/s | — (szczyt 58.7) | 65–70 Hz | — |

Ciche pasma (minima bezwzględne w swoim zakresie): **84–88**, **124–128**, **142–148**,
**236–246 mm/s**. Powyżej ~300 mm/s drgania rosną stromo i przebieg testowy kończył się na 350,
więc dla ruchów drukujących nie ma po co wychodzić powyżej 300.

**Najważniejszy wniosek praktyczny: 78 mm/s to jedna z najgorszych prędkości na tej maszynie,
a jest to typowa domyślna prędkość ściany zewnętrznej.** Wzbudza dokładnie rezonans Y 42.7 Hz.
Wystarczy przesunąć się na 88–90 mm/s, żeby drgania spadły ~2.4×.

## Limit przepływu — ustal go najpierw

Przy ABS to przepływ, a nie mechanika, zwykle ogranicza prędkość. Przelicznik:

```
przepływ [mm³/s] = prędkość [mm/s] × szerokość ekstruzji [mm] × wysokość warstwy [mm]
```

Dla 0.45 × 0.2 mm to 0.09 mm²/mm, czyli **150 mm/s = 13.5 mm³/s**.

| Przepływ hotendu | Max prędkość przy 0.45 × 0.2 |
|---|---|
| 12 mm³/s (Dragon SF, V6) | 133 mm/s |
| **14 mm³/s (założenie tabeli niżej)** | **156 mm/s** |
| 20 mm³/s (Rapido HF, Dragon UHF) | 222 mm/s |
| 24 mm³/s | 266 mm/s |

W `printer.cfg` nie ma informacji o modelu hotendu (jest PT100, `max_power: 0.5`, `max_temp: 280`),
więc **tabela poniżej zakłada ostrożne 14 mm³/s**. Jeśli masz Rapido/Dragon UHF, przejdź na
warianty „high-flow" z ostatniej kolumny — ale najpierw zrób test przepływu w Orca
(*Calibration → Max flowrate*), bo deklaracje producentów hotendów są dla PLA, nie ABS.

W Orca ustaw to w **Filament → Advanced → Max volumetric speed**.

## Prędkości (Orca: Speed)

| Ustawienie Orca | Zalecenie | High-flow (≥20 mm³/s) | Dlaczego |
|---|---|---|---|
| Initial layer speed | 30 | 30 | przyczepność ABS; omija pasmo VFA 14–28 |
| Initial layer infill | 60 | 60 | — |
| Outer wall | **90** | 90 | ciche pasmo 84–88; **nie 78** |
| Inner wall | **145** | 145 | ciche pasmo 142–148 |
| Small perimeters | 50 | 50 | krótkie odcinki i tak nie rozpędzą się do nominalnej |
| Sparse infill | **150** | 240 | 150 = 13.5 mm³/s, czyli sufit przy 14 mm³/s; 240 trafia w ciche pasmo 236–246 |
| Internal solid infill | **145** | 220 | — |
| Top surface | 90 | 90 | gładkość ważniejsza niż czas; to samo ciche pasmo co ściana zewnętrzna |
| Bridge | 40 | 40 | ABS mostkuje słabo przy niskim chłodzeniu |
| Gap infill | 120 | 120 | — |
| Travel | **400** | 400 | `max_velocity: 500` to sufit; 400 zostawia zapas na składową drugiej osi |

Prędkości, których warto unikać przy strojeniu własnych wartości: **14–28, 76–80, 104–112,
150–166, 208–216 mm/s**.

## Przyspieszenia (Orca: Speed → Acceleration)

Sufit to **5700** — tyle pozwala MZV 45 Hz w osi Y przy `square_corner_velocity: 9.0`
i smoothingu 0.12. Oś X zniosłaby ~10700, ale Klipper nie ma osobnych limitów na oś.

| Ustawienie Orca | Zalecenie | Dlaczego |
|---|---|---|
| Default / Normal printing | 5000 | — |
| Initial layer | 1500 | mniejsze ryzyko odklejenia pierwszej warstwy |
| Outer wall | **2500** | przy scv 9.0 każdy róg to niefiltrowany impuls; tu widać go najbardziej |
| Inner wall | 4000 | — |
| Sparse infill | **5700** | pełny sufit, i tak nie widać |
| Internal solid infill | 4000 | — |
| Top surface | 2500 | — |
| Bridge | 1000 | — |
| Travel | 5700 | — |

## Jerk — zostaw wyłączony

Orca potrafi emitować `M205`, a Klipper interpretuje `M205 X/Y` jako
`square_corner_velocity`. Jeśli wpiszesz tam cokolwiek, **nadpiszesz 9.0 z `printer.cfg`**.
Zostaw wszystkie pola *Jerk limitation* na **0**, żeby Orca nic nie emitowała.

To samo dotyczy pola *Pressure advance* w Filament → Advanced: jeśli je włączysz, Orca wyśle
`SET_PRESSURE_ADVANCE` i nadpisze 0.025 z `printer.cfg`. W konfiguracji ta wartość jest
oznaczona jako `# to be calibrated`, więc i tak wymaga kalibracji (Orca: *Calibration → PA*).
Dla Orbitera 2.5 z ABS typowo wychodzi 0.03–0.05.

## Reszta profilu ABS (nie wynika z pomiarów drgań)

| Ustawienie | Wartość | Uwaga |
|---|---|---|
| Dysza | 250–260 °C | `max_temp: 280`, więc zapas jest |
| Stół | 100–110 °C | `max_temp: 120`, `max_power: 0.9` |
| Komora | 50–55 °C | masz makra `M141` / `M191` |
| Wentylator części | 0 % na pierwszych 2–3 warstwach, potem 10–20 % | więcej = odklejanie i pękanie warstw |
| Aux / filtr | wg uznania | — |
| Obkurcz (shrinkage) | 100.5–100.8 % XY | ABS kurczy się ~0.5–0.8 % |
| Minimalny czas warstwy | 8–12 s | przy małych elementach zamiast zwalniania lepiej drukować dwie sztuki naraz |
| Retrakcja | 0.5–0.8 mm / 30 mm/s | Orbiter 2.5 to direct drive; `[firmware_retraction]` w configu ma 1 mm / 30 mm/s |
| Szerokość ekstruzji | 0.42 ściany / 0.45 wypełnienie | spójne z przelicznikami wyżej |

## Jak to zweryfikować

1. `FIRMWARE_RESTART` po zmianach w `printer.cfg` (MZV 60/45 Hz, tłumienie 0.160/0.106, scv 9.0, max_accel 5700).
2. Test przepływu w Orca — bez tego tabela prędkości stoi na założeniu 14 mm³/s.
3. Kalibracja pressure advance dla konkretnego ABS-u.
4. Wydruk testowy z ostrymi narożnikami i ścianą zewnętrzną 90 mm/s. Jeśli pojawi się ghosting
   **tylko za narożnikami**, to wina `square_corner_velocity: 9.0` — schodź po 1 w dół.
   Jeśli ghosting jest po każdym przyspieszeniu, to za wysokie `max_accel`.
5. Po wyrównaniu napięcia pasków (test pasków pokazał 12 % różnicy energii i rozjechane piki
   64/68.6 Hz vs 76.2/77.7 Hz) powtórz pomiar input shapera — pik 76 Hz ma w osi Y aż 65 % mocy
   głównego rezonansu i jego zbicie może podnieść sufit przyspieszenia.
