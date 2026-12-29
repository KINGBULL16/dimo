# DIMO — La casa dei tuoi risparmi

## 1. Obiettivo e Architettura
- **Tipo app:** Single-file Web App (HTML5 + Vanilla JS + Tailwind CSS CDN), local-first.
- **Persistenza:** `localStorage` (chiave: `pianificatore_finanziario_v3`) + Export/Import JSON e CSV + Backup opzionale Google Drive (`dimo_backup.json` in `appDataFolder`).
- **Navigazione (4 tab):**
  1. `planner` (Casa): Plancia unica, stato fondo emergenza, bilancio del mese, nota mensile, confronto MoM.
  2. `transfers` (Conti & PAC): Gestione conto stipendio, conti secondari, spese, salvadanai, bonifici automatici e regole PAC extra.
  3. `portfolio` (Portafoglio): KPI portafoglio, grafico a torta (oggi vs obiettivo), grafico storico + proiezione futura, acquisti/vendite e ripartizione PAC sui titoli indietro.
  4. `history` (Altro & Impostazioni): Tema giorno/notte, privacy mode, personalizzazione voci, grafico patrimonio totale, archivio mesi, backup locale/Drive.

## 2. Stato Dati Principale (`state`)
- **Ciclo mensile:** `activeCycleYm` (YYYY-MM), `snapshotDate` (YYYY-MM-DD), `monthlyNote`, `finecoBalance`, `monthlySalary`, `extraInflows`, `targetSavings`.
- **PAC:** `trPac`, `autoPacEnabled`, `plannerPacDecimals`, `autoPacSurplusShare`, `pacSourceAccountId`.
- **Entità:**
  - `accounts[]` (`id`, `name`, `isSalary`, `balance`, `floor`, `iban`, `causale`, `transferSent`, `lastSentAmount`, ...)
  - `expenses[]` (`id`, `accountId`, `name`, `amount`, `paid`, `paidAmount`, ...)
  - `spaces[]` (salvadanai: `id`, `accountId`, `name`, `monthlyAllocation`, `currentBalance`, `targetGoal`, `allocatedThisMonth`)
  - `portfolioAssets[]` (`id`, `name`, `targetWeight`, `enabled`)
  - `portfolioSnapshots` (oggetto indicizzato per `YYYY-MM-DD`: `{ values, buys, preBuyValues }`)
  - `monthlyHistory[]` (`ym`, `savedAt`, `note`, `totalSavings`, `pacAmount`, `snapshot`)
- **Preferenze UI:** `darkMode`, `privacyMode`, `onboardingCompleted`, `autoDeductFromMainBalance`, `hiddenFields`, `pfShowProjection`, `pfProjYears`, `pfProjAnnualReturn`.

## 3. Funzioni Chiave (Mappa per modifiche mirate)
- **Persistenza e migrazione:** `getDefaultState()`, `normalizeLoadedState()`, `loadState()`, `saveState()`.
- **Calcoli mensili:** `computeMetrics()`.
- **Conti / Spese / Salvadanai:** `renderAccountsAndTransfers()`, `buildExpensesBlockHtml()`, `buildSpacesBlockHtml()`.
- **Archivio mesi:** `archiveCurrentCycleSnapshot()`, `loadCycleSnapshotForYm()`, `openMonthTransitionModal()`.
- **Portafoglio PAC:** `computePortfolioAnalytics()`, `renderPortfolio()`, `distributePacAcrossUnderweight()`, `buildPortfolioPieSvg()`, `buildPortfolioHistoryChartSvg()`.
- **Patrimonio totale:** `renderNetWorthChart()`.
- **Wizard:** `openOnboardingWizard()` (8 passi), `openPortfolioSetupWizard()` (3 passi).
- **Backup & Drive:** `exportJsonBackup()`, `openImportPreviewModal()`, `exportPortfolioCsv()`, `pushBackupToDrive()`, `pullBackupFromDrive()`.
