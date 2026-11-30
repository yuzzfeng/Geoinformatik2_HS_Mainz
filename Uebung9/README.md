# Übung 9 – Globale räumliche Autokorrelation

[![Studentennotebook in Colab öffnen](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yfeng-hsm/Geoinformatik2_HS_Mainz/blob/main/Uebung9/Autokorrelation1_Student.ipynb)

In dieser Übung wird Global Moran's I zunächst manuell berechnet und anschließend mit PySAL auf die Ergebnisse des Brexit-Referendums angewendet.

## Start

- **Google Colab:** Auf den Button oben klicken und die Zellen der Reihe nach ausführen. Fehlende Python-Pakete und Daten werden automatisch bereitgestellt.
- **Lokal:** Das Repository herunterladen oder klonen, Jupyter im Repository bzw. im Ordner `Uebung9` starten und `Autokorrelation1_Student.ipynb` öffnen.

Das Notebook erkennt beide lokalen Startverzeichnisse. Sind die Dateien unter `Uebung9/brexit` nicht vorhanden, lädt es `brexit_vote.csv` und `local_authority_districts.geojson` direkt aus diesem Kurs-Repository nach `/content/data/brexit` (Colab) beziehungsweise `data/brexit` (lokal). Dadurch verwenden lokale Ausführung und Colab exakt dieselben Daten. Bereits vorhandene Dateien werden nicht überschrieben.

Für den erstmaligen Paket- und Datendownload sowie für die Hintergrundkarten ist eine Internetverbindung erforderlich.
