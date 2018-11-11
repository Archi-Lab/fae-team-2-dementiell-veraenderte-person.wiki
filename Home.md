# Dementiell Veränderte Personen

### Willkommen im Wiki von Team 2

## Teammitglieder
* Lukas Büscher
* Leonie Kallabis
* Jannis Malte Möller
* Jörn Richter
* Maximilian Simon

## Domänenbeschreibung
Zu unserer Domäne gehört zentral die Demenziell Veränderte Person (_kurz "DVP", siehe Ubiquitous Language_) mitsamt zugehörigen Services. Dies schließt auch die Pflege der Befugnisse und Fähigkeiten der DVP sowie die Verwaltung von Kalenderfunktionen mit ein. Darüber hinaus zählt auch die assozierte Instanz (_kurz "ASI", siehe Ubiquitous Language_) zu unserer Domäne. Zu den asIs zählen sowohl Bezugspersonen wie Pfleger und Angehörige als auch der mit Administrationsbefugnissen ausgestattete Hauptverantwortliche. 

## Use Cases
* Demenziell veränderte Person (DVP) anlegen, ändern, löschen (_siehe Lastenheft, I2_UC12,13,16_)
* Einwilligung(en) verwalten
* Fähigkeiten der DVP verwalten
* Kalendereinträge für DVP verwalten (Arztbesuche, ...)
* ändern, löschen, anzeigen, freischalten, sperren (_siehe Lastenheft, I2_UC08-11,14_)
* Bezugsperson (eingeschränkten) Zugriff auf Einwilligungsdaten der DVP erteilen
* Profil-Self-Services für Bezugspersonen (Username/Passwort ändern)
* Einwilligungsdaten der DVP abfragen
* DVP in einer Pflegeheim-Organisation einem Team zuordnen

## 0. Iteration
Initiale Projekterstellung des Aggregats der "Dementiell Veränderten"

[DVP_IMG](https://drive.google.com/open?id=1_FlYblPJcDtjqIumcd_6pUyBgUWvPpZc)

### Building Blocks in Klassen umgesetzt:
* DVP - @Entity
* Bild - @Embeddable (used as @Embedded)
* Einwilligung - @Embeddable (used as @Embedded)
* Ereignis - @Embeddable (used as @ElementCollection)
* Faehigkeit - @Embeddable (used as @ElementCollection)
* Kalendereintrag - @Embeddable (used as @ElementCollection)
* Position - @Embeddable (used as @ElementCollection)

### Unit Tests
..für CRUD Operationen