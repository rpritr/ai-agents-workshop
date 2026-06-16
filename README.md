# AI Agents Workshop

## Od jezikovnih modelov do AI agentov: praktična uporaba AI v izobraževanju

### Namen delavnice
Praktična delavnica za učitelje, kjer udeleženci spoznajo razliko med klasično uporabo ChatGPT/Gemini in uporabo AI agentov, ki lahko samostojno izvajajo naloge, ustvarjajo gradiva ter uporabljajo zunanja orodja.

---

# Program delavnice

## 1. Kaj so AI agenti?

### Pogovor z modelom
- ChatGPT
- Gemini
- Claude
- Copilot

### AI agent
AI agent poleg pogovora uporablja tudi:

- datoteke
- spletno iskanje
- Google Drive
- Google Docs
- Google Slides
- Canva
- Moodle
- e-pošto
- avtomatizacije

### Ključna razlika

| ChatGPT | AI Agent |
|----------|-----------|
| Odgovarja | Izvaja naloge |
| Ustvari vsebino | Ustvari in shrani vsebino |
| Potrebuje več korakov | Izvede celoten proces |
| Brez dostopa do orodij | Uporablja zunanja orodja |

---

# Scenarij 1: Custom GPT za Moodle kvize

## Cilj
Ustvariti lastnega Custom GPT, ki iz učne snovi pripravi Moodle kviz.

## Sistemski prompt

```text
Ti si strokovnjak za pripravo Moodle kvizov.

Ko prejmeš učno snov:

1. pripravi vprašanja,
2. pripravi pravilne odgovore,
3. pripravi Moodle XML format,
4. preveri pravilnost,
5. pripravi datoteko za uvoz.
```

## Demonstracija

Primer vhodnega besedila:

```text
Newtonovi zakoni
```

Prikaz:

- generiranje vprašanj,
- generiranje Moodle XML,
- uvoz v Moodle.

---

# Scenarij 2: Gemini + Google Workspace Agent

## Prompt

```text
pripravi 5 slideov o fotosintezi za učno snov v gimnaziji v dokumentu Google Slides,
ustvari Google Docs delovni list za dijake
in ustvari kviz s tremi vprašanji za uvoz v Moodle.

Vse naj bo v mapi PrimerDelavnica/Fotosinteza.
```

## Kaj demonstriramo

- Google Slides
- Google Docs
- Google Drive
- avtomatsko ustvarjanje gradiv

## Pogovor

Vprašanje za udeležence:

Koliko časa bi za pripravo teh gradiv potrebovali brez AI?

---

# Scenarij 3: ChatGPT + Canva

## Prompt

```text
ustvari poster o Francetu Prešernu,
slika,
datum rojstva,
glavna dela,
enostavno in kratko
```

## Kaj demonstriramo

- generiranje vsebine
- generiranje slike
- oblikovanje v Canvi
- priprava gradiva za tisk

## Razprava

Kako lahko dijaki sami izdelujejo plakate s pomočjo AI?

---

# Scenarij 4: Napredni AI agent za učitelje

## Cilj
Pokazati celoten proces priprave učne ure.

## Prompt

```text
Ti si izkušen srednješolski učitelj.

Ko prejmeš temo:

1. pripravi učno pripravo za 45 minut v Google Docs
2. predlagaj aktivnosti
3. pripravi 10 vprašanj za preverjanje
4. pripravi delovni list v Google Docs
5. pripravi domačo nalogo v Google Docs

Vedno vrni rezultate v pregledni obliki.

Piši za učitelje, jasno in praktično.
```

## Primer teme

```text
Sile in Newtonovi zakoni
```

## Pričakovani rezultat

Agent pripravi:

- učno pripravo
- aktivnosti
- vprašanja
- delovni list
- domačo nalogo

v enem samem koraku.

---

# Demonstracija v živo

## Predlog izvedbe

1. Udeleženci predlagajo temo.
2. Agent pripravi gradiva.
3. Gradiva se shranijo v Google Drive.
4. Kviz se izvozi za Moodle.
5. Predstavitev se pripravi v Google Slides.

---

# Ideje za nadaljnje delo

- Agent za pripravo celotnega Moodle predmeta
- Agent za pripravo ocenjevalnih rubrik
- Agent za pripravo ekskurzij
- Agent za pripravo laboratorijskih vaj
- Agent za pripravo projektnih nalog
- Agent za individualizacijo pouka
- Agent za pripravo gradiv za dijake s posebnimi potrebami

---

# Orodja uporabljena na delavnici

- ChatGPT
- Custom GPT
- Gemini
- Canva
- Google Drive
- Google Docs
- Google Slides
- Moodle
- n8n (primer avtomatizacije)

---

# Avtor

Robi Pritržnik

Steerscape d.o.o.
https://steerscape.com
