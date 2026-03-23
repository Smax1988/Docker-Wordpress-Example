# Docker Lernnotizen

## Was ist Docker?

Docker ist eine Plattform, die Anwendungen in **Containern** isoliert. Ein Container ist ein leichtgewichtiger, portabler Prozess, der alles mitbringt, was die Anwendung braucht (Runtime, Libraries, Konfiguration) — unabhaengig vom Host-System.

---

## Die drei Kernbegriffe

| Begriff | Was ist es? | Analogie | Im Detail |
|---|---|---|---|
| **Dockerfile** | Bauanleitung fuer ein Image | Bauplan fuer eine Maschine | Build-Script — Sequenz von Dateisystem-Operationen, die Layer fuer Layer ein Image erzeugen |
| **Image** | Fertiges, unveraenderliches Paket | Die fertig gebaute Maschine als Vorlage | Read-only Dateisystem aus gestapelten Layers + Metadaten (Entrypoint, Env-Vars, Ports). Unveraenderlich, versionierbar, teilbar |
| **Container** | Laufende Instanz eines Images | Eine laufende Kopie dieser Maschine — beliebig viele gleichzeitig, jede isoliert | Isolierter Prozess auf dem Host-Kernel. Eigenes Dateisystem (Image-Layers + beschreibbarer Top-Layer), eigener Netzwerk-Namespace, eigene PID-Hierarchie. Kein eigener Kernel — teilt sich den des Hosts |

---

## Dockerfile

### Was es tut

Ein Dockerfile beschreibt Schritt fuer Schritt, wie aus Quellcode ein laufaehiges, isoliertes Image wird. Es wird **nicht direkt aufgerufen**, sondern von `docker build` oder `docker compose up --build` verarbeitet.

### Wichtige Befehle

| Befehl | Zweck | Beispiel |
|---|---|---|
| `FROM` | Base-Image festlegen | `FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build` |
| `WORKDIR` | Arbeitsverzeichnis im Container setzen | `WORKDIR /src` |
| `COPY` | Dateien vom Host in den Container kopieren | `COPY src/ src/` |
| `RUN` | Befehl im Container ausfuehren (zur Build-Zeit) | `RUN dotnet restore` |
| `EXPOSE` | Dokumentiert den Port (oeffnet ihn nicht!) | `EXPOSE 8080` |
| `ENTRYPOINT` | Startbefehl beim Container-Start | `ENTRYPOINT ["dotnet", "App.dll"]` |

### COPY — Von wo nach wo?

```dockerfile
COPY <Host-Quelle> <Container-Ziel>
```

- **Linke Seite**: Relativ zum **Build Context** (= Verzeichnis, in dem das Dockerfile liegt)
- **Rechte Seite**: Relativ zum **WORKDIR** im Container

Beispiel bei `WORKDIR /src`:
```
COPY src/ src/
  → Von: C:\MeinProjekt\src\ (Host)
  → Nach: /src/src/ (Container)
```

### Multi-Stage Build

Trennt Build-Umgebung von Runtime-Umgebung. Ergebnis: schlankes Produktions-Image.

```dockerfile
# Stage 1: Build (grosses SDK-Image, ~900 MB)
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /app

# Stage 2: Runtime (schlankes Image, ~220 MB)
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app .        # ← Nur Artefakte aus Stage 1 uebernehmen
ENTRYPOINT ["dotnet", "App.dll"]
```

- Das SDK, der Compiler und der Quellcode landen **nicht** im finalen Image
- `COPY --from=build` kopiert aus einer benannten Stage, nicht vom Host

## Docker Compose

### Was es tut

Docker Compose orchestriert **mehrere Container** ueber eine einzige YAML-Datei. Statt einzelne `docker run`-Befehle mit langen Parametern zu tippen, definiert man alles deklarativ.

### Wer ruft die docker-compose.yml auf?

```
Du: docker compose up --build
       │
       ▼
Docker Compose CLI    → Liest docker-compose.yml + .env
       │                 Loest ${VARIABLEN} auf
       ▼
Docker Engine         → Baut Images, erstellt Netzwerke/Volumes,
(dockerd)               startet Container in richtiger Reihenfolge
```

### Dokumentation — Zwei Quellen

| Was | Wo |
|---|---|
| Compose-Syntax (`ports`, `volumes`, `healthcheck`, ...) | https://docs.docker.com/reference/compose-file/ |
| Image-spezifisch (`POSTGRES_USER`, Ports, Volumes) | https://hub.docker.com → Seite des jeweiligen Images |

Die Compose-Datei ist der **Rahmen**. Was in `environment` und `volumes` reinkommt, haengt vom Image ab — und das dokumentiert Docker Hub.

