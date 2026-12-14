# 7.x. CU09 – Gestionar o assignar una cita o revisió mèdica (inclou CU10)

*Esborrany per a la P7b · Oriol Xifra · 14/12/2026*

Fitxers: `CU09_gestionar_cita.png` / `.svg` / `.puml` (diagrama principal) i `CU10_sollicitar_cita.png` / `.svg` / `.puml` (interacció referenciada).

## Per què aquest cas d'ús

El CU09 és el cas d'ús del Personal mèdic que tanca el cercle del registre mèdic: al CU01 (alternatiu A3) el professional pot demanar més proves o una nova revisió, i al CU01 fase 1 la persona gran ja reserva una cita. El CU09 mostra la mateixa gestió des del costat del metge. A més, inclou el CU10 (Sol·licitar una cita o revisió mèdica): per assignar una cita sempre cal una sol·licitud associada al pacient, i aquest comportament es reutilitza amb un fragment `ref`.

## Participants (3 capes + actors), seguint la notació de 7.1–7.3

* **Actors:** Personal mèdic (actor principal que inicia el cas d'ús) i Persona gran (actor de suport que rep l'avís de la cita).
* **Comunicació (interfície / pantalla):** `interf_gestio_cites` (pantalles del metge: pacients, franges i confirmacions) i `interf_notificacions` (punt per on l'avís arriba a la persona gran).
* **Control:** `gestor_cites` (coordina tot el flux; control centralitzat en forma de "forqueta", com `gestor_registre_medic` al CU01).
* **Entitat:** `registre_medic` (pacients assignats, estat i consentiment), `sollicitud_cita` (motiu, tipus i franja preferida), `agenda_medica` (franges lliures del metge) i `cita` (es crea quan s'assigna).

## Seqüència

1. **Selecció del pacient:** el metge entra a la gestió de cites, el sistema llista els pacients que té assignats (consulta a `registre_medic`) i el metge en tria un.
2. **Comprovació del registre (alt, error E1):** si el pacient no té registre mèdic actiu o no ha donat consentiment, es mostra un error i s'acaba. Això respecta la dependència de l'exercici 3b i el requisit de privacitat (RGPD).
3. **Inclusió del CU10 (ref):** s'obté la sol·licitud de cita del pacient. El diagrama `sd CU10` mostra el detall: si ja n'hi ha una de pendent (feta per la persona gran o un familiar) es recupera; si no, el sol·licitant n'omple una de nova (motiu, tipus presencial/virtual i franja preferida) i es crea l'objecte `sollicitud_cita`.
4. **Consulta d'agenda:** el control demana a `agenda_medica` les franges lliures que encaixen amb la preferència.
5. **Assignació (alt niat):**
   * *Hi ha franges:* el metge en tria una, es reserva a l'agenda i, si la reserva és correcta, es crea la `cita`, la sol·licitud queda marcada com a assignada i s'avisa la persona gran.
   * *Error E2:* la franja s'ha ocupat entre la consulta i la reserva (concurrència); es demana triar-ne una altra.
   * *Alternatiu A1:* no hi ha cap franja; la sol·licitud queda pendent i s'informa el metge.

## Decisions que convé saber defensar

* **`ref` en lloc de copiar els missatges del CU10:** és la manera UML de representar un `<<include>>` en un diagrama de seqüència. Evita duplicar missatges i el CU10 es pot reutilitzar des d'altres casos d'ús (per exemple, quan la persona gran sol·licita una cita sola).
* **Actor genèric al `sd CU10` ("Sol·licitant"):** el CU10 l'inicia la persona gran o un familiar, però quan s'inclou dins del CU09 hi entra el personal mèdic. Per això l'actor del diagrama referenciat és genèric.
* **Errors amb `alt` i no amb `opt`:** cada error és una alternativa excloent del camí d'èxit, igual que l'alternatiu A4 del CU01 fase 1.
* **Reserva i creació separades:** primer es reserva la franja a `agenda_medica` i només després es crea la `cita`. Així es pot modelar l'error de concurrència sense deixar cites a mitges.
* **Notificació per una interfície pròpia:** l'actor Persona gran no parla directament amb el control. L'avís passa per `interf_notificacions`, i es manté la separació de capes.
* **Videoconferència fora d'abast:** com al CU01 fase 2, la videotrucada és un servei extern i aquí només es modela l'assignació de la cita.

## Pendent de confirmar amb l'equip

La memòria (versió 2.5) només té el CU09 i el CU10 a la llista de l'exercici 4, sense DCUS. Per això els passos i els errors (E1, E2, A1) s'han deduït del nom dels casos d'ús i del CU01. Si l'equip els detalla en una DCUS, cal alinear-hi la numeració.
