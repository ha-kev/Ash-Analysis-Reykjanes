# Vulkanasche-Analyse auf Reykjanes-Halbinsel

## Kurzübersicht
- Ziel: detektieren und quantifizieren von Ascheablagerungen rund um den Fagradalsfjall mithilfe von Sentinel-2 L2A Szenen (R10m/R20m).
- Vorgehen: optische Baseline-Detektion, ROI-Zuschnitt via GeoJSON, verbesserter Indizescore, SWIR-gestützter, anschliessend Regionalstatistiken und Visualisierungen.
- Kernergebnis: ~0.358 % der Pixel (1,115 Pixel bzw. ~0.446 km²) zeigen konsistente Ash-Signaturen in sechs bis sieben zusammenhängenden Regionen nahe Litli-Hrutur und Sundhnukur, rein optische Schwellen lieferten hingegen 0 % Treffer.

## Daten & Voraussetzungen
- Sentinel-2 Szene: R10m und R20m für Blue/Green/Red/NIR/SWIR.
- Vulkan-ROI: GEO-Json mit Koordinaten + optionale Polygonumrisse. Die Notebook-Abschnitte legen standardmässig einen 3 km Buffer an.
- Python-Umgebung: NumPy, Rasterio, SciPy, Matplotlib, OpenCV, optional GeoPandas für ROI-Helper-Klassen

## Notebook-Workflow
1. **Setup & Imports**: Laden der Standardbibliotheken und Definition der Bildpfade auf den 20 m Datensatz, da hier auch B11/B12 verfügbar sind.
2. **Thermaler Vergleichsansatz**: SplitWindowAlgorithm dient als Methodik-Referenz (BTD zwischen 10.8/12.0 µm), lässt sich für sensorspezifische Daten später adaptieren.
3. **Optische Baseline**: Sentinel2AshDetection lädt B02/B03/B04/B08 (+AOT/WVP/TCI) inkl. 10m/20m-Fallback, berechnet Red-Blue-Ratio, NDVI, Brightness, Blue/NIR und setzt feste Schwellwerte. Ergebnis: keine Aschepixel, was die Grenzen rein optischer Regeln zeigt.
4. **ROI-Fokussierung**: GeoJSON-Vulkanpunkte werden gelesen, 3 km gepuffert und in Bild-CRS transformiert. B02/B03/B04/B08 (plus Atmosphärenbänder) werden per auf das ROI zugeschnitten, Visualisierung mit Vulkan-Markern prüft die Lage.
5. **Verbesserter Indizescore**: ImprovedAshDetector erweitert die Feature-Basis (Red/Blue, Green/Red, Brightness, Ashiness, Textur, NDVI, optional AOT). Eine gewichtete Score-Funktion (6 Kriterien) liefert eine kontinuierliche Aschewahrscheinlichkeit, bevor adaptive Thresholds und morphologische Filter angewendet werden.
6. **SWIR-gestützte Detektion**: SWIRAshDetector nutzt B8A/B11/B12, berechnet SWIR/NIR-Verhältnisse, NDAI, Ash-Index, SWIR-Brightness und Texturen. Cloud-/Ice-Masken basieren auf SWIR-Helligkeit und Textur. Der Probability-Score kombiniert sieben Kriterien. Führt nach Grössenfilterung zu ~1.1k Pixel Ascheabdeckung.
7. **Regionale Analyse**: Verbundene Komponenten liefern Pixelzahlen, Flächen, Bounding Boxes, Zentroiden und mittlere Wahrscheinlichkeiten. Multi-Panel-Plots zeigen RGB, Probability-Heatmap, farbcodierte Regionen, SWIR-Falschfarben sowie Nahaufnahmen der Top-4 Regionen und Statistikdiagramme (Fläche, mittlere Confidence, Pixelanzahl, Lage).
8. **Qualitative Notizen**: Markdown-Zellen beschreiben die Panels, interpretieren Confidence-Gradienten und markieren Limitierungen (fehlende Thermalbänder, geringe AOT-Dynamik, heuristische Gewichte).

## Zentrale Ergebnisse
- **Abdeckung**: 0.358 % der ROI-Pixel (~0.446 km²) passieren die SWIR-Kriterien, optische-only Pipeline meldet 0 %.
- **Regionen**: 6-7 signifikante Cluster, Region 1 trägt >70 % der Fläche, Kleinstregionen <0.01 km² besitzen teils höhere mittlere Confidence (~0.74).
- **Spektrale Signaturen**: Asche zeigt SWIR/NIR <0.8, positive NDAI, moderat dunkle sichtbare Brightness und NDVI <0.2. Cloud-Masken entfernen helle, hochtexturierte Pixel.
- **Räumliche Lage**: Zentroid-Scatter deckt sich mit den Vulkanpolylinien, kleinere Hoch-Confidence-Spots liegen leicht windabwärts → Hinweis auf lokale Drift, nicht grossflächige Wolke.
- **Atmosphäre**: AOT-Schwelle >0.3 bringt keine Zusatzinformation, da Werte im Datensatz niedriger liegen, Scoregewicht für AOT wird dennoch dokumentiert.

![Ascheanalyse](report/plots/asche_analyse.png)

![Aschea Statistik](report/plots/asche_stats.png)

## Interpretation & Grenzen
- SWIR-Bänder sind entscheidend, um Asche von Wolken/Eis zu trennen, rein optische Regeln verfehlen die Ablagerungen im Datensatz.
- Wahrscheinlichkeiten sind heuristisch gewichtet, ohne gelabelte Trainingsdaten bleibt Unsicherheit über absolute Schwellen.
- Sentinel-2 liefert keine Thermalstrahlung → Split-Window-Methoden dienen nur als Blaupause für Sensoren mit TIR-Kanälen.
- AOT skaliert nicht linear zu Aschekonzentrationen, alternative ärosolprodukte oder zeitliche Differenzen könnten robustere Indikatoren liefern.
- Morphologische Filter entfernen Kleinstregionen <5 px, dadurch gehen eventuell schmale Fahnenabschnitte verloren.

## Weiterführende Arbeiten
- Zeitliche Differenzanalyse (pre/post eruption) zur Reduktion statischer Untergrundartefakte.
- Texturbasierte Features (GLCM) oder Machine-Learning-Klassifikatoren zur objektiveren Gewichtsfindung
