# Technische Referenz

ElevenLabs Speech bietet Administratorkonfiguration und abbrechbare serverseitige Sprachsynthese. Audio stammt von ElevenLabs; Aufrufer bleiben für die Inhaltsberechtigung verantwortlich.

## Schnittstellen

Das aktivierte Modul veröffentlicht `elevenlabs-tts:synthesis` über ctx. `synthesize({text, language?, voiceId?, phonemes?}, signal?)` liefert `{mediaType, data}`. `configured` erfordert gespeicherten Schlüssel und Standardstimme; `revision` ändert sich beim Speichern. Fehlende optionale Synthese darf die Nutzung von Aufnahmen nicht verhindern.

Alle HTTP-Konfigurationsaktionen unter `/api/v1/modules/elevenlabs-tts/config` erfordern Administratorrechte:

- `GET` liest verdeckte Einstellungen; `PUT` speichert zusammengeführte Werte; `DELETE` löscht sie.
- `POST /voices` sucht Stimmen mit übermitteltem oder gespeichertem Schlüssel einschließlich Seitennavigation.
- `POST /test` nutzt aktuelle Formularwerte und liefert Audio mit No-Store-Headern.

Ungültige Eingaben liefern `400`, zu großes JSON `413`, Anbieter-/Konfigurationsfehler `502` mit sicherem Fehlercode. Der deaktivierte Einstiegspunkt bietet Konfiguration, aber keine Synthesefähigkeit.

### Syntax installierter Befehle

```text
cognisctl modules:elevenlabs-tts:voices
```

## Konfiguration

`apiKey` ist ein verdecktes Passwort; `voiceId` die erforderliche Standardstimme. Nach dem Zusammenführen unveränderter Geheimwerte müssen beide vorhanden sein. Stimmen-IDs erlauben 1–128 Buchstaben, Ziffern, Unterstriche oder Bindestriche. Optionales `testText` gilt nur für Vorschauen, wird nicht gespeichert und bei Abfragen als leerer Text geliefert.

`module_elevenlabs_tts_config` speichert Betriebsschlüssel, Stimme und Revision über `db:executor`. Deaktivierung und Neustart erhalten die Werte; Deinstallation mit `deleteContent` löscht sie. Konfigurationskörper sind auf 16 KiB begrenzt. Suche und Vorschau speichern keine Formularwerte.

## Verhalten

Erforderlich ist nicht leerer Text mit höchstens 5.000 Unicode-Zeichen. Ohne `voiceId` gilt die gespeicherte Standardstimme. Eine unterstützte Sprachangabe wählt `eleven_flash_v2_5`, ohne Sprache gilt `eleven_multilingual_v2`. Englisches `phonemes` erlaubt höchstens 1.000 IPA-Zeichen und wählt `eleven_turbo_v2` mit maskiertem SSML. Nicht unterstützte Sprachen werden vor dem Anbieteraufruf abgelehnt.

Anfragen nutzen einen festen HTTPS-Ursprung von ElevenLabs, lehnen Weiterleitungen ab und enden spätestens nach 60 Sekunden. MP3-Antworten sind auf 64 MiB begrenzt. Ein an den Anbieterlebenszyklus gebundener AbortController beendet offene Vorgänge. Jede Aktion führt einen eigenen Validate/Execute-Ablauf aus; deaktivierte Konfiguration registriert keine Synthese.

Der Administratorführer deckt Schlüssel, Stimme, Suche, Testerzeugung und optionale Wiedergabe ab. Er nutzt aktuelle Formularwerte und speichert nicht automatisch.

## Sicherheit

Verdeckte Abfragen sind keine Verschlüsselung im Ruhezustand: Der API-Schlüssel bleibt in der Konfigurationsdatenbank. Datenbankzugriff und Sicherungen entsprechend schützen. Aufrufer autorisieren Inhalte vor der Synthese; die Fähigkeit entscheidet keine Study-Sichtbarkeit. Protokolle enthalten weder Schlüssel noch Text oder Audio. Nutzer- und Vorschautext wird vom Modul nicht behalten.

## Referenz

- [manifest.json](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/manifest.json)
- [bootstrap.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/bootstrap.js)
- [Cognis](https://github.com/Cognis-Labs-HQ/Cognis/blob/HEAD/src/docs/modules/external/TECHNICAL.en.md)

- [api/service.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/service.js)
- [api/config.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/config.js)
- [api/transport.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/transport.js)
- [api/routes/config/index.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/routes/config/index.js)

- [Host-Standards für Module und Dokumentation](https://github.com/Cognis-Labs-HQ/Cognis/blob/HEAD/src/docs/standard/TECHNICAL.de.md)
