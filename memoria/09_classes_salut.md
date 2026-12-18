## Pregunta 9. Diagrama de classes: salut i dispositius IoT

Les classes ConstantVital, Llindar i Alerta tenen els mateixos noms que als diagrames de seqüència del CU09, el CU10 i el CU14. Usuari i el tipus Data vénen de la pregunta 8, i per això es mostren sense detall.

Hem pres aquestes decisions:

- **Cada constant vital és d'un sol usuari.** El metge configura els llindars i les alertes de cada pacient (CU05), i l'alerta als serveis d'urgència porta el codi de la història clínica de l'usuari. Per això el nom de la constant és únic dins de cada usuari, i no a tot el sistema.
- **Alerta és una classe abstracta** amb tres subclasses, una per tipus d'alerta. La generalització és completa i disjunta: tota alerta és d'un dels tres tipus i només d'un.
- **La mesura i l'alerta guarden la data i l'hora.** A l'alerta li cal per distingir-ne dues del mateix telèfon i la mateixa constant. Com que el tipus Data de la pregunta 8 no té hora, hem afegit el tipus DataHora, que el reutilitza.

![Diagrama de classes: salut i dispositius IoT](../diagrames/png/CD_salut_iot.png)

*Figura 10. Diagrama de classes de salut i dispositius IoT*

### Claus

| Classe | Clau |
|---|---|
| ConstantVital | Usuari + nom |
| DispositiuIoT | numSerie |
| Mesura | DispositiuIoT + ConstantVital + dataHora |
| Llindar | ConstantVital + nom |
| Alerta | ConstantVital + dataHora + telefonContacte |

### Restriccions d'integritat textuals

1. Una mesura només pot ser d'una constant vital que monitoritzi el dispositiu que la pren.
2. A cada llindar, el nivell mínim ha de ser més petit que el màxim.
3. Les unitats dels llindars d'una constant vital han de coincidir amb les de les seves mesures.
4. Una alerta als serveis d'urgència sempre té nivell de risc alt.
5. La clau d'accés temporal d'una alerta al personal mèdic només és vàlida durant les 24 hores posteriors a l'enviament de l'alerta.
6. Les dates segueixen el format de la pregunta 8 (dia i any enters, mes amb les tres primeres lletres i zona horària). L'hora va de 0 a 23 i els minuts, de 0 a 59.
