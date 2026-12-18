# 5. Diagrames de casos d'ús i DCUS

Hem dividit el sistema en tres diagrames de casos d'ús i hem fet servir la generalització d'actors (actors abstractes en cursiva) per agrupar els actors que comparteixen casos d'ús.

![Diagrama de casos d'ús: xarxa social](../diagrames/png/UCD1_xarxa_social.png)

![Diagrama de casos d'ús: registre mèdic i medicació](../diagrames/png/UCD2_registre_medic.png)

![Diagrama de casos d'ús: monitoratge i alertes](../diagrames/png/UCD3_monitoratge_alertes.png)

## CU05 – Completar el registre mèdic

| Camp | Descripció |
|---|---|
| Identificador | CU05 |
| Actor principal | Persona gran |
| Actors de suport | Personal mèdic, Familiar |
| Nivell | Objectiu d'usuari |
| Àmbit | Sistema SeniorLife |

### Escenari principal d'èxit

1. La persona gran sol·licita activar la secció mèdica.
2. El sistema demana el consentiment explícit per al seguiment de les dades de salut i la persona gran l'accepta.
3. El sistema mostra el formulari de registre mèdic.
4. La persona gran omple el formulari amb la seva condició mèdica (malalties conegudes i historial).
5. La persona gran introdueix la medicació que pren actualment.
6. El sistema mostra les dates disponibles per a la videotrucada de revisió.
7. La persona gran tria una data.
8. El sistema confirma la cita a la persona gran i al personal mèdic.
9. En la data triada, el personal mèdic inicia la videotrucada amb la persona gran.
10. El personal mèdic revisa i valida les dades del formulari i la medicació.
11. El personal mèdic configura els paràmetres a monitoritzar amb els wearables i les persones a avisar en cas d'alarma.
12. El personal mèdic revisa el resum del perfil mèdic i el valida.
13. El sistema dona d'alta el perfil mèdic i activa les alertes de monitoratge.

### Escenaris alternatius

- **2a.** La persona gran no dona el consentiment:
  1. El sistema no activa la secció mèdica i el cas d'ús acaba.
- **4a.** Un familiar omple el formulari i la medicació en nom de la persona gran:
  1. Continua al pas 6.
- **10a.** El personal mèdic considera que no té prou informació:
  1. Fa a la persona gran les preguntes que consideri necessàries.
  2. Introdueix les noves dades al sistema.
  3. Torna al pas 10.
- **10b.** El personal mèdic considera que cal canviar la posologia:
  1. Modifica la posologia a l'aplicació.
  2. Valida les alertes de medicació.
  3. Continua al pas 11.
- **12a.** El personal mèdic considera que calen més informació o proves:
  1. Valida el perfil mèdic bàsic i demana a la persona gran que concerti una cita (CU06).
  2. Continua al pas 13.


## CU14 – Notificar una alerta de salut

| Camp | Descripció |
|---|---|
| Identificador | CU14 |
| Actor principal | Wearable (dispositiu IoT) |
| Actors de suport | Personal mèdic, Familiar, Serveis d'emergència |
| Nivell | Objectiu d'usuari |
| Àmbit | Sistema SeniorLife |

### Escenari principal d'èxit

1. El wearable envia al sistema una mesura d'una constant vital de la persona gran.
2. El sistema compara la mesura amb els llindars configurats pel personal mèdic per a aquesta constant.
3. El sistema detecta que la mesura és fora dels llindars i determina el nivell de risc de l'alerta.
4. El sistema truca automàticament al personal mèdic assignat i li envia un missatge descriptiu de l'alerta i una clau d'accés temporal a les dades de la persona gran, vàlida durant 24 hores.
5. El sistema truca automàticament als familiars designats com a contacte i els envia un missatge amb instruccions.
6. El sistema notifica a la persona gran que s'ha enviat una alerta i a qui.
7. El sistema registra l'alerta.

### Escenaris alternatius

- **2a.** La persona gran ha desactivat el monitoratge d'aquesta constant (CU09):
  1. El sistema descarta la mesura i el cas d'ús acaba.
- **3a.** La mesura és dins dels llindars:
  1. El sistema registra la mesura i el cas d'ús acaba.
- **3b.** L'alerta es considera crítica:
  1. El sistema truca automàticament als serveis d'emergència i els envia el codi de la història clínica de la persona gran i si cal una ambulància.
  2. Continua al pas 4.


## CU09 – Desactivar un paràmetre de monitoratge

| Camp | Descripció |
|---|---|
| Identificador | CU09 |
| Actor principal | Persona gran |
| Actors de suport | Personal mèdic, Familiar |
| Nivell | Objectiu d'usuari |
| Àmbit | Sistema SeniorLife |

### Escenari principal d'èxit

1. La persona gran sol·licita veure els paràmetres que se li monitoritzen.
2. El sistema mostra els paràmetres monitoritzats i, per a cadascun, qui el segueix i des de quan.
3. La persona gran selecciona el paràmetre que vol desactivar.
4. El sistema li explica de forma senzilla què deixarà de controlar-se i li demana confirmació.
5. La persona gran confirma la desactivació.
6. El sistema deixa de monitoritzar el paràmetre i en desactiva les alertes.
7. El sistema notifica al personal mèdic i als familiars que el paràmetre s'ha desactivat.

### Escenaris alternatius

- **3a.** La persona gran vol desactivar tot el monitoratge:
  1. El sistema selecciona tots els paràmetres.
  2. Continua al pas 4.
- **5a.** La persona gran no confirma la desactivació:
  1. El sistema manté el paràmetre actiu i el cas d'ús acaba.
