### Grundlagen 
- Systemdenken ist die Betrachtung von relaen oder gedachten *Systemen* welche aus *Elementen*, *Beziehungen* und eiener *Systemgrenze* besteht
- Ein System ist im Prinzip alles was aus mehreren Teilen besteht welche eine Beziehung zueinadner haben, es ist nicht möglich ein Teil zu entfernen ohne das es Auswirkungen auf das System hat

### Elemente

- Komponetenten eines Systemes welche nicht weiter aufgeteilt werden
- Stehen in oft in eienr wechselseitigen Abhängikeit zueinander

### Beziehungen
- Beziehungen entstehen dadurch das die Elemente einander irgendwie zugeordnet werden 

### Struktur 
- Die Struktur bezeichnet das Muster/die Form der Bezihungen und Elemente eiens Systems
-  Beispiel für die grafische Darstellung von Strukturen:
   -  Bubble Chart

### Systemabgrenzung 
- Für jedes Element wird entschieden ob es zum System gheört oder nicht 
- Elemente welche nicht zum System gehören aber in Beziehung dazu stehen nenntman
  - Systemkontext
  - Systemumwelt
- 
### Systemhirarchie
- Dient zur Reduzierung der komplexität
- System wird aufgeteilt in Subsysteme/Untersysteme
- Subsysteme werden als Blackbox betrachtet

  >Blackbox:     
  >Funktionalität des Systems wird als ganzes betrachtet ohne auf genaue Funktionisweise einzugehen      
  >Dient ebenfalls zur Reduzierung der Komplexität
      
  >Whitebox:
  >Innere Struktur des Systems ist von Interesse/muss berücksichtigt werden

  
### Modularisierung
- Aufteilung eines Systems in seine Teile
- Teile stellen dabei Blackboxen dar
  - Stellen Infomationen nicht zur Verfügung oder nur über bestimmte Schnittstellen
- Vorteile
  - Niedrigere Konsten (Module aus anderen Systemen könne wiederverwendet werden)
  - Einfachere Reperatur durc hAustausch fehlerhafter Module
  - Varation in dem gleiche Module anders kombiniert werden

### Teilsysteme 
- Eine Art Filter in der nur ein bestimmter Aspekt des Systems betrachtet wird 
  
### Modellierung 
- abgebildete Strukturen können erforscht werden 
- Abstraktion der Realität

### Vorgehen bei der Systemanalyse 
- Konstruieren eines Modells eine Systemes als Blackbox
- Im weiteren Verlauf wird BLackbox verfeinert
- Elemente und Schnittstellen bestimmen
- Mit der "vereinfachten Version" des Systems(Modell) können Aussage über dessen Funktionsweise gemacht werden  

### Problem
- Ein Problem ist eien Differenz zwischen dem Ist und Soll Zustand eines Systems
- Problemfeld: Ist das System in den Problemzusammenhänge untersucht werden
- Lösungsystem: Ergebniss der Problemananlyse
- Zu Beginn der Analyse steht das Problemfeld und später das Lösungssystem im Vordergrund 
- Starten sollte man eine Problemanalyse mit Fragen nach Wirkungen innerhalb des Problemfelds
- Für die Lösung eines Problemes sollten folgendde Dinge beachtet werden
  - Anwendung des Systemhierarchischen Denken
    - Schnittstellen bestimmen
    - Lösungselemente als Blackboxen betrachten
    - Tiefere Stufen als Whiteboken betrachten 
  - Beachten der generellen Konstruktionsprinzipien
    - Modularer Aufbau: System bestehen aus **Teilsystemen**, für besser Übersicht
    - Minimierung von Schnittstellen: Teilsysteme sollte möglichst unabhängig voneinader entwickelt werden können
    - Piecemeal Engieerings: System sollte in kleinen Schritten geändert werden &rarr; Risioreduzierung

### Systemdenken im Unternehmen 
- Organisation ist Kontext des Applikationssystems
- Darstellungen eines Unternehmens als System
  - Organigramm
  - Unternehmensprozesse
  - Workflows

> Workflows: Vordefinierte Abfolge von Aktivitäten
> Darstellung wie Anwendungen in Arbeitsabläufe einer Organisation iengebunden werden können 
> Folgende Dinge müssen für einen Workflow definiert werden
> - Wer (Rolle)
> - Was (Aufgabe)
> - Wann (Ablauf)
> - Wie (System)

## System abgrenzen und grafisch darstellen
### SEUSAG Schema
#### S: Systemgrenze ziehen
- Was sind die Grenzen der Veränderungen des Systems?
- Grösse/Komplexität ermitteln
- Problem definieren
- Zu beachten:
  - Zu Beginn weite Grenze ziehen
  - Relevante Umsysteme bestimmen
  - Minimierung der Schnittstellen
  - Abstimmung mit dem Auftraggeber
- Optimale System Grenze:
<img src="https://github.com/hannah22700/M157/blob/master/opsys.jpg">

#### E: Einflussgrösse ermitteln
- Faktoren die nicht Lenkbar sind
  - Restriktionen:
    - verbindliche Vorgaben
    - Können negativ oder positiv sein
      - Negativ: Zwingende Verbote
      - Positiv: Zwingende Forderungen
  - Rahmenbedingungen
    - Relevante Sachverhalte welche nicht unmittelbar verändert werden können 
- Ziel ist es zu bestimme welchen Einfluss das Kräfte von aussen auf das Projekt haben
- Hilft bei Definition von Anforderungen
- Stakeholder bestimmen
#### U: Unter-/Teilsysteme identifizieren
- Strukturieren und verfeinern des Systems 
  - Schnittstellen minimieren
  - Vom Groben ins Detail arbeiten
  - Module abgrenzen (Wiederverwendung)
  - Nur so detailiert wie nötig
  - Mehr innere Beziehungen als äussere
  - Unter- und Teilsysteme so abgrenzen das fachliche Zusammenhängende Teile entstehen welche an Spezialisten Übertragen werden können
#### S: Schnittstellen identifizieren
- Unter und Teilsystem miteinander verknüpfen
- Jedes Unter- oder Teilsystem sollte überprüft werden wo es Schnittstellen braucht 
#### A: Analyse
- Unter/Teilsystem untersuchen und analysieren bis es keine Blackbox mehr ist 
- Man weiss was im System passiert, was gut läuft und was schlecht
- Hilfreich kann der Organistationswürfel sein
<img src="https://github.com/hannah22700/M157/blob/master/Organisationsw%C3%BCrfel.png">
  
#### G: Gemeinsamkeiten ermitteln
- wiederholende Ähnlichkeiten identifizieren (Strukturen)
- So können Redundanzen vermieden oder bewusst erluabt werden
- Geminsamkeiten sollten dokumentiert werden

### Resultate grafisch darstellen
- Dokumentation der Systemanalyse für bessere Verständlichkeit
- Darstellungstechniken:
  #### Bubble Chart
    - keine formalen Vorgaben
    - Anwendung
      - Erste Übersicht über ein System udn Systemabgrenzung
      - Für alle Arten von Systemen geeignet
      - Situationsanaly, Schwach-/Starstellen-Analyse, Ursache-Wirkungs-Vernetzung, Darstellung organsiatorisscher Abläufe
    - Beispiel:
      - <img src="https://github.com/hannah22700/M157/blob/master/bubblechart.png">
  #### Rich Picture
    - Detailierte visuelle Darstellung der ersten Erkundung des Problemfelds
    - System, Kontext und Systemumgebung werden mit eindeutigen grafischen Elementen visualisiert 
    - Anwendung:
      - Grafische Visualisierung der Problemdomäne
      - Einfach verständlich gut für Diskussion mit Stakeholdern
      - Kann Kommunikation vereinfachen
    - Beispiel
      - <img src="https://github.com/hannah22700/M157/blob/master/richpicture.png">
  #### Prozesslandkarte
    - Zeigt Geschäftsprozesse eines Unternehmens
    - Gibt Auskunft darüber Welche Aufgaben als Prozess organiseirt werden, wie Prozesse verknüpft sind und zu welcher kategorie sie gehören
    - Prozesse erden als Prozessketten dargestellt
    - Hierarchie wird durc hANordnung der Prozesse im Diagramm
    - Externe Gruppen werden als Kreise dargestellt
    - Anwendung:
      - Zeigt Prozessmodelierung auf oberster Abstraktionsebene
      - Macht als strategisches Instruem die Einbindung des Projekts in die Unternehmensarchitektur sichtbar
    - Beispiel:
      - <img src="https://github.com/hannah22700/M157/blob/master/process.png">
  #### Prozesskontextdiagramm
    - Ausschnitt einer Prozess Lnadkarte
    - Darstellung ist gleich wie Prozesslandkarte
    - Fokusiert auf einzelne Aspekte einer Prozess Landkarte
    - Anwendung:
       - Macht Verflechtung zwischen Prozessen sichtbar sichtbar
       - Kann zur Problemerkennung eingesetzt werden
     - Beispiel: 
       - <img src="https://github.com/hannah22700/M157/blob/master/process2.png">
  #### Ereignisliste
    - Stellt Prozessergebnisse in Beziehung zu den ursächliche Ereignissen
    - Anwendung:
       - Festhalten der Ziele des Systems die einfach verständlich ist
       - Kann für die Verdeutlichung der Funktionalität des Systems verwendet werden. 
    - Beispiel:
      - <img src="https://github.com/hannah22700/M157/blob/master/ereignis.png">
  #### Organigramm
    - Stellt Aufbau Organisation eines Unternehmen dar
    - Beziehungen stellen Unterstellungsverhältnisse dar
    - Anwendung:
      - Dokumentiert Zuständigkeiten in Unternhemen oder Projektorganisation
      - Kann Entscheidungsträger und Stakeholder sichtbar machen
  #### Geschäftsfunktionshierarchiediagramm (GFHD)
    - Verbindet Geschäftsfunktion mit Organisation eines Unternehmens
    - Ordnet Geschäftsfunktonen Geschftsbereichen zu 
    - Anwendung:
       - Überblick über Gliederung der Funktion
       - Zuordung der Funktionen zu Geschäftsbereichen
    - Beispiel:
       - <img src="https://github.com/hannah22700/M157/blob/master/funktion.png">
  #### ICT Landkarte 
    - Zeigt Menge aller System die in einem Unternehmen zum Einsatz kommen 
    - Anwendung:
       - Hilfsmittel für Situationsanalyse
       - Übersicht IT-Systeme und Applikationen
    - Beispiel:
       - <img src="https://github.com/hannah22700/M157/blob/master/ict.png">