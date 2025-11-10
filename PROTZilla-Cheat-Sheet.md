### **-- Importing --**

##### **Protein Data**  
- Die Datei `proteinGroups.txt` beinhaltet:
	- in jeder Spalte = eine Probe
	- in jeder Zeile = ein Protein
	Beispiel:

| Protein IDs | Gene names | iBAQ AD01_C1<br>_INSOLUBLE_01 | iBAQ AD01_C1<br>_INSOLUBLE_02 | iBAQ CTR05_C2<br>_INSOLUBLE_01 |
| ----------- | ---------- | ----------------------------- | ----------------------------- | ------------------------------ |
| P02768      | ALB        | 1.25E8                        | 1.33E8                        | 1.10E8                         |
| P60709      | ACTB       | 8.41E7                        | 8.20E7                        | 8.35E7                         |
| Q9Y6K9      | UCHL1      | 1.02E6                        | _NaN_                         | 9.60E5                         |
| P68431      | H3F3A      | _NaN_                         | _NaN_                         | 1.02E6                         |

**Intensity**
	Summe aller Intensitäten aller Peptide eines Proteins

**LFQ intensity**
	Über Proben hinweg normalisierte Intensität (Ermöglicht Vergleichbarkeit zwischen Proben)

**iBAQ** *= intensity-Based Absolute Quantification* 
	Schätzung der Proteinmenge -> summe alle Peptid-Intensitäten eines Proteins durch die Anzahl der theoretisch beobachtbaren Peptide dieses Proteins. (nicht normalisiert über Proben glaube ich)

**Sequence coverage**
	Wie viel Prozent der gesamten Aminosäuresequenz eines Proteins wurden im Experiment tatsächlich durch Peptide abgedeckt (= gefunden)?

### **-- Data Preprocessing --**
##### Filter Peptides
- ###### <u>PEP Threshold</u>:  
  ( PEP = Posterior Error Probability ) - Wahrscheinlichkeit, dass ein identifiziertes Peptid falsch zugeordnet wurde.
  
  $PEP = 0.01 -> 1\% \text{W.keit dass Treffer falsch ist.}$
  
  Je kleiner der PEP, desto **zuverlässiger** ist die Peptid-Identifikation.
  
  **Was macht der Filter?** 
  ProtZilla entfernt alle Peptide (und später ggf. Proteine),deren PEP-Wert größer ist als dein gewählter Grenzwert (Threshold).
  
> [!BUG]
> Beim Eingeben einer korrekten PEP-Schwelle, wird fälschlicherweise ein Error geworfen. Außerdem ist die PEP Schwelle nicht auf ein Maximum von 1 eingeschränkt.

##### Filter Proteins
- <u>By Samples missing</u>:   
  **Was macht der Filter?**
  ProtZilla prüft pro Protein, in wie vielen Proben das Protein Werte hat, und behält nur jene Proteine, die mindestens in einem bestimmten Prozentsatz der Proben Werte enthalten.
#### Filter Samples
- <u>By Proteins Missing</u>:
  **Was macht der Filter?**
  ProtZilla entfernt alle Proben, die zu viele fehlende Proteinwerte enthalten (Angabe in Prozent: Also Proben müssen für mindestens x% Proteine Werte enthalten).

- <u>Protein Count</u>:
  **Was macht der Filter?**
  ProtZilla entfernt alle Proben, die für x Vielfache der Standardabweichung viel weniger Proteine Werte enthalten.
  -> Gleiches Prinzip wie 'By Proteins Missing', aber halt als Standardabweichung.
  
  >[!Frage]
  >Gibt es eine obere Grenze? Warum ist diese Sinnvoll?
  
- <u>Sum of intensities</u> $=\sum_{i=1}^n(\text{Intensität von Protein } i)$
  Die 'sum of intensities' ist die Summe aller Intensitäten aller Proteine, innerhalb eines Samples.
  Wenn eine Probe:
	- **viel zu niedrige Summe** hat → schwache Messung, evtl. Fehler oder zu wenig Material
	- **viel zu hohe Summe** hat → evtl. Überladung??? 

	**Was macht der Filter?** 
	  ProtZilla berechnet für jede Probe die Summe aller Proteinintensitäten, dann den Median aller Proben und die Standardabweichung. Dann entfernt ProtZilla alle Proben, dessen Summe mindestens x Standartabweichungen vom Median entfernt sind.

>[!Frage]
>Zu hohe Summe? Was ist da das Problem? Wird das überhaupt rausgefiltert?

>[!Frage]
>Was für eine Intensität wird summiert? "Normal"? LFQ? iBAQ? Wäre es Sinnvoll das auswählbar zu machen?
#### Imputation 
 Imputation = *(Füllen von geschätzten / simulierten Werten, wo kein Wert gemessen wurde)*
