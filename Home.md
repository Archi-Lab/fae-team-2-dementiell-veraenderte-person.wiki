# Dementiell Veränderte Personen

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