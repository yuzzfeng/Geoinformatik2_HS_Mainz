# Übung 10 – Lokale räumliche Autokorrelation

[![Studentennotebook in Colab öffnen](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yfeng-hsm/Geoinformatik2_HS_Mainz/blob/main/Uebung10/Autokorrelation2_Student.ipynb)

In dieser Übung werden Local Moran's I, LISA-Cluster sowie lokale Getis-Ord-Statistiken untersucht.

## Start

- **Google Colab:** Auf den Button oben klicken und die Zellen der Reihe nach ausführen. Fehlende Python-Pakete und Daten werden automatisch bereitgestellt.
- **Lokal:** Das Repository herunterladen oder klonen, Jupyter im Repository beziehungsweise im Ordner `Uebung10` starten und `Autokorrelation2_Student.ipynb` öffnen. Die erste Codezelle installiert fehlende Pakete mit `pip` in der Python-Umgebung des Notebook-Kernels. Dafür sind Internetzugang, `pip` und Schreibrechte für diese Umgebung erforderlich.

## Daten

Benötigt werden die Abstimmungsergebnisse `brexit_vote.csv` und die Verwaltungsgrenzen `local_authority_districts.geojson` aus [Übung 9](../Uebung9/brexit/).

Das Notebook erkennt, ob es aus dem Repository-Hauptordner oder direkt aus `Uebung10` gestartet wurde. Es prüft **jede Datendatei einzeln** und lädt nur fehlende Dateien direkt aus dem Kurs-Repository herunter:

- lokal verwendet und ergänzt es den vorhandenen Ordner `Uebung9/brexit`; ist dieser nicht erreichbar, nutzt es `data/brexit`;
- in Google Colab verwendet es `/content/data/brexit`.

Bereits vorhandene Dateien werden nicht überschrieben. Ein manueller Upload in Colab ist nicht erforderlich. Falls der automatische Download nicht möglich ist, können die Dateien auch direkt heruntergeladen werden: [`brexit_vote.csv`](../Uebung9/brexit/brexit_vote.csv) und [`local_authority_districts.geojson`](../Uebung9/brexit/local_authority_districts.geojson).

Für den erstmaligen Paket- und Datendownload sowie für die Hintergrundkarten ist eine Internetverbindung erforderlich.