### Service-Namen sind frei waehlbar

```yaml
services:
  postgres:          # ← Kein Keyword! Frei gewaehlter Name
  meine-datenbank:   # ← Wuerde genauso funktionieren
```

Der Name bestimmt:
1. **Docker-internes DNS** — andere Container erreichen ihn ueber diesen Namen (z.B. `Host=postgres` im Connection String)
2. **Container-Name** im `docker ps` Output (mit Projekt-Prefix)

### Wichtige Service-Properties

| Property | Zweck | Beispiel |
|---|---|---|
| `image` | Fertiges Image von Docker Hub verwenden | `image: postgres:17-alpine` |
| `build` | Image aus Dockerfile bauen | `build: .` |
| `ports` | Port-Mapping Host:Container | `"5432:5432"` |
| `environment` | Umgebungsvariablen setzen | `POSTGRES_USER: gwent` |
| `volumes` | Daten persistieren | `postgres_data:/var/lib/postgresql/data` |
| `depends_on` | Startreihenfolge / Healthcheck | `condition: service_healthy` |
| `restart` | Neustart-Verhalten | `unless-stopped` |
| `healthcheck` | Bereitschaftspruefung | `pg_isready` alle 5s |
| `profiles` | Optionale Services (nur mit Flag) | `profiles: ["dev"]` |

Sub-Properties jeder Property: `docs.docker.com/reference/compose-file/services/#<property-name>`

### depends_on — Zwei Varianten

```yaml
# Einfach: Nur Reihenfolge (Container gestartet ≠ bereit)
depends_on:
  - postgres

# Mit Healthcheck: Wartet bis der Service tatsaechlich bereit ist
depends_on:
  postgres:
    condition: service_healthy
```

### Profiles

```yaml
adminer:
  image: adminer:latest
  profiles: ["dev"]       # ← Startet NICHT bei normalem "up"
```

- `docker compose up` → Adminer wird ignoriert
- `docker compose --profile dev up` → Adminer wird mitgestartet

### Named Volumes

```yaml
volumes:
  - postgres_data:/var/lib/postgresql/data   # Service-Level: Volume mounten
# ...
volumes:
  postgres_data:                             # Top-Level: Volume deklarieren
```

- Daten ueberleben `docker compose down`
- Nur `docker compose down -v` loescht Volumes
- Docker verwaltet den Speicherort automatisch (auf Windows: in der WSL2-VM)

### Netzwerk

Docker Compose erstellt automatisch ein **Bridge-Netzwerk** (z.B. `gwent_default`). Alle Services koennen sich gegenseitig ueber ihren **Service-Namen** als Hostname erreichen:

```
Host=postgres  → Docker DNS loest auf die Container-IP auf
```

Kein `localhost`, kein IP-Adressen-Management noetig.

---

## Ablauf: `docker compose up --build`

1. **Compose CLI** parst `docker-compose.yml` + `.env`, loest Variablen auf
2. **Netzwerk** `projekt_default` wird erstellt (Bridge)
3. **Volume** `postgres_data` wird erstellt (falls nicht vorhanden)
4. **postgres Image pullen** von Docker Hub (falls nicht lokal)
5. **api Image bauen** — Dockerfile wird ausgefuehrt (Layer fuer Layer, mit Caching)
6. **postgres Container starten** — mit Env-Vars, Volume, Port-Mapping
7. **Healthcheck laeuft** — alle 5s `pg_isready`, bis "healthy"
8. **api Container starten** — erst nach postgres healthy (wegen `condition: service_healthy`)
9. **Logs streamen** — beide Container-Logs gemischt ins Terminal

Adminer wird **nicht** gestartet (wegen `profiles: ["dev"]`).

---

## Container = (fast) immer Linux

| | Linux Container | Windows Container |
|---|---|---|
| **Verbreitung** | ~99% | Nische |
| **Laeuft auf** | Linux, macOS (VM), Windows (WSL2) | Nur Windows |
| **Anwendungsfall** | Alles Moderne | Legacy .NET Framework, IIS |

Auf Windows laufen Linux-Container in einer **WSL2-VM**. Docker Desktop regelt das transparent.

Windows-Container braucht man nur fuer altes .NET Framework (4.x) oder Windows-spezifische APIs (COM, Registry).

---

## Wichtige Befehle

```bash
# Container starten (mit Build)
docker compose up --build

# Container stoppen + entfernen (Volumes bleiben)
docker compose down

# Container stoppen + Volumes loeschen (DB-Daten weg!)
docker compose down -v

# Logs anzeigen
docker compose logs -f

# Nur einen Service neu bauen
docker compose build containerName

# Laufende Container anzeigen
docker ps
```
