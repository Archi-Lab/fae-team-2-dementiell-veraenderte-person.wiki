## Bezugsperson REST API

| Method | URI                                    | Action                                      |
|--------|----------------------------------------|---------------------------------------------|
| POST   | /dvps                                  | Lege eine DVP an                            |
| GET    | /dvps/{dvp-id}                         | Rufe DVP 'dvp-id' ab                        |
| PUT    | /dvps/{dvp-id}                         | Aktualisiere DVP 'dvp-id'                   |
| DELETE | /dvps/{dvp-id}                         | Entferne DVP 'dvp-id' aus Datenbank         |
| GET    | /dvps/{dvp-id}/abilities               | Zeige die Fähigkeiten von DVP 'dvp-id' an   |
| GET    | /abilities                             | Rufe eine Liste aller Fähigkeiten auf       |
| POST   | /dvps/{dvp-id}/abilities/{ab-id}       | DVP 'dvp-id' bekommt die Fähigkeit 'ab-id'  |
| DELETE | /dvps/{dvp-id}/abilities/{ab-id}       | DVP 'dvp-id' verliert die Fähigkeit 'ab-id' |
| GET    | /dvps/{dvp-id}/appoints                | Rufe Kalender von DVP 'dvp-id' ab           |
| POST   | /dvps/{dvp-id}/appoints                | Lege einen Termin für DVP 'dvp-id' an       |