---
title: "Vom Licht zum Bild, vom Bild zur Maske"
date: 2026-12-23
excerpt: "Zwei Einführungen zum Ausprobieren: Wie entsteht ein Bild im Mikroskop, und wie findet der Rechner darin die Zellen?"
related: false
read_time: false
show_date: true
header:
  teaser: /assets/images/licht-und-maske/vorschau.jpg
  og_image: /assets/images/licht-und-maske/vorschau.jpg
---
{% comment %} Adressen stehen nur hier. Ändert sich ein Name, genügt diese Stelle. {% endcomment %}
{% assign licht = "/visuals-microscopy-3d/" %}
{% assign licht_code = "https://github.com/pdyroy/visuals-microscopy-3d" %}
{% assign maske = "/visuals-px2mask/" %}
{% assign maske_code = "https://github.com/pdyroy/visuals-px2mask" %}
{% assign bilder = "/assets/images/licht-und-maske/" %}

Zwischen einer Probe unter dem Mikroskop und dem Satz „hier liegen 14 Zellen“ stehen zwei Schritte. Erst formt Licht ein Bild. Dann muss jemand entscheiden, welche Pixel zu welcher Zelle gehören. Zu beiden Schritten gibt es hier jetzt eine Einführung zum Ausprobieren, im Browser, auf Deutsch und Englisch.

## Strahlengang: wie Licht zum Bild wird

[![Aufgeschlagenes 3D-Buch mit dem Kapitel über konfokales Scanning, blaues Laserlicht und grüne Fluoreszenz laufen durch gezeichnete Linsen]({{ bilder }}strahlengang-konfokal.webp)]({{ licht }}#konfokal)

[**Strahlengang**]({{ licht }}) ist ein 3D-Buch mit 19 Kapiteln. Es beginnt bei Welle und Photon, führt über Linse, Auflösung, Köhler und Abbe zum Phasenkontrast und weiter zu konfokalem Scanning, zwei Photonen, Lichtblatt und Fluoreszenzlebensdauer.

Auf jeder Seite gilt dieselbe Regel: Dinge sind Tusche, nur Licht hat Farbe. Die Zeichnungen werden aus den Formeln berechnet. Machst du die Lochblende kleiner, wird der optische Schnitt dünner, und du siehst sofort, wie viel Licht dich das kostet.

[![Kapitel über Phasenkontrast: Eine durchsichtige Zelle ist ohne Phasenring im Bild nicht zu sehen]({{ bilder }}strahlengang-phasenkontrast.webp)]({{ licht }}#phase)

## Vom Pixel zur Maske: wie aus dem Bild Zellen werden

[![Schneidematte mit einem grauen Zellbild, aus dem farbige Papierstücke ausgeschnitten sind]({{ bilder }}maske-titel.webp)]({{ maske }})

[**Vom Pixel zur Maske**]({{ maske }}) führt in 20 Kapiteln vom einzelnen Grauwert über Schwellwert, Kernel, Gaußfilter und Wasserscheide zum U-Net und zu Foundation Models.

Segmentieren heißt ausschneiden, deshalb liegt alles auf einer Schneidematte. Grauer Druck ist gemessen oder gerechnet, farbiges Papier ist entschieden, gestrichelte Linien zeigen, wo geschnitten wird. Die Zellbilder sind künstlich erzeugt, deshalb ist bei jedem Pixel bekannt, wozu es gehört. Die Filter und einige kleine, dafür gelernte Netze rechnen live im Browser. Wo ein Kapitel ein großes Modell nur im Kleinen nachbaut, steht das dabei.

[![Kapitel über einzelne Zellen: Pixel wandern entlang von Pfeilen zur Mitte ihres Zellkerns, daneben sechs getrennte Kerne]({{ bilder }}maske-zellen.webp)]({{ maske }}#instanzen)

## Womit anfangen?

- **Eine Frage aus dem Labor:** [Warum macht eine kleinere Lochblende das Bild schärfer und dunkler?]({{ licht }}#konfokal)
- **Ein Klassiker:** [Zwei Zellen berühren sich. Wie trennt die Wasserscheide sie?]({{ maske }}#wasserscheide)
- **Von vorn:** [Welle und Photon]({{ licht }}#licht) oder [Das Bild als Tabelle]({{ maske }}#pixel)

Jedes Kapitel hat Regler, eine kleine Aufgabe und eine Frage, die du beantwortest, bevor die Erklärung aufgeht. Am meisten siehst du auf einem großen Bildschirm.

## Was du wissen solltest

Beides sind Einführungen, kein Ersatz für ein Lehrbuch. Jedes Kapitel sagt selbst, wo sein Modell aufhört. Entstanden sind sie zusammen mit der KI Claude. Von außen fachlich geprüft hat sie noch niemand. Wenn du einen Fehler findest, melde ihn bitte bei [Strahlengang]({{ licht_code }}/issues) oder [Vom Pixel zur Maske]({{ maske_code }}/issues).

Die Idee, Physik als 3D-Buch mit Klappe und Vorhersagefrage zu zeigen, stammt von [Every Joule](https://iamtechartist.com/every-joule/) von Techartist. Code, Texte und Zeichnungen hier sind neu, eine Verbindung zu Techartist besteht nicht.

Der Code steht unter der MIT-Lizenz, Texte und Zeichnungen unter CC BY 4.0. Du darfst beides also auch im Unterricht verwenden, wenn du die Quelle nennst.
