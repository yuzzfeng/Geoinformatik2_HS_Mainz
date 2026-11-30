# Übung 10 – Lokale räumliche Autokorrelation

[![Studentennotebook in Colab öffnen](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yfeng-hsm/Geoinformatik2_HS_Mainz/blob/main/Uebung10/Autokorrelation2_Student.ipynb)

In dieser Übung werden Local Moran's I, LISA-Cluster sowie lokale Getis-Ord-Statistiken untersucht.

## Start

- **Google Colab:** Auf den Button oben klicken und die Zellen der Reihe nach ausführen. Fehlende Python-Pakete und Daten werden automatisch bereitgestellt.
- **Lokal:** Das Repository herunterladen oder klonen, Jupyter im Repository beziehungsweise im Ordner `Uebung10` starten und `Autokorrelation2_Student.ipynb` öffnen.

Das Notebook verwendet vorhandene Brexit-Daten aus `Uebung9/brexit`. Sind sie nicht vorhanden, lädt es den frei zugänglichen Lehrdatensatz `brexit.gpkg` direkt von [A course on Geographic Data Science](https://darribas.org/gds_course/content/data/brexit.gpkg) nach `/content/data/brexit` (Colab) beziehungsweise `data/brexit` (lokal). Die Daten werden nicht aus diesem GitHub-Repository heruntergeladen; vorhandene Dateien werden nicht überschrieben.

Für den erstmaligen Paket- und Datendownload sowie für die Hintergrundkarten ist eine Internetverbindung erforderlich.
