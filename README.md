# Image Glitch Laboratory

**Image Glitch Laboratory** je multimediálna webová aplikácia na tvorbu digitálne poškodeného obrazu – glitch artu. Používateľ nahrá vlastný obrázok, upraví ho pomocou viacerých vizuálnych efektov a výsledok môže exportovať ako PNG obrázok alebo krátku WEBM animáciu.

Projekt je vytvorený ako čisto klientská webová aplikácia bez backendu. Celé spracovanie obrázka prebieha priamo v prehliadači pomocou HTML5 Canvas a JavaScriptu.

---

## Popis projektu

Aplikácia umožňuje používateľovi nahrať obrázok vo formáte PNG, JPG, JPEG alebo WEBP. Následne sa obrázok vykreslí na HTML5 Canvas, kde sa naň aplikujú rôzne glitch efekty. Používateľ môže efekty meniť manuálne cez posuvníky alebo použiť pripravené presety.

Výsledok sa zobrazuje okamžite na stránke. Aplikácia zároveň umožňuje porovnať pôvodný obrázok s upravenou glitch verziou pomocou Before / After slidera.

---

## Hlavné funkcie

- nahratie obrázka zo súboru,
- Drag & Drop upload obrázka,
- spracovanie obrázka priamo v prehliadači,
- vykreslenie obrázka na HTML5 Canvas,
- manuálne nastaviteľné glitch efekty,
- prednastavené efektové presety,
- Before / After porovnanie pôvodnej a upravenej verzie,
- Reverse režim porovnania,
- Undo / Redo história úprav,
- uloženie a načítanie nastavení efektov cez JSON preset,
- živý animovaný glitch režim,
- export výsledného obrázka ako PNG,
- export krátkej glitch animácie ako WEBM,
- zoomovanie náhľadu,
- fullscreen režim náhľadu,
- panel so štatistikami spracovania.

---

## Použité efekty

Aplikácia obsahuje viacero digitálnych efektov:

- **RGB Shift** – posunutie farebných kanálov pre rozbitý digitálny vzhľad,
- **Digital Noise** – pridanie náhodného obrazového šumu,
- **Scanlines** – simulácia vodorovných čiar ako pri starom monitore alebo VHS obraze,
- **Block Corruption** – posúvanie častí obrazu a vytváranie poškodených blokov,
- **Color Burn** – farebné zvýraznenie obrazu,
- **Pixel Sorting** – triedenie pixelov podľa jasu pre typický glitch art efekt.

---

## Efektové presety

Používateľ si môže vybrať z pripravených presetov:

- **VHS Damage**
- **Cyberpunk**
- **Broken Screen**
- **Digital Storm**
- **Datamosh**
- **Terminal Error**

Každý preset automaticky nastaví kombináciu viacerých efektov.

---

## Vstup

Vstupom aplikácie je obrázok nahraný používateľom.

Podporované formáty:

- PNG
- JPG
- JPEG
- WEBP

---

## Výstup

Výstupom aplikácie je vizuálne upravený glitch obrázok alebo animácia.

Používateľ môže exportovať:

- výsledný obrázok ako **PNG**,
- krátku glitch animáciu ako **WEBM**,
- nastavenia efektov ako **JSON preset**.

---

## Použité technológie

- HTML
- CSS
- JavaScript
- HTML5 Canvas API
- FileReader API
- MediaRecorder API

---

## Spustenie projektu

Projekt nevyžaduje žiadny backend, databázu ani inštaláciu balíkov.

Stačí otvoriť súbor:

```text
index.html
