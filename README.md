# Quantum Computation and Information Exercises

Übungen aus *Quantum Computation and Quantum Information* (M. A. Nielsen, I. L. Chuang), pro Kapitel als eigenständig kompilierbare LaTeX-Datei: wortgetreue Aufgabenstellung, kompakte Musterlösung bzw. Beweisskizze und anschließend eine Überschrift "Deine Bearbeitung (separates Blatt)" als Aufforderung, die eigene Ausarbeitung auf einem separaten Blatt Papier anzufertigen.

## Struktur

Ein Unterordner pro Buchabschnitt:

| Ordner | Kapitel | Umfang |
|---|---|---|
| `ch01-introduction-and-overview` | 1. Introduction and Overview | Exercises 1.1-1.2, Problems 1.1-1.3 |
| `ch02-introduction-to-quantum-mechanics` | 2. Introduction to Quantum Mechanics | Exercises 2.1-2.82, Problems 2.1-2.3 |
| `ch03-introduction-to-computer-science` | 3. Introduction to Computer Science | Exercises 3.1-3.32, Problems 3.1-3.10 |
| `ch04-quantum-circuits` | 4. Quantum Circuits | Exercises 4.1-4.51, Problems 4.1-4.6 |
| `ch05-quantum-fourier-transform` | 5. The Quantum Fourier Transform and its Applications | Exercises 5.1-5.29, Problems 5.1-5.6 |

## Aufbau pro Aufgabe

1. Aufgabenstellung wortgetreu aus dem Buch (`ncexercise`- bzw. `ncproblem`-Umgebung in einer Box)
2. Musterlösung bzw. Beweisskizze (bewusst knapp gehalten, als Ausgangspunkt für die eigene Bearbeitung)
3. Überschrift `Deine Bearbeitung (separates Blatt)`: Die eigene Ausarbeitung erfolgt auf separatem Papier, nicht im Dokument.

## Kompilieren

Jede Datei ist eigenständig kompilierbar (`pdflatex` oder `latexmk -pdf`):

```bash
latexmk -pdf ch02-introduction-to-quantum-mechanics/ch02_exercises.tex
```

Benötigte Pakete: `tcolorbox`, `mathtools` (mit `amsmath`, `amssymb`), `geometry` (TeX Live / MiKTeX Standardinstallation genügt).

## Hinweise

- Die Musterlösungen sind Beweisskizzen: einzelne Schritte sind argumentativ verkürzt und vor der Verwendung zu verifizieren.
- Die Aufgabenstellungen stammen aus der 10th Anniversary Edition (Cambridge University Press, 2010).
