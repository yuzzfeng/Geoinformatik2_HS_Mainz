# Übung 9 – Globale räumliche Autokorrelation

[![Studentennotebook in Colab öffnen](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yfeng-hsm/Geoinformatik2_HS_Mainz/blob/main/Uebung9/Autokorrelation1_Student.ipynb)

In dieser Übung wird Global Moran's I zunächst manuell berechnet und anschließend mit PySAL auf die Ergebnisse des Brexit-Referendums angewendet.

## Start

- **Google Colab:** Auf den Button oben klicken und die Zellen der Reihe nach ausführen. Fehlende Python-Pakete und Daten werden automatisch bereitgestellt.
- **Lokal:** Das Repository herunterladen oder klonen, Jupyter im Repository bzw. im Ordner `Uebung9` starten und `Autokorrelation1_Student.ipynb` öffnen.

## Daten

Benötigt werden die Abstimmungsergebnisse `brexit_vote.csv` und die Verwaltungsgrenzen `local_authority_districts.geojson`. Beide Dateien liegen im Ordner [`brexit`](brexit/).

Das Notebook erkennt, ob es aus dem Repository-Hauptordner oder direkt aus `Uebung9` gestartet wurde. Es prüft **jede Datendatei einzeln** und lädt nur fehlende Dateien direkt aus dem Kurs-Repository herunter:

- lokal in den vorhandenen Ordner `Uebung9/brexit` bzw. `brexit`, andernfalls nach `data/brexit`;
- in Google Colab nach `/content/data/brexit`.

Bereits vorhandene Dateien werden nicht überschrieben. Ein manueller Upload in Colab ist nicht erforderlich. Falls der automatische Download nicht möglich ist, können die Dateien auch direkt heruntergeladen werden: [`brexit_vote.csv`](brexit/brexit_vote.csv) und [`local_authority_districts.geojson`](brexit/local_authority_districts.geojson).

Für den erstmaligen Paket- und Datendownload sowie für die Hintergrundkarten ist eine Internetverbindung erforderlich.
