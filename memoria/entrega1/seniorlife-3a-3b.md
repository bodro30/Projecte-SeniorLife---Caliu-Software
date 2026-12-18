# SeniorLife · Conflictes i dependències entre requisits

## 3a. Conflictes entre requisits

### Publicitat a l’aplicació

- **Eduardo Gasch, director financer.** El sistema ha de permetre consultar estadístiques sobre la interacció dels usuaris amb els anuncis.
- **Antonio Garcia, familiar d’una usuària potencial.** L’aplicació ha de funcionar sense publicitat perquè els anuncis distreuen de les funcions principals.

**Justificació.** Si l’absència de publicitat s’aplica a tota la plataforma, el sistema no tindrà interaccions amb anuncis per mesurar. Això impedeix obtenir les estadístiques que demana l’Eduardo.

### Compatibilitat amb ordinadors

- **Alejandra Popa, responsable tècnica.** Proposa una aplicació per a tauletes Android per a les persones grans i una aplicació per a mòbils Android i iOS per a la resta d’usuaris.
- **Antonio Garcia, familiar d’una usuària potencial.** Vol poder accedir a SeniorLife des de qualsevol dispositiu, inclosos PC i Mac, sense haver de comprar-ne un de nou.

**Justificació.** Si la llista de dispositius proposada per l’Alejandra defineix tot l’abast del projecte, els usuaris de PC i Mac no podran accedir a SeniorLife des dels seus ordinadors. Donar-hi accés requereix ampliar la compatibilitat prevista.

## 3b. Dependència entre requisits

### Cas d’ús «Rebre una alerta de salut»

1. El sistema ha de permetre al personal mèdic configurar els llindars de les constants vitals que es monitoritzen.
2. El sistema ha de permetre al personal mèdic indicar qui ha de rebre els avisos.
3. Quan una mesura queda fora dels llindars establerts, el sistema ha de generar una alerta i enviar-la als destinataris corresponents.

**Justificació.** El tercer requisit depèn dels dos primers. El sistema necessita els llindars per determinar si ha de generar una alerta i la configuració dels avisos per saber a qui l’ha d’enviar. Per exemple, si una mesura de freqüència cardíaca supera el màxim establert, el sistema avisa el personal mèdic i els familiars designats. Si l’alerta és crítica, també avisa els serveis d’emergència.
