<div align="center">

<img src="assets/logo.png" width="160" alt="ERMES">

# ERMES

![Versione](https://img.shields.io/badge/versione-1.3.3-c0392b) ![Sistemi](https://img.shields.io/badge/Linux_·_Windows-0078d4) ![Licenza](https://img.shields.io/badge/Licenza-MIT-blue)

[![Scarica il .deb](https://img.shields.io/badge/⬇_Scarica-rp--ermes__1.3.3__all.deb-c0392b?style=for-the-badge&logo=debian&logoColor=white)](https://github.com/Redpenguin67/ERMES/releases/download/v1.3.3/rp-ermes_1.3.3_all.deb)

</div>

---

## 🎯 A cosa serve

**Ermes, il messaggero degli dèi: ti consegna una frase facile da ricordare e custodisce i tuoi segreti in una cassaforte.**

## ✨ Che cosa fa

- 🗝️ **Una frase, cinque varianti:** scegli quante parole e ERMES propone subito la stessa frase in più varianti, dalla più semplice alla più robusta, ognuna con i bit di entropia e il tempo per indovinarla.
- ✍️ **Le tue parole:** scrivi due o tre parole che ti stanno a cuore e ERMES le intreccia in una frase con collegamenti casuali.
- 🔍 **Ritocca e verifica:** una variante ti piace quasi? Modificala: la verifica la mostra in chiaro, controlla robustezza e data breach e, se regge, la salva in cassaforte.
- 📏 **Stima onesta:** i bit contano solo le scelte casuali, come se l'attaccante conoscesse il programma; due tempi di attacco, caso peggiore (hash rubato) e sito web che limita i tentativi.
- 🔐 **Cassaforte KeePass:** file `.kdbx` con gruppi, ricerca, cronologia, Cestino, scadenze, controllo salute, file chiave, backup automatico e blocco per inattività.
- 📥 **Importa:** da Firefox, Chrome, Edge, Brave, KeePassXC, Bitwarden, LastPass, CSV o un'altra `.kdbx`, con anteprima e doppioni saltati.
- 🧑‍💼 **Password per i clienti:** da un elenco di account crea una cassaforte separata e una scheda PDF di consegna; la password principale non viene mai stampata.
- 🧰 **Strumenti:** profili dei siti, PIN e codici per dispositivi, QR Wi-Fi, kit di emergenza da stampare.
- 🌐 **Data breach con k-anonimità:** verifica facoltativa su Pwned Passwords; dal computer escono solo i primi 5 caratteri dell'impronta, mai la password.

## Cosa serve

- **Linux:** Debian 13, LMDE 7 o derivate; PyQt6 e pykeepass li installa apt, qrcode e ReportLab (QR Wi-Fi e PDF) arrivano come consigliati.
- **Windows:** 10 o 11, niente da installare a parte: il setup contiene già tutto.
- Nessuna chiave e nessun account. La rete serve solo alla verifica nei data breach, se la attivi.
- La cassaforte è la stessa su Linux e Windows e si apre anche con KeePassXC e KeePassDX.

## Installazione

**Linux**

```bash
sudo apt install ./rp-ermes_*_all.deb
rp-ermes          # oppure dal menu: Red Penguin Software → ERMES
```

**Windows:** avvia il setup scaricato dalla Release; ERMES compare nel menu Start, cartella *Red Penguin Software*. Il setup non è firmato digitalmente: prima di avviarlo confronta l'impronta SHA-256 con quella della Release.

## Uso lecito

ERMES serve a creare e custodire le tue password e quelle che gestisci per conto di altri con il loro consenso, per esempio i clienti che ti affidano i loro account. La password principale e il file chiave non si possono recuperare: se li perdi, perdi i dati. Il software è fornito così com'è, senza garanzie; l'autore declina ogni responsabilità per un uso non corretto o illegale.

## ⬇️ Scarica

Versione **1.3.3** · 🐧 Linux · 🪟 Windows (setup.exe)

| File | Che cos'è |
|---|---|
| [`rp-ermes_1.3.3_all.deb`](https://github.com/Redpenguin67/ERMES/releases/download/v1.3.3/rp-ermes_1.3.3_all.deb) | 📦 Pacchetto per Linux |
| [`ERMES-1.3.3-setup.exe`](https://github.com/Redpenguin67/ERMES/releases/download/v1.3.3/ERMES-1.3.3-setup.exe) | 🪟 Setup per Windows |
| [`ERMES_v1.3.3_Scheda.pdf`](https://github.com/Redpenguin67/ERMES/releases/download/v1.3.3/ERMES_v1.3.3_Scheda.pdf) | 📄 Scheda |
| [`ERMES_v1.3.3_Manuale_Operativo.pdf`](https://github.com/Redpenguin67/ERMES/releases/download/v1.3.3/ERMES_v1.3.3_Manuale_Operativo.pdf) | 📘 Manuale operativo |
| [`ERMES_Credits.pdf`](https://github.com/Redpenguin67/ERMES/releases/download/v1.3.3/ERMES_Credits.pdf) | 🏷️ Credits |

Tutti i file sono anche nella [Release v1.3.3](https://github.com/Redpenguin67/ERMES/releases/tag/v1.3.3); la versione precedente è fra le [Release](https://github.com/Redpenguin67/ERMES/releases).

## 🚀 Installazione su Linux

Scarica i file nella stessa cartella, apri un terminale lì e installa:
```bash
sudo apt install ./rp-ermes_1.3.3_all.deb
```
Lo trovi nel menu principale, categoria **Red Penguin Software**, o con il comando `rp-ermes`. Si installa sopra la versione precedente: i parametri restano. I documenti sono anche in `/usr/share/doc/rp-ermes/`.

Se la cartella è nella tua home, alla fine apt può scrivere «Lo scaricamento è eseguito come root, ma non in una sandbox…»: è solo un avviso, l'installazione è completa.

## 🪟 Windows

Scarica [`ERMES-1.3.3-setup.exe`](https://github.com/Redpenguin67/ERMES/releases/download/v1.3.3/ERMES-1.3.3-setup.exe) e avvialo: installa il programma con il suo menu Start; si disinstalla dal Pannello di controllo. Provato su Windows 11.

> [!IMPORTANT]
> **Avviso dell'antivirus.** Alcuni motori antivirus possono segnalare il `setup.exe` o il programma installato
> come sospetti. Sono **falsi positivi**: una reazione frequente ai programmi Python trasformati in eseguibile e
> **non firmati digitalmente**. Confronta l'impronta SHA-256 qui sotto e guarda il referto pubblico di VirusTotal.

| File | SHA-256 | VirusTotal |
|---|---|---|
| `ERMES-1.3.3-setup.exe` | `01222f5fc4aa28d7f1e79c75c58d3d45d6ea813e11a9f889740580ddc24d3a9a` | [Referto](https://www.virustotal.com/gui/file/01222f5fc4aa28d7f1e79c75c58d3d45d6ea813e11a9f889740580ddc24d3a9a) |

- **PowerShell:** `Get-FileHash .\ERMES-1.3.3-setup.exe -Algorithm SHA256`
- Al primo avvio Windows può mostrare *«Windows ha protetto il PC»* (SmartScreen) perché il file non è firmato: verificata l'impronta, scegli **Ulteriori informazioni → Esegui comunque**.

## 🔎 Impronte SHA-256

```
7801b4f79b49420ac38d5c7d1b50eda3b467e37009a628b61692510e2d66dbdf  rp-ermes_1.3.3_all.deb
01222f5fc4aa28d7f1e79c75c58d3d45d6ea813e11a9f889740580ddc24d3a9a  ERMES-1.3.3-setup.exe
```
Su Linux: `sha256sum <nome del file>`. Ogni nuova versione ha impronte diverse: confronta sempre con questa pagina.

## ⚖️ Uso lecito

> [!WARNING]
> Usa questo programma solo su sistemi, reti e dati di cui sei responsabile o per cui hai un'autorizzazione scritta. L'autore declina ogni responsabilità per un uso non corretto o illegale del software.

---

<div align="center">

⬅️ **[Torna a Red Penguin Software](https://redpenguin67.github.io/)**

<sub>Powered by Red-Penguin 🐧 · licenza MIT · <a href="mailto:IamRedPenguin@proton.me">IamRedPenguin@proton.me</a></sub>

</div>
