In diesem Log werden wöchentlich die Gründe für die Architekturentscheidungen, die wir getroffen haben, dokumentiert.
## 09.11.2018
* Der Hauptverantwortliche wird als Aggregat und Entity aufgelöst und in noch nicht entschiedener Form in das Aggregat der Bezugsperson integriert.
* Die REST API wurde analog zum RESTbucks Beispiel von Oliver Drotbohm, bzw. spring.io, initial aufgestellt.
## 02.11.2018
* Einwilligung wurde in das Aggregat der DVP aufgenommen, da sie über die DVP referenziert werden kann und als aggregatloses Value-Object nicht DDD konform ist.
* Hauptverantwortlicher zu Aggregat umformuliert
## 26.10.2018
### 0. Iteration unserer Subdomäne
* Aggregat: DVP
* Aggregat: Bezugsperson
* Entity: Hauptverantwortlicher
* Value Object: Einwilligung