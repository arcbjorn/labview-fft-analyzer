# LabVIEW FFT Spektralanalyzer

Tool zur Frequenzanalyse von Signalen mittels Fast Fourier Transform (FFT).

## Version
- LabVIEW 2017 (17.0)

## Funktionen

- FFT-Berechnung von Zeitsignalen
- Frequenzspektrum-Anzeige
- Integrierter Signalgenerator
- Peak-Detektion
- Einstellbare Fensterung

## Features

### Signaleingabe
- Simulierte Signale (Sinus, Rechteck, Dreieck, Rauschen)
- Frequenzbereich: 1 Hz - 10 kHz
- Amplitude einstellbar
- Mehrere Frequenzen kombinierbar

### FFT-Analyse
- FFT-Größe: 256, 512, 1024, 2048 Punkte
- Fenstertypen: Hanning, Hamming, Blackman, Rechteck
- Frequenzauflösung sichtbar
- dB-Skalierung

### Darstellung
- Zeitsignal-Graph
- Frequenzspektrum-Graph
- Peak-Marker
- Frequenz- und Amplitudenanzeige der Peaks

## Verwendung

1. Projekt in LabVIEW 2017 öffnen
2. `FFT_Analyzer.vi` ausführen
3. Signalparameter einstellen:
   - Frequenz
   - Amplitude
   - Signaltyp
4. FFT-Einstellungen wählen:
   - FFT-Größe
   - Fenstertyp
5. "Analyse starten" drücken

## Anwendungen

- Schwingungsanalyse
- Audioanalyse
- Signalidentifikation
- Harmonische Analyse
- Rauschuntersuchung
- Lehrzwecke

## Mathematische Grundlagen

Die FFT wandelt ein Zeitsignal in den Frequenzbereich um:

```
X(k) = Σ x(n) * e^(-j2πkn/N)
```

Wobei:
- x(n) = Eingangssignal
- N = FFT-Größe
- k = Frequenzindex

## Fensterung

Verschiedene Fenster zur Reduzierung von Spektral-Leakage:

- **Hanning**: Guter Kompromiss, häufig verwendet
- **Hamming**: Ähnlich Hanning, bessere Nebenkeulen
- **Blackman**: Beste Nebenkeulen, breitere Hauptkeule
- **Rechteck**: Keine Fensterung, schmalste Hauptkeule

## Systemanforderungen

- LabVIEW 2017 oder höher
- Windows 7/8/10
- Min. 4 GB RAM
- Grafikauflösung min. 1024x768

## Erweiterungen

- Import von Audio-Dateien
- Export der Spektren
- Wasserfall-Diagramm (3D)
- Spektrogramm
- DAQ-Integration
- Echtzeit-Analyse

## Hinweise

- Höhere FFT-Größe = bessere Frequenzauflösung, aber langsamer
- Fensterung empfohlen für nicht-periodische Signale
- Abtasttheorem beachten (Nyquist-Frequenz)
