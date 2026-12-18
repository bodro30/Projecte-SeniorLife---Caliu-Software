## Pregunta 8. Diagrama de classes: xarxa social

El diagrama recull la informació de l'entrevista amb la Carla i l'Alejandra: els usuaris, les seves xarxes socials, les persones que en formen part segons el seu rol, el personal sanitari i les visites. Les classes Usuari i el tipus Data són les que reutilitza el diagrama de classes de la pregunta 9.

Hem pres aquestes decisions:

- **Cada xarxa social és d'un sol usuari.** Un usuari té almenys una xarxa i en pot tenir més d'una, i cada xarxa està formada per una o més persones. Una mateixa persona pot formar part de diverses xarxes.
- **Persona és una classe abstracta** amb tres subclasses, una per rol: Familiar, Amic i PersonalSanitari. La generalització és completa i disjunta: tota persona de la xarxa té un d'aquests rols i només un.
- **PersonalSanitari també és abstracta**, amb les subclasses Metge i Infermer (completa i disjunta), els mateixos actors que fem servir a la pregunta 5. Tot el personal sanitari té un hospital o clínica de referència.
- **Visita és una classe i no una classe associativa**, perquè un usuari pot fer moltes visites amb la mateixa persona del personal sanitari. La prescripció de medicaments és opcional, perquè no totes les visites en generen.
- **El nombre de persones de la xarxa és un atribut derivat** (`/numPersones`). Es podria calcular cada vegada, però la Carla el vol guardar directament.
- **Les dates segueixen el format que demana l'Alejandra:** dia i any enters, mes amb les tres primeres lletres (l'enumeració Mes) i zona horària.

![Diagrama de classes: xarxa social](../diagrames/png/CD_xarxa_social.png)

*Figura 9. Diagrama de classes de la xarxa social*

### Claus

| Classe | Clau |
|---|---|
| Usuari | id |
| XarxaSocial | id |
| Persona | dni |
| Hospital | nom |
| Visita | Usuari + PersonalSanitari + data |

### Restriccions d'integritat textuals

1. L'identificador de l'usuari només pot contenir lletres i dígits.
2. L'atribut `numPersones` d'una xarxa social és igual al nombre de persones que la formen.
3. El personal sanitari ha de tenir almenys un telèfon de contacte.
4. La data de creació d'una xarxa social no pot ser anterior a la data de registre del seu usuari.
5. Una visita només es pot fer amb personal sanitari que formi part d'alguna de les xarxes socials de l'usuari, i la seva data no pot ser anterior a la data de registre de l'usuari.
6. La data de naixement d'un familiar o d'un amic ha de ser anterior a la data actual.
7. A les dates, el dia ha de ser vàlid per al mes (de 1 a 28, 29, 30 o 31) i la zona horària ha de ser un indicatiu vàlid (per exemple, UTC+1).