- <u>kNN</u> *= k-nearest neighbors*
  **Was macht der Filter?** 
  ProtZilla sucht für jede Probe mit fehlenden Proteinwerten die _k_ ähnlichsten Proben auf Basis der vorhandenen Intensitäten. Fehlende Werte werden anschließend durch den Mittelwert der entsprechenden Proteinintensitäten dieser Nachbarproben geschätzt.
  
  Die daraus folgenden Plots der **Distribution of Protein intensities** zeigen:
	- im Histogramm: Die unterschiedlichen Intensitäten der Imputierten Werte vs die Intensitäten der realen Werte. Bei guter Imputation möchte man Tendenziell niedrigere Intensitätswerte generieren. Also z.B: 
	  ![[Pasted image 20251110082048.png]]
	  
	- im Boxplot: Die Wertebereiche im Vergleich. Diese sollten bei den Imputierten Werten ungefähr gleich sein, wie bei den Originalen. Außerdem: zeigt Median, Quartile & Ausreißer.

- <u>Min per Dataset</u> 
  **Was macht der Filter?**
  ProtZilla schaut sich das gesamte Datenset an, ermittelt die kleinste vorkommende Intensität, und fügt diese, multipliziert mit dem Shrinking Value, für alle Fehlenden Werte ein.
  
  >[!Frage]
  > Ist es wirklich sinnvoll, dass hier nur Nullen eingefügt werden, wenn der eigentliche Datensatz im Grunde keine Null beinhaltet? -> Handelt es sich vielleicht um einen Fehler?

- <u>Min per Protein</u>
  **Was macht der Filter?**
  ProtZilla schaut alle gemessenen Werte des Datensets über ein Protein an, ermittelt die kleinste vorkommende Intensität, und fügt diese, multipliziert mit dem Shrinking Value, für alle Fehlenden Werte dieses Proteins ein.

- <u>Min per Sample</u>
  **Was macht der Filter?**
  ProtZilla schaut alle gemessenen Werte des Datensets über ein Sample an, ermittelt die kleinste vorkommende Intensität, und fügt diese, multipliziert mit dem Shrinking Value, für alle Fehlenden Werte dieses Samples ein.
  
- <u>Normal Distribution Sampling</u>  
  **Was macht der Filter?**
  ProtZilla erzeugt für die fehlenden Werte Zufallszahlen aus einer **Normalverteilung (Gauß-Verteilung):** $$I_\text{Imputed}\sim \mathcal{N}(\mu_\text{ref}+\text{Downshift}, \sigma_\text{ref}\cdot \text{Scaling Factor})$$Also betrachtet ProtZilla die Vorhandenen Intensitäten (Wenn perDataset für das ganze Dataset, und wenn perProtein für jedes Protein einzeln) und bildet aus diesen: 
	- $\mu_\text{ref}$ als der Mittelwert
	- $\sigma_\text{ref}$ als die Standardabweichung
	  
  Daraus erzeugt er nun Zufallsvariablen und fügt sie in die entsprechenden leeren Stellen ein.
  
- <u>Protein</u>
  **Was macht der Filter?**
  Je nach Strategie passiert unterschiedliches:
	- <u>Strategy mean</u>
	  ProtZilla berechnet für ein jedes Protein das arithmetische Mittel und setzt dieses für jeden Fehlenden Wert dieses Proteins ein.
	  
	- <u>Strategy median</u>
	  ProtZilla berechnet für ein jedes Protein den Median und setzt dieses für jeden Fehlenden Wert des Proteins ein. 
	  
	- <u>Strategy most frequent</u>
	  ProtZilla berechnet für ein jedes Protein den am häufigsten vorkommenden Wert (Modus) des Proteins und setzt diesen für jeden Fehlenden Wert des Proteins ein.  
  
#### Normalisation
- <u>Median</u>
  
  
  
- <u>Reference Protein</u>
- <u>Total sum</u>
- <u>Z-score</u>

#### Outlier Detection

#### Transformation


#### BUGS und ISSUES

> [!Issue]
> Die Berechnung des Piecharts ist verwirrend, da sich die Farben je nach Anteil ändern und auch nicht zu den Bar charts passen.

>[!Issue]
>Unterschied 'By Proteins Missing' und 'Protein Count' ist verwirrend? Wird bei Protein Count auch die obere Grenze entfernt? 

>[!Issue]
>Jedes Mal die gesamte Berechnung neu zu machen, nur weil man einen anderen Graph-Typen haben ist ziemlich unnötig, da sich die Daten ja nicht ändern.

