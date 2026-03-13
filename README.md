# n8n Local - Docker Setup

Lokale n8n installatie met PostgreSQL database via Docker Compose.

---

## Stap 1 — Docker Desktop installeren op Windows

> Docker is een programma waarmee je software in een afgesloten "container" kunt draaien, zonder dat je alles zelf hoeft te installeren. Wij gebruiken het om n8n en een database automatisch op te zetten.

### 1.1 Systeemeisen controleren

- **Windows 10** (versie 1903 of hoger) of **Windows 11**
- Minimaal **4 GB RAM** (8 GB aanbevolen)
- Virtualisatie moet ingeschakeld zijn in je BIOS (meestal standaard aan)

### 1.2 WSL 2 installeren (Windows Subsystem for Linux)

Docker Desktop heeft WSL 2 nodig. Open **PowerShell als Administrator** (rechtermuisklik op het Start-menu → "Windows Terminal (Admin)" of "PowerShell (Admin)") en voer uit:

```powershell
wsl --install
```

> Na dit commando kan je computer vragen om opnieuw op te starten. Doe dit.

Als WSL al geïnstalleerd is, zorg dat versie 2 actief is:

```powershell
wsl --set-default-version 2
```

### 1.3 Docker Desktop downloaden en installeren

1. Ga naar: **https://www.docker.com/products/docker-desktop/**
2. Klik op **"Download for Windows"**
3. Open het gedownloade bestand (`Docker Desktop Installer.exe`)
4. Volg de installatie-wizard:
   - Vink aan: **"Use WSL 2 instead of Hyper-V"** (als gevraagd)
   - Klik op **Install** en wacht tot het klaar is
5. Klik op **"Close and restart"** als daarom wordt gevraagd

### 1.4 Docker Desktop starten en controleren

1. Open **Docker Desktop** via het Start-menu
2. Wacht tot het icoontje rechtsonder in de taakbalk groen/stabiel is (dit kan even duren bij de eerste keer)
3. Open **CMD** (opdrachtprompt) en typ:

```cmd
docker --version
```

Je zou iets moeten zien als: `Docker version 27.x.x, build ...`

Typ ook:

```cmd
docker compose version
```

Je zou moeten zien: `Docker Compose version v2.x.x`

> **Zie je een foutmelding?** Controleer of Docker Desktop actief is (het walvis-icoontje in je taakbalk). Docker moet draaien voordat je commando's kunt gebruiken.

---

## Stap 2 — Dit project openen in CMD

1. Open **CMD** (druk op `Win + R`, typ `cmd`, druk op Enter)
2. Navigeer naar de map waar dit project staat. Bijvoorbeeld:

```cmd
cd D:\repositories\n8n-local
```

> **Tip**: Als het project op een andere schijf staat dan `C:`, typ eerst de schijfletter gevolgd door een dubbele punt:
> ```cmd
> D:
> cd D:\repositories\n8n-local
> ```

3. Controleer dat je de juiste bestanden ziet:

```cmd
dir
```

Je zou dit moeten zien: `docker-compose.yml`, `.env`, `README.md`, etc.

---

## Stap 3 — n8n starten

> **Let op**: Zorg dat Docker Desktop draait (groen icoontje in de taakbalk) voordat je verder gaat.

De eerste keer worden automatisch de benodigde images gedownload. Dit kan een paar minuten duren afhankelijk van je internetsnelheid.

Voer het volgende commando uit in CMD:

```cmd
docker compose up -d
```

Wat dit doet:
- `docker compose up` = start alle services (n8n + database)
- `-d` = draait op de achtergrond ("detached"), zodat je CMD kunt blijven gebruiken

Je ziet meldingen als:
```
✔ Container n8n-postgres  Started
✔ Container n8n           Started
```

---

## Stap 4 — n8n openen

1. Open je browser (Chrome, Edge, Firefox, etc.)
2. Ga naar: **http://localhost:5678**
3. **Maak een account aan** — dit is alleen de eerste keer nodig
4. Je kunt nu workflows maken!

---

## Veelgebruikte commando's (CMD)

Voer deze commando's uit vanuit de projectmap (`D:\repositories\n8n-local`):

```cmd
:: Status van de containers bekijken
docker compose ps

:: Live logs van n8n bekijken (Ctrl+C om te stoppen)
docker compose logs -f n8n

:: n8n stoppen
docker compose down

:: n8n stoppen EN alle data wissen (LET OP: alles is dan weg!)
docker compose down -v

:: Updaten naar de nieuwste versie van n8n
docker compose pull
docker compose up -d
```

---

## Problemen oplossen

| Probleem | Oplossing |
|----------|-----------|
| `docker: command not found` | Docker Desktop is niet geïnstalleerd of draait niet. Start Docker Desktop via het Start-menu. |
| `error during connect` | Docker Desktop is nog aan het opstarten. Wacht tot het walvis-icoontje stabiel is. |
| Pagina laadt niet op `localhost:5678` | Wacht 30 seconden en probeer opnieuw. Check met `docker compose ps` of de containers draaien. |
| `port is already allocated` | Poort 5678 is al in gebruik. Wijzig `N8N_PORT` in het `.env` bestand naar bijv. `5679`. |
| Containers starten niet na Windows herstart | Docker Desktop start niet altijd automatisch. Open het handmatig via het Start-menu. |

## Architectuur

| Service    | Image               | Poort | Doel                     |
|------------|---------------------|-------|--------------------------|
| n8n        | n8nio/n8n:latest    | 5678  | Workflow automation      |
| PostgreSQL | postgres:16-alpine  | -     | Database (intern netwerk)|

## Volumes

| Volume          | Doel                                |
|-----------------|-------------------------------------|
| `n8n_data`      | n8n configuratie en credentials     |
| `n8n_files`     | Bestanden gebruikt in workflows     |
| `postgres_data` | PostgreSQL database bestanden       |

## Configuratie

Alle instellingen staan in het `.env` bestand. Belangrijke variabelen:

| Variabele            | Standaard              | Beschrijving                        |
|----------------------|------------------------|-------------------------------------|
| `N8N_PORT`           | `5678`                 | Poort waarop n8n draait             |
| `N8N_HOST`           | `localhost`            | Hostnaam van n8n                    |
| `GENERIC_TIMEZONE`   | `Europe/Amsterdam`     | Tijdzone voor workflows             |
| `N8N_ENCRYPTION_KEY` | (gegenereerd)          | Encryptiesleutel voor credentials   |
| `POSTGRES_PASSWORD`  | (gegenereerd)          | Wachtwoord voor de database         |

> **Let op**: Wijzig de `N8N_ENCRYPTION_KEY` niet nadat je workflows met credentials hebt aangemaakt — deze worden anders onleesbaar.
