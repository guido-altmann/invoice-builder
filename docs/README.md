# Architekturdokumentation

Diese Architekturdokumentation folgt dem [arc42](https://arc42.org) Template und ist in AsciiDoc verfasst.

## Struktur

```
docs/
├── architecture.adoc          # Hauptdokument
├── chapters/                  # Einzelne Kapitel
│   ├── 01_introduction_and_goals.adoc
│   ├── 02_constraints.adoc
│   ├── 03_context_and_scope.adoc
│   ├── 04_solution_strategy.adoc
│   ├── 05_building_block_view.adoc
│   ├── 06_runtime_view.adoc
│   ├── 07_deployment_view.adoc
│   ├── 08_crosscutting_concepts.adoc
│   ├── 09_architecture_decisions.adoc
│   ├── 10_quality_requirements.adoc
│   ├── 11_risks_and_technical_debt.adoc
│   └── 12_glossary.adoc
└── README.md                  # Diese Datei
```

## Dokumentation anzeigen

### Option 1: VS Code Extension (Empfohlen)

1. Installiere die Extension "AsciiDoc" (asciidoctor.asciidoctor-vscode)
2. Öffne `architecture.adoc`
3. Drücke `Ctrl+Shift+V` (Windows/Linux) oder `Cmd+Shift+V` (Mac) für Vorschau

### Option 2: HTML generieren mit Docker

```bash
# Im docs-Verzeichnis
docker run --rm -v $(pwd):/documents/ asciidoctor/docker-asciidoctor asciidoctor -r asciidoctor-diagram architecture.adoc

# Öffne architecture.html im Browser
open architecture.html
```

### Option 3: Lokal mit Asciidoctor installieren

```bash
# Installation (einmalig)
gem install asciidoctor
gem install asciidoctor-diagram

# Im docs-Verzeichnis
asciidoctor -r asciidoctor-diagram architecture.adoc

# Öffne architecture.html
open architecture.html
```

### Option 4: PDF generieren

```bash
# Mit Docker
docker run --rm -v $(pwd):/documents/ asciidoctor/docker-asciidoctor asciidoctor-pdf -r asciidoctor-diagram architecture.adoc

# Lokal (benötigt asciidoctor-pdf)
gem install asciidoctor-pdf
asciidoctor-pdf -r asciidoctor-diagram architecture.adoc
```

## PlantUML Diagramme

Die Dokumentation enthält PlantUML-Diagramme. Diese werden automatisch beim Rendern eingebettet.

**Voraussetzungen für Diagramme:**
- Graphviz muss installiert sein
- Oder: Nutze den Docker-Container (enthält bereits alles)

```bash
# macOS
brew install graphviz

# Ubuntu/Debian
apt-get install graphviz

# Windows
choco install graphviz
```

## Online-Ansicht

Die Dokumentation kann auch direkt auf GitHub angezeigt werden. GitHub rendert AsciiDoc-Dateien automatisch.

**Einschränkungen:**
- PlantUML-Diagramme werden nicht gerendert
- Includes werden möglicherweise nicht korrekt aufgelöst

## Weiterführende Links

- [Arc42 Template](https://arc42.org)
- [AsciiDoc Syntax](https://docs.asciidoctor.org/asciidoc/latest/syntax-quick-reference/)
- [PlantUML Syntax](https://plantuml.com/)
