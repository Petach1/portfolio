# Osobní portfolio (Komponentový SSG Web)

Statický web vytvořený ve frameworku **Astro** jako zápočtový projekt. Projekt demonstruje komponentovou architekturu, práci se strukturovanými daty ve formátu JSON a organizaci stylů pomocí nativních CSS standardů (`@layer`, Design Tokens v `:root`, BEM metodika, `@container` queries a přístup Mobile-First).

## Požadavky
- Node.js (verze 18 nebo novější)

## Spuštění projektu

1. **Instalace závislostí:**
   ```bash
   npm install
   ```

2. **Spuštění lokálního vývojového serveru (`http://localhost:4321`):**
   ```bash
   npm run dev
   ```

3. **Sestavení statického webu pro produkci (výstup do složky `dist/`):**
   ```bash
   npm run build
   ```

## Struktura projektu
- `src/components/` – znovupoužitelné UI komponenty (`HeaderNav`, `Button`, `Hero`, `ProjectCard`, `AccordionItem`)
- `src/data/portfolio.json` – strukturovaná data projektů a častých dotazů (FAQ)
- `src/layouts/BaseLayout.astro` – hlavní HTML5 šablona stránek
- `src/pages/` – jednotlivé podstránky webu (`index.astro`, `projekty.astro`, `o-mne.astro`)
- `src/styles/` – globální styly rozdělené do kaskádových vrstev (`reset`, `tokens`, `base`, `components`, `utilities`)