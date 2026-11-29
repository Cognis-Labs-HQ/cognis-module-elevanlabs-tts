# Anwendung

Erzeugen Sie mit einem eingerichteten ElevenLabs-Konto Sprachausgabe für berechtigte Cognis-Funktionen.

## Voraussetzungen

Ein Administrator benötigt einen ElevenLabs-API-Schlüssel, eine verfügbare Stimme und Netzwerkzugriff auf den Anbieter. Eine Vorschau speichert keine Einstellungen.

## Beispiele

1. Unter Administration → Module die ElevenLabs-Einstellungen öffnen. Die Konfiguration ist auch bei deaktiviertem Modul verfügbar.
2. Den ElevenLabs-API-Schlüssel eingeben. Stimmen suchen und eine Standardstimme wählen; ist die Suche nicht verfügbar, eine bekannte Stimmen-ID eintragen.
3. Einen kurzen Testsatz eingeben und Audio erzeugen. Die Vorschau abspielen, um Aussprache und Stimme zu prüfen. Suche und Vorschau verwenden die aktuellen Formularwerte, ohne sie zu speichern.
4. Schlüssel und Standardstimme speichern, dann das Modul aktivieren. Der Testsatz wird nicht als Konfiguration behalten.
5. In einer unterstützten Cognis-Funktion die Aussprache anfordern. Mit gespeicherter Standardstimme ist die Synthese bereit; die jeweilige Funktion entscheidet weiterhin, welche Inhalte synthetisiert werden dürfen.

Stimmen mit den gespeicherten Administratoreinstellungen auflisten:

```sh
cognisctl modules:elevenlabs-tts:voices
```

Der Befehl liefert die Stimmen des Anbieters und ändert die Standardstimme nicht. Zum Schlüsselwechsel den Wert in den Einstellungen ersetzen und speichern; ein unverändert verdeckter Schlüssel bleibt erhalten.

## Erwartete Ergebnisse

Eine gültige Vorschau liefert abspielbares Audio. Allgemeine Synthese ist erst mit gespeichertem Schlüssel und Standardstimme bereit; ein fehlender oder deaktivierter Anbieter ersetzt keine hochgeladenen Aufnahmen.

## Fehlerbehebung

Prüfen Sie bei fehlgeschlagener Stimmensuche Anbieterzugriff und Zugangsdaten oder geben Sie eine bekannte Stimmen-ID ein. Nicht unterstützte Sprachen, zu langer Text und Anbieterfehler werden abgewiesen.
