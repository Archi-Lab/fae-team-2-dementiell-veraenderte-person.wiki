# Events für die dementiell veränderte Person

## DVP Topic
![Events_AsI_Topic_Bezugsperson_v01](https://github.com/Archi-Lab/fae-team-2-dementiell-veraenderte-person/wiki/resources/events/Events_MS_DVP_Topic_DVP.png)
Event informiert über geänderte Daten zu einer DVP, wird von mehreren Microservices gebraucht.

## Entwicklungsstand

* Funktioniert
   * DVP wird gepublished bei creation event (dvp-created) und bei deletion event (dvp-deletion)
   * Der EventPublishingEntityListener sorgt dafür, dass die Nachrichten erst abgefeuert werden, NACHDEM in der Datenbank geschrieben wurde (@PrePersist, @PreRemove)
   * Objekte werden nun nicht mehr als String versendet, sondern unverändert losgeschickt (Explizit!)
* Funktioniert nicht
   * DVP update Event wird nicht gesendet (dvp-update) (@PreUpdate). Logger: 
      > INFO 1192 --- [askExecutor-108] d.t.k.f.m.i.e.i.DomainEventPublisher     : Received message to publish event for id 
