# SeniorLife · Caliu Software

**Enginyeria del Programari · UAB 2026-2027 · Projecte final de semestre**

> *"Caliu" és aquella escalfor de sentir-te acompanyat, que és justament el que vol aportar SeniorLife.*

## Equip

| Membre | Rol |
|---|---|
| Marçal Bodro | Scrum Master i coordinació de la memòria |
| Alan | Product Owner i requisits |
| Oriol | Requisits i model del domini |
| Mateu | Casos d'ús i diagrames |

**Metodologia:** Scrum, amb sprints curts i tauler de tasques a Trello.

## Control de versions

| Versió | Data | Autor | Canvis |
|---|---|---|---|
| 1.0 | 04/12/2026 | Caliu Software | Entrega 1: preguntes 1 a 5 |
| 1.1 | 08/12/2026 | Caliu Software | P5: tres diagrames de casos d'ús amb generalització d'actors |

## Índex

1. [Requisits no funcionals](#pregunta-1-requisits-no-funcionals)
2. [Requisits funcionals (històries d'usuari)](#pregunta-2-requisits-funcionals-històries-dusuari)
3. [Conflictes i dependències entre requisits](#pregunta-3-conflictes-i-dependències-entre-requisits)
4. [Llista de casos d'ús](#pregunta-4-llista-de-casos-dús)
5. [Diagrames de casos d'ús i DCUS](#pregunta-5-diagrames-de-casos-dús-i-dcus)

---

## Pregunta 1. Requisits no funcionals

Els tres requisits cobreixen la usabilitat per a gent gran, la plataforma on s'executa l'app i la protecció de dades mèdiques. El tipus segueix la classificació de Volere: usabilitat, rendiment, operacional i d'entorn, manteniment, seguretat, cultural i polític, i legal.

### RNF1. Usabilitat per a persones grans

| | |
|---|---|
| **Requisit** | Les accions principals han de ser fàcils d'aprendre i ràpides d'executar per a persones de més de 70 anys. |
| **Descripció** | Després d'una breu explicació, l'usuari ha de recordar com fer les accions principals (per exemple, iniciar una videotrucada) i completar-les en menys de 10 segons. La interfície ha de seguir les pautes WCAG per a dispositius mòbils per atendre la diversitat funcional pròpia de l'edat, incloent-hi la discapacitat visual. |
| **Tipus** | Usabilitat i humanitat (facilitat d'ús, d'aprenentatge i accessibilitat) |
| **Stakeholders** | Carla Qurban, Alejandra Popa, persones grans usuàries |

### RNF2. Tablet Android per a la gent gran i mòbil per a la resta

| | |
|---|---|
| **Requisit** | L'app de la persona gran s'ha d'executar en tablet Android, i la de la resta d'usuaris en smartphones iOS i Android. |
| **Descripció** | La persona gran disposarà d'una pantalla més gran que en faciliti l'ús. Familiars, voluntaris i personal mèdic han de poder fer servir l'app des del mòbil en qualsevol moment i lloc. |
| **Tipus** | Operacional i d'entorn (entorn físic i tecnològic on s'executa el producte) |
| **Stakeholders** | Alejandra Popa, Carla Qurban, persones grans usuàries |

### RNF3. Confidencialitat de dades personals i mèdiques

| | |
|---|---|
| **Requisit** | El sistema ha de complir el RGPD de nivell alt i no cedir cap dada personal o mèdica sense el consentiment explícit de l'usuari. |
| **Descripció** | Les dades personals i mèdiques han de ser confidencials i només accessibles al personal mèdic assignat i a les persones que l'usuari autoritzi. L'usuari ha de donar consentiment explícit abans que comenci el monitoratge. |
| **Tipus** | Seguretat (confidencialitat i privacitat), amb una component legal (RGPD) |
| **Stakeholders** | Alejandra Popa, Carla Qurban, Antonio Garcia, Pascual Peña, persones grans usuàries |

El RNF2 es fa servir a la pregunta 3a, perquè l'Antonio vol fer servir l'app en qualsevol dispositiu. El RNF3 es fa servir a la 3b, perquè el monitoratge depèn del consentiment.

---

## Pregunta 2. Requisits funcionals (històries d'usuari)

Les quatre històries cobreixen la comunicació social, el registre mèdic, el seguiment per part dels familiars i les estadístiques per al model de negoci.

| ID | Història d'usuari | Stakeholder d'origen |
|---|---|---|
| RF1 | Com a persona gran vull fer una videotrucada amb un familiar, un amic o un voluntari de la meva xarxa per tal de mantenir el contacte amb ells i sentir-me menys sola. | Carla Qurban |
| RF2 | Com a persona gran vull completar el registre mèdic (formulari, medicació actual i cita de videoconferència amb el personal mèdic) per tal que em puguin monitoritzar la salut des de casa. | Carla Qurban, Pascual Peña |
| RF3 | Com a familiar vull consultar l'activitat física, les hores de son i les constants que el personal mèdic ha configurat per monitoritzar per tal de saber com es troba la meva mare encara que ella no m'ho expliqui. | Antonio Garcia |
| RF4 | Com a director financer vull consultar estadístiques del temps d'ús per tipus d'usuari, de les funcionalitats més usades i de la interacció amb els anuncis per tal de portar els comptes de l'ONG i justificar noves subvencions. | Eduardo Gasch |

El RF4 enllaça amb el primer conflicte de la 3a (anuncis contra cap publicitat). El RF2 i el RF3 donen el segon cas de dependència de la 3b: el familiar només pot veure les constants si abans s'ha completat el registre mèdic i la persona gran ha donat el consentiment (RNF3).

---

## Pregunta 3. Conflictes i dependències entre requisits

### 3a. Conflictes entre requisits

#### Conflicte 1. Publicitat a l'aplicació

- **Eduardo Gasch, director financer.** El sistema ha de permetre consultar estadístiques sobre la interacció dels usuaris amb els anuncis (RF4).
- **Antonio Garcia, familiar d'una usuària potencial.** L'aplicació ha de funcionar sense publicitat perquè els anuncis distreuen de les funcions principals.

**Justificació.** Si l'absència de publicitat s'aplica a tota la plataforma, el sistema no tindrà interaccions amb anuncis per mesurar. Això impedeix obtenir les estadístiques que demana l'Eduardo.

#### Conflicte 2. Compatibilitat amb ordinadors

- **Alejandra Popa, responsable tècnica.** Proposa una aplicació per a tauletes Android per a les persones grans i una aplicació per a mòbils Android i iOS per a la resta d'usuaris (RNF2).
- **Antonio Garcia, familiar d'una usuària potencial.** Vol poder accedir a SeniorLife des de qualsevol dispositiu, inclosos PC i Mac, sense haver de comprar-ne un de nou.

**Justificació.** Si la llista de dispositius proposada per l'Alejandra defineix tot l'abast del projecte, els usuaris de PC i Mac no podran accedir a SeniorLife des dels seus ordinadors. Donar-hi accés requereix ampliar la compatibilitat prevista.

### 3b. Dependències entre requisits

#### Dependència 1. Cas d'ús «Notificar una alerta de salut» (CU14)

1. El sistema ha de permetre al personal mèdic configurar els llindars de les constants vitals que es monitoritzen.
2. El sistema ha de permetre al personal mèdic indicar qui ha de rebre els avisos.
3. Quan una mesura queda fora dels llindars establerts, el sistema ha de generar una alerta i enviar-la als destinataris corresponents.

**Justificació.** El tercer requisit depèn dels dos primers. El sistema necessita els llindars per determinar si ha de generar una alerta, i la configuració dels avisos per saber a qui l'ha d'enviar. Per exemple, si una mesura de freqüència cardíaca supera el màxim establert, el sistema avisa el personal mèdic i els familiars designats. Si l'alerta és crítica, també avisa els serveis d'emergència.

#### Dependència 2. Cas d'ús «Completar el registre mèdic» (CU05)

1. **RNF3.** La persona gran ha de donar consentiment explícit abans que comenci el monitoratge.
2. **RF2.** La persona gran ha de completar el registre mèdic, i el personal mèdic l'ha de validar.
3. **RF3.** El familiar ha de poder consultar les constants que el personal mèdic ha configurat.

**Justificació.** Cada requisit implica l'anterior. El familiar no pot consultar cap constant (RF3) si el personal mèdic no les ha configurat durant el registre mèdic (RF2). Al seu torn, el registre mèdic no es pot iniciar sense el consentiment explícit de la persona gran (RNF3).

---

## Pregunta 4. Llista de casos d'ús

### Actors

- **Persona gran**: usuari principal de SeniorLife (més de 70 anys). Fa servir l'app de tablet.
- **Familiar**: familiar proper que fa el seguiment de la persona gran des de l'app mòbil.
- **Personal mèdic**: metge o infermer assignat a l'usuari.
- **Wearable (dispositiu IoT)**: sensor que mesura les constants vitals de l'usuari.
- **Responsable financer de l'ONG**: consulta dades d'ús per portar els comptes.

### Casos d'ús

Tots els casos d'ús són a nivell d'objectiu d'usuari.

| ID | Cas d'ús | Actor iniciador |
|---|---|---|
| CU01 | Fer una videotrucada | Persona gran |
| CU02 | Enviar un missatge | Persona gran |
| CU03 | Cercar un grup d'interès | Persona gran |
| CU04 | Unir-se a un grup | Persona gran |
| CU05 | Completar el registre mèdic | Persona gran |
| CU06 | Concertar una cita mèdica | Persona gran |
| CU07 | Consultar la posologia | Persona gran |
| CU08 | Consultar la seva activitat física | Persona gran |
| CU09 | Desactivar un paràmetre de monitoratge | Persona gran |
| CU10 | Consultar qui el monitoritza | Persona gran |
| CU11 | Consultar les constants vitals d'un familiar | Familiar |
| CU12 | Subscriure's al pla prèmium | Familiar |
| CU13 | Modificar la posologia | Personal mèdic |
| CU14 | Notificar una alerta de salut | Wearable (dispositiu IoT) |
| CU15 | Consultar estadístiques d'ús | Responsable financer de l'ONG |

---

## Pregunta 5. Diagrames de casos d'ús i DCUS

Hem dividit el sistema en tres diagrames de casos d'ús, un per a cada àrea de SeniorLife: la xarxa social, el registre mèdic i la medicació, i el monitoratge amb les alertes. Entre els tres hi surten tots els casos d'ús de la pregunta 4.

Per simplificar els diagrames hem fet servir la **generalització d'actors**. Quan diversos actors comparteixen els mateixos casos d'ús, els hem agrupat en un actor abstracte (amb el nom en cursiva). Els actors fills hereten tots els casos d'ús del pare i només es connecten directament amb els casos d'ús que són exclusius seus:

- **Membre de la xarxa:** la persona gran, el familiar i el voluntari poden fer videotrucades i enviar missatges.
- **Personal mèdic:** el metge i l'infermer participen en el registre mèdic i consulten les constants, però només el metge pot modificar la posologia.
- **Receptor d'alertes:** el personal mèdic, el familiar (cuidador) i els serveis d'emergència poden rebre una alerta de salut.

![Diagrama de casos d'ús: xarxa social](../diagrames/png/UCD1_xarxa_social.png)

*Figura 1. Xarxa social*

![Diagrama de casos d'ús: registre mèdic i medicació](../diagrames/png/UCD2_registre_medic.png)

*Figura 2. Registre mèdic i medicació*

![Diagrama de casos d'ús: monitoratge i alertes](../diagrames/png/UCD3_monitoratge_alertes.png)

*Figura 3. Monitoratge i alertes*

Els fitxers editables (`.drawio`) són a la carpeta `diagrames/drawio/`.

### CU05. Completar el registre mèdic

| Camp | Descripció |
|---|---|
| Identificador | CU05 |
| Actor principal | Persona gran |
| Actors de suport | Personal mèdic, Familiar |
| Nivell | Objectiu d'usuari |
| Àmbit | Sistema SeniorLife |

**Escenari principal d'èxit**

1. La persona gran sol·licita activar la secció mèdica.
2. El sistema demana el consentiment explícit per al seguiment de les dades de salut, i la persona gran l'accepta.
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

**Escenaris alternatius**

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

### CU14. Notificar una alerta de salut

| Camp | Descripció |
|---|---|
| Identificador | CU14 |
| Actor principal | Wearable (dispositiu IoT) |
| Actors de suport | Personal mèdic, Familiar, Serveis d'emergència |
| Nivell | Objectiu d'usuari |
| Àmbit | Sistema SeniorLife |

**Escenari principal d'èxit**

1. El wearable envia al sistema una mesura d'una constant vital de la persona gran.
2. El sistema compara la mesura amb els llindars configurats pel personal mèdic per a aquesta constant.
3. El sistema detecta que la mesura és fora dels llindars i determina el nivell de risc de l'alerta.
4. El sistema truca automàticament al personal mèdic assignat i li envia un missatge descriptiu de l'alerta i una clau d'accés temporal a les dades de la persona gran, vàlida durant 24 hores.
5. El sistema truca automàticament als familiars designats com a contacte i els envia un missatge amb instruccions.
6. El sistema notifica a la persona gran que s'ha enviat una alerta i a qui.
7. El sistema registra l'alerta.

**Escenaris alternatius**

- **2a.** La persona gran ha desactivat el monitoratge d'aquesta constant (CU09):
  1. El sistema descarta la mesura i el cas d'ús acaba.
- **3a.** La mesura és dins dels llindars:
  1. El sistema registra la mesura i el cas d'ús acaba.
- **3b.** L'alerta es considera crítica:
  1. El sistema truca automàticament als serveis d'emergència i els envia el codi de la història clínica de la persona gran i si cal una ambulància.
  2. Continua al pas 4.

### CU09. Desactivar un paràmetre de monitoratge

| Camp | Descripció |
|---|---|
| Identificador | CU09 |
| Actor principal | Persona gran |
| Actors de suport | Personal mèdic, Familiar |
| Nivell | Objectiu d'usuari |
| Àmbit | Sistema SeniorLife |

**Escenari principal d'èxit**

1. La persona gran sol·licita veure els paràmetres que se li monitoritzen.
2. El sistema mostra els paràmetres monitoritzats i, per a cadascun, qui el segueix i des de quan.
3. La persona gran selecciona el paràmetre que vol desactivar.
4. El sistema li explica de forma senzilla què deixarà de controlar-se i li demana confirmació.
5. La persona gran confirma la desactivació.
6. El sistema deixa de monitoritzar el paràmetre i en desactiva les alertes.
7. El sistema notifica al personal mèdic i als familiars que el paràmetre s'ha desactivat.

**Escenaris alternatius**

- **3a.** La persona gran vol desactivar tot el monitoratge:
  1. El sistema selecciona tots els paràmetres.
  2. Continua al pas 4.
- **5a.** La persona gran no confirma la desactivació:
  1. El sistema manté el paràmetre actiu i el cas d'ús acaba.
