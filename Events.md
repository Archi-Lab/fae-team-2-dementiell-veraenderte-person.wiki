# Events für die dementiell veränderte Person

## DVP Topic
![Events_AsI_Topic_Bezugsperson_v01](https://github.com/Archi-Lab/fae-team-2-dementiell-veraenderte-person/wiki/resources/events/Events_MS_DVP_Topic_DVP.png)
Event informiert über geänderte Daten zu einer DVP, wird von mehreren Microservices gebraucht.

## Topic Element

      {
        "payload": {
          "vorname": {
            "vorname": "Karla"
          },
          "nachname": {
            "nachname": "Kolumna"
          },
          "alter": {
            "alter": 65
          },
          "geschlecht": "F",
          "id": "d7351d9a-9965-4335-a324-77aaf0a8af41",
          "version": 0,
          "einwilligung": {
            "text": "Brauchte ich nie!"
          },
          "bild": {
            "pfad": "Pfad"
          },
          "tracker": {
            "key": "1df2d81d-c7d0-3981-9049-45af8f76fb6a"
          },
          "aggregateName": "dvp"
        },
        "id": "f2a1be6e-abd3-4b15-9aed-1ec246076272",
        "time": "2019-01-08T19:33:27.133209Z",
        "type": "dvp-created",
        "version": 0,
        "key": "d7351d9a-9965-4335-a324-77aaf0a8af41"
      }

## Entwicklungsstand

* Funktioniert
   * DVP wird gepublished bei creation event (dvp-created) und bei deletion event (dvp-deletion)
   * Der EventPublishingEntityListener sorgt dafür, dass die Nachrichten erst abgefeuert werden, NACHDEM in der Datenbank geschrieben wurde (@PrePersist, @PreRemove)
   * Objekte werden nun nicht mehr als String versendet, sondern unverändert losgeschickt (Explizit!)
* Funktioniert nicht
   * DVP update Event wird nicht gesendet (dvp-update) (@PreUpdate). Logger: 
      > INFO 1192 --- [askExecutor-108] d.t.k.f.m.i.e.i.DomainEventPublisher     : Received message to publish event for id 
