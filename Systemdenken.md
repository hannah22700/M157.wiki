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