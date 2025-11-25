# Datenschutzerklärung für den Alexa-Skill „Müllabfuhr Börde“
Zuletzt aktualisiert: 25.11.2025

Diese Datenschutzerklärung erläutert, welche Daten durch den Alexa-Skill „Müllabfuhr Börde“ verarbeitet werden, zu welchem Zweck dies geschieht und wie der Schutz Ihrer Daten sichergestellt wird.
Der skill verarbeitet ausschließlich die Daten, die für die Bereitstellung der Funktionalität zwingend erforderlich sind. Es findet keine Speicherung, keine Weitergabe und keine Analyse Ihrer Daten statt.

1. Verantwortlicher
- Dies ist ein privat entwickelter Alexa-Skill ohne kommerzielle Interessen.
Verantwortlich für die Datenverarbeitung im Zusammenhang mit diesem Skill ist der Entwickler:
    - thieren (https://github.com/thieren)
2. Welche Daten verarbeitet der Skill?
- Der Skill nutzt ausschließlich Daten, die Alexa selbst bereitstellt:

  2.1 Geräteadresse (Pflicht für die Funktion)

  Um die passenden Müllabfuhrtermine für Ihren Wohnort berechnen zu können, benötigt der Skill Zugriff auf:
  - Straße
  - Hausnummer
  - Postleitzahl
  - Ort

  Diese Daten werden einmalig während des Skill-Aufrufs über die Amazon Device Address API abgefragt.

  ⚠️ Wichtig:
  - Die Adresse wird nicht gespeichert.
  - Die Adresse wird nicht protokolliert.
  - Die Adresse wird nicht an Dritte weitergegeben.

  Der Skill verarbeitet die Adresse ausschließlich im Arbeitsspeicher während der Ausführung, um die Abfuhrtermine für Ihre Adresse abzufragen.

  Nach der Antwort der API werden die Daten in Echtzeit verarbeitet und sofort wieder verworfen.

3. Sicherheit

    Da der Skill keinerlei personenbezogene Daten speichert oder überträgt, entfällt das Risiko eines Datenverlusts durch Speicherung.
    Alle Daten bleiben vollständig innerhalb der Amazon Alexa Infrastruktur.

4. Änderungen dieser Datenschutzerklärung

    Diese Datenschutzerklärung kann bei Bedarf aktualisiert werden.
    Die jeweils aktuelle Version wird im GitHub-Repository im Wiki bereitgestellt.