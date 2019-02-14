## DVP REST API v04

[Änderungsentscheidungen im Decisionlog](https://github.com/Archi-Lab/fae-team-2/wiki/Decision-Log#01022019)

### Hypermedia Status Diagramm (DVP)

![REST_dvp_v04](https://github.com/Archi-Lab/fae-team-2-dementiell-veraenderte-person/wiki/resources/REST_dvp_v04.png)

### REST API Method Call Tabelle

| Method | URI                                    | Action                                      |
|--------|----------------------------------------|---------------------------------------------|
| POST   | /dvps                                  | Lege eine DVP an                            |
| GET    | /dvps/{dvp-id}                         | Rufe DVP 'dvp-id' ab                        |
| PUT    | /dvps/{dvp-id}                         | Aktualisiere DVP 'dvp-id'                   |
| DELETE | /dvps/{dvp-id}                         | Entferne DVP 'dvp-id' aus Datenbank         |

### Example Rest Body for POST and PUT

     {
         "vorname": {
             "vorname": "Petra"
         },
         "nachname": {
             "nachname": "Schmidt"
         },
         "alter": {
             "alter": 63
         },
         "geschlecht": "F",
         "einwilligung": {
             "text": "Ich bin hiermit einverstanden, dass.."
         },
         "bild": {
             "pfad": "Pfad"
         },
         "tracker": {
             "key": "c11430ed-5aad-3d98-84fb-00fbac3cb9e9"
         }
     }

## DVP REST API v03

[Änderungsentscheidungen im Decisionlog](https://github.com/Archi-Lab/fae-team-2/wiki/Decision-Log#21122018)

### Hypermedia Status Diagramm (DVP)

![REST_dvp_v03](https://github.com/Archi-Lab/fae-team-2-dementiell-veraenderte-person/wiki/resources/REST_dvp_v03.png)

### REST API Method Call Tabelle

| Method | URI                                    | Action                                      |
|--------|----------------------------------------|---------------------------------------------|
| POST   | /dvps                                  | Lege eine DVP an                            |
| GET    | /dvps/{dvp-id}                         | Rufe DVP 'dvp-id' ab                        |
| PUT    | /dvps/{dvp-id}                         | Aktualisiere DVP 'dvp-id'                   |
| DELETE | /dvps/{dvp-id}                         | Entferne DVP 'dvp-id' aus Datenbank         |
| GET    | /dvps/{dvp-id}/einwilligung            | Rufe Einwilligung von DVP 'dvp-id' ab       |
| POST   | /dvps/{dvp-id}/einwilligung            | Lege eine Einwilligung für DVP 'dvp-id' an  |
| DELETE | /dvps/{dvp-id}/einwilligung            | Entferne Einwilligung der DVP 'dvp-id'      |
| GET    | /dvps/{dvp-id}/bild                    | Rufe Bild von DVP 'dvp-id' ab               |
| POST   | /dvps/{dvp-id}/bild                    | Lege ein Bild für DVP 'dvp-id' an           |
| DELETE | /dvps/{dvp-id}/bild                    | Entferne Bild der DVP 'dvp-id'              |

## DVP REST API v02

[Änderungsentscheidungen im Decisionlog](https://github.com/Archi-Lab/fae-team-2/wiki/Decision-Log#2-iteration-rest-api)

### Hypermedia Status Diagramm (DVP)

![REST_dvp_v02](https://github.com/Archi-Lab/fae-team-2-dementiell-veraenderte-person/wiki/resources/REST_dvp_v02.png)

### REST API Method Call Tabelle

| Method | URI                                    | Action                                      |
|--------|----------------------------------------|---------------------------------------------|
| POST   | /dvps                                  | Lege eine DVP an                            |
| GET    | /dvps/{dvp-id}                         | Rufe DVP 'dvp-id' ab                        |
| PUT    | /dvps/{dvp-id}                         | Aktualisiere DVP 'dvp-id'                   |
| DELETE | /dvps/{dvp-id}                         | Entferne DVP 'dvp-id' aus Datenbank         |
| GET    | /dvps/{dvp-id}/consent                 | Rufe Einwilligung von DVP 'dvp-id' ab       |
| POST   | /dvps/{dvp-id}/consent                 | Lege eine Einwilligung für DVP 'dvp-id' an |
| DELETE | /dvps/{dvp-id}/consent                 | Entferne Einwilligung der DVP 'dvp-id'      |
| GET    | /dvps/{dvp-id}/picture                 | Rufe Bild von DVP 'dvp-id' ab               |
| POST   | /dvps/{dvp-id}/picture                 | Lege ein Bild für DVP 'dvp-id' an           |
| DELETE | /dvps/{dvp-id}/picture                 | Entferne Bild der DVP 'dvp-id'              |
| GET    | /dvps/{dvp-id}/incidents               | Rufe Ereignisprotokoll von DVP 'dvp-id' ab  |

## DVP REST API v01
Für den ersten Entwurf haben wir die Status und Übergänge unserer Geschäftsprozesse skizziert. Anschließend  wurden tabellarisch die Handlung detaillierter und vollständiger für alle Value Objects des Aggregats DVP beschrieben. Besonderheiten wie der Fähigkeiten-Link (/abilities) oder das Fehlen der DELETE und PUT Methoden für Ereignis- und Positionsprotokoll sind im [Decision Log](https://github.com/Archi-Lab/fae-team-2-dementiell-veraenderte-person/wiki/Decision-Log) näher erläutert.

### Hypermedia Status Diagramm (DVP)

![REST_API_processes](https://github.com/Archi-Lab/fae-team-2-dementiell-veraenderte-person/wiki/resources/REST_API_processes.png)

### REST API Method Call Tabelle

| Method | URI                                    | Action                                      |
|--------|----------------------------------------|---------------------------------------------|
| GET    | /dvps/create                | Rufe DVP-Erstellungs-Formular auf         |
| POST   | /dvps                                  | Lege eine DVP an                            |
| GET    | /dvps/{dvp-id}                         | Rufe DVP 'dvp-id' ab                        |
| GET    | /dvps/{dvp-id}/edit   | Rufe Editier-Formular für DVP 'dvp-id' auf     |
| PUT    | /dvps/{dvp-id}                         | Aktualisiere DVP 'dvp-id'                   |
| DELETE | /dvps/{dvp-id}                         | Entferne DVP 'dvp-id' aus Datenbank         |
| GET    | /dvps/{dvp-id}/abilities               | Zeige die Fähigkeiten von DVP 'dvp-id' an   |
| GET    | /abilities                             | Rufe eine Liste aller Fähigkeiten auf       |
| PUT| /dvps/{dvp-id}/abilities      | Fähigkeitenprofil der DVP 'dvp-id' wird aktualisiert  |
| DELETE | /dvps/{dvp-id}/abilities/{ab-id}       | DVP 'dvp-id' verliert die Fähigkeit 'ab-id' |
| GET    | /dvps/{dvp-id}/appoints                | Rufe Kalender von DVP 'dvp-id' ab           |
| GET    | /dvps/{dvp-id}/appoints/create                | Rufe Termin-Erstellungs-Formular auf         |
| POST   | /dvps/{dvp-id}/appoints                | Lege einen Termin für DVP 'dvp-id' an       |
| GET    | /dvps/{dvp-id}/appoints/{ap-id}        | Rufe Termin 'ap-id' von DVP 'dvp-id' ab     |
| GET    | /dvps/{dvp-id}/appoints/{ap-id}/edit   | Rufe Editier-Formular für Termin 'ap-id' auf     |
| PUT    | /dvps/{dvp-id}/appoints/{ap-id}        | Aktualisiere Termin 'ap-id' der DVP 'dvp-id'|
| DELETE | /dvps/{dvp-id}/appoints/{ap-id}        | Entferne Termin 'ap-id' der DVP 'dvp-id'    |
| GET    | /dvps/{dvp-id}/consent                 | Rufe Einwilligung von DVP 'dvp-id' ab       |
| GET    | /dvps/{dvp-id}/consent/create                | Rufe Einwilligungs-Erstellungs-Formular auf         |
| POST   | /dvps/{dvp-id}/consent                 | Lege eine Einwilligung für DVP 'dvp-id' an  |
| GET    | /dvps/{dvp-id}/consent/edit   | Rufe Editier-Formular für Einwilligung auf     |
| PUT    | /dvps/{dvp-id}/consent                 | Aktualisiere Einwilligung der DVP 'dvp-id'  |
| DELETE | /dvps/{dvp-id}/consent                 | Entferne Einwilligung der DVP 'dvp-id'      |
| GET    | /dvps/{dvp-id}/picture                 | Rufe Bild von DVP 'dvp-id' ab               |
| GET    | /dvps/{dvp-id}/picture/create                | Rufe Bild-Hochladen-Formular auf         |
| POST   | /dvps/{dvp-id}/picture                 | Lege ein Bild für DVP 'dvp-id' an           |
| PUT    | /dvps/{dvp-id}/picture                 | Aktualisiere Bild der DVP 'dvp-id'          |
| DELETE | /dvps/{dvp-id}/picture                 | Entferne Bild der DVP 'dvp-id'              |
| GET    | /dvps/{dvp-id}/incidents               | Rufe Ereignisprotokoll von DVP 'dvp-id' ab  |
| POST   | /dvps/{dvp-id}/incidents               | Lege ein Ereignis für DVP 'dvp-id' an       |
| GET    | /dvps/{dvp-id}/incidents/{in-id}       | Rufe Ereignis 'in-id' von DVP 'dvp-id' ab   |
| GET    | /dvps/{dvp-id}/positions               | Rufe Positionsdaten von DVP 'dvp-id' ab     |
| POST   | /dvps/{dvp-id}/positions               | Lege eine Position für DVP 'dvp-id' an      |
| GET    | /dvps/{dvp-id}/positions/{pos-id}      | Rufe Position 'pos-id' von DVP 'dvp-id' ab  |

