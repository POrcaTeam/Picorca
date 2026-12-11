<p align="center">
  <a href="https://picorca.com/">
    <img src="https://github.com/user-attachments/assets/7bcf4baa-e2eb-4854-87c4-680b5eb02137" alt="Picorca" width="400" />
  </a>
</p>

<p align="center">
  <a href="../README.md" lang="en">English</a> ·
  <a href="README.zh.md" lang="zh">简体中文</a> ·
  <a href="README.zh-TW.md" lang="zh-TW">繁體中文</a> ·
  <a href="README.fr.md" lang="fr">Français</a> ·
  <a href="README.ja.md" lang="ja">日本語</a> ·
  <strong><a href="README.de.md" lang="de">Deutsch</a></strong>
</p>

<p align="center">
  <strong>Ein privater Peer-to-Peer-Arbeitsbereich für Bildressourcen und kreative Zusammenarbeit.</strong>
</p>

<p align="center">
  <a href="https://picorca.com/">Website</a> ·
  <a href="https://github.com/POrcaTeam/Picorca/releases">Download</a> ·
  <a href="https://github.com/POrcaTeam/Picorca/discussions">Community</a> ·
  <a href="https://picorca.com/feedback-form">Feedback</a>
</p>

---

## Überblick

Picorca ist eine Desktop-Anwendung zum Organisieren und Teilen von Bildressourcen sowie zur gemeinsamen Arbeit daran, ohne einen zentralen Cloud-Dienst zur maßgeblichen Datenquelle zu machen. Dein Projekt bleibt auf deinem Gerät. Wenn du zusammenarbeiten möchtest, verbindet Picorca autorisierte Teilnehmende über ein Peer-to-Peer-Netzwerk und synchronisiert die Inhalte des gemeinsamen Projekts.

Die Anwendung richtet sich an Designer, Kreativteams und KI-gestützte Arbeitsabläufe, die eine leicht durchsuchbare Bildbibliothek benötigen, über die das Team selbst die Kontrolle behält. Erstelle ein Projekt, importiere Ressourcen, organisiere sie mit Ordnern und Tags und teile das Projekt anschließend mit den Personen, die Zugriff benötigen.

Picorca wird vom POrca Team entwickelt. Wir danken dem [Iroh](https://github.com/n0-computer/iroh)-Team, dessen Netzwerktechnologie uns dabei hilft, unsere Peer-to-Peer-Vision zu verwirklichen.

## Warum Picorca

| | Was das für dich bedeutet |
| --- | --- |
| **Lokale Datenhaltung unter deiner Kontrolle** | Projekte und Ressourcen liegen lokal. Du bestimmst, wo deine Arbeit gespeichert wird. |
| **Zusammenarbeit über Peer-to-Peer** | Teile Projekte direkt mit autorisierten Personen, ohne deine Bibliothek in ein zentrales Repository zu verschieben. |
| **Für visuelle Arbeit entwickelt** | Durchsuche, markiere, bearbeite und exportiere Bildressourcen und sieh dir Vorschauen an – alles in einem Desktop-Arbeitsbereich. |
| **Für KI-Arbeitsabläufe geeignet** | Lass KI-Clients über einen lokalen MCP-Server mit dem aktuellen Projekt arbeiten. |

## Funktionen

### Eine wachsende Ressourcenbibliothek organisieren

- Importiere Bildressourcen und behalte eine übersichtliche Ordnerstruktur bei.
- Finde mit Ordnern, Tags, Metadaten, Vorschauen und der Suche schnell die passende Ressource.
- Prüfe Bildinformationen und KI-bezogene Metadaten direkt in der Anwendung.
- Exportiere ausgewählte Ressourcen auf deinen Datenträger, wenn du sie anderswo benötigst.

### Zusammenarbeiten und die Kontrolle behalten

- Erstelle persönliche oder gemeinsame Projekte passend zu deinem Arbeitsablauf.
- Lade andere über ein Freigabeticket ein und synchronisiere Projektinhalte in Echtzeit.
- Nutze direkte Peer-Verbindungen und bei komplexen Netzwerken die Unterstützung durch Relays.
- Halte Zugangsdaten geheim: Personen mit einem Freigabeticket können möglicherweise dem zugehörigen Projekt beitreten.

### Mit deinen Kreativwerkzeugen arbeiten

- Bearbeite und verwalte Ressourcen in einer eigenen Desktop-Umgebung.
- Nutze die integrierte mehrsprachige Übersetzung für Texte und bildbasierte Inhalte.
- Entdecke visuell ähnliche Ressourcen mit der semantischen Bildsuche.
- Passe die Einstellungen für Ausgabe und Komprimierung an, um lokalen Speicherplatz besser zu verwalten.

## MCP für KI-gestützte Arbeitsabläufe mit Bildressourcen

Picorca enthält einen Server für das [Model Context Protocol (MCP)](https://modelcontextprotocol.io/), damit lokale KI-Clients wie Codex mit dem aktuell in Picorca geöffneten Projekt arbeiten können. So werden generierte Ressourcen Teil derselben geordneten Bibliothek wie deine übrige Arbeit, statt über Download- und temporäre Ordner verstreut zu bleiben.

Wenn MCP aktiviert ist, kann ein KI-Client:

- Das aktuelle Projekt, Ordner, Tags, unterstützte Ressourcentypen und Ressourcenmetadaten einsehen.
- Bildressourcen suchen, einschließlich vektorbasierter Ähnlichkeitssuche, sofern verfügbar.
- Eine oder mehrere generierte Ressourcen in das aktuelle Projekt importieren.
- Ordner erstellen, Tags hinzufügen und Ressourcen verschieben, um die Bibliothek zu organisieren.
- Ressourcenvorschauen und Metadaten für die nächsten Schritte im kreativen Arbeitsablauf lesen.

### Einen MCP-Client verbinden

1. Öffne ein Projekt in Picorca.
2. Gehe zu **Einstellungen → MCP-Dienst** (Settings → MCP Service) und schalte **MCP aktivieren** (Enable MCP) ein.
3. Kopiere die generierte **MCP-Konfiguration** (MCP Config) in die Konfiguration deines MCP-Clients.
4. Lass Picorca geöffnet, solange der Client das Projekt verwendet.

Picorca stellt MCP ausschließlich auf deinem lokalen Rechner unter `127.0.0.1` bereit und verlangt das generierte Bearer-Token. Schütze dieses Token wie ein Passwort und erneuere es in den Einstellungen, falls es offengelegt wurde. Du kannst auch den **schreibgeschützten Modus** (Read-only Mode) aktivieren, damit ein Client Ressourcen einsehen kann, ohne sie zu importieren, mit Tags zu versehen oder zu verschieben.

Die in Picorca angezeigte Konfiguration hat die folgende Struktur. Verwende die genaue URL und das Token, die die Anwendung bereitstellt:

```json
{
  "mcpServers": {
    "picorca": {
      "url": "http://127.0.0.1:<port>/mcp",
      "headers": {
        "Authorization": "Bearer <your-token>"
      }
    }
  }
}
```

## Erste Schritte

1. Lade die neueste Version von [GitHub Releases](https://github.com/POrcaTeam/Picorca/releases) herunter und installiere sie.
2. Starte Picorca und erstelle ein Projekt oder öffne ein vorhandenes.
3. Ziehe Dateien oder Ordner in das Projekt, um sie zu importieren.
4. Organisiere Ressourcen mit Ordnern und Tags und teile ein Projekt, sobald du zur Zusammenarbeit bereit bist.

Produktneuigkeiten und Anleitungen findest du auf [picorca.com](https://picorca.com/).

## Unterstützte Plattformen

| Plattform | Status |
| --- | --- |
| **macOS 13 (Ventura) oder neuer** | Jetzt verfügbar – Macs mit Intel (x86_64) und Apple Silicon (ARM64) werden unterstützt. |
| **Windows** | Für eine zukünftige Version geplant. |
| **Linux** | Derzeit nicht unterstützt. |

Informationen zur Verfügbarkeit für Windows veröffentlichen wir über [GitHub Releases](https://github.com/POrcaTeam/Picorca/releases) und die [Picorca-Website](https://picorca.com/). Ein Veröffentlichungstermin wurde noch nicht bekannt gegeben.

## Community und Feedback

- Du brauchst Hilfe oder möchtest eine Idee teilen? Starte eine Unterhaltung in [GitHub Discussions](https://github.com/POrcaTeam/Picorca/discussions/new?category=help).
- Du hast ein Problem gefunden? Erstelle bitte ein klar beschriebenes Issue mit Schritten zur Reproduktion.
- Du hast Feedback zum Produkt? Sende es über das [Feedbackformular](https://picorca.com/feedback-form).
- Hilf auf [Crowdin](https://crowdin.com/project/picorca), die Übersetzungen zu verbessern.

## Roadmap

Wir verbessern laufend die Peer-to-Peer-Zusammenarbeit, die Organisation von Ressourcen, KI-gestützte Arbeitsabläufe und die Sprachunterstützung. Windows-Unterstützung ist geplant. Zeitplan und Umfang werden bekannt gegeben, sobald sie feststehen.

## Sicherheitshinweis

Picorca bietet lokale Datenhaltung und Peer-to-Peer-Funktionen. Die Sicherheit gemeinsam genutzter Inhalte hängt jedoch auch davon ab, wie du den Zugriff verwaltest. Freigabetickets und MCP-Tokens gewähren Zugriff auf Projektressourcen. Versende sie nur über vertrauenswürdige Kanäle und erneuere MCP-Tokens bei Bedarf.
