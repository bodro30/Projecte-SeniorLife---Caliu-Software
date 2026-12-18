# SeniorLife · Caliu Software

Projecte final d'Enginyeria del Programari (UAB 2026-2027).

**Equip:** Marçal Bodro (Scrum Master), Alan Farré (Product Owner), Oriol Xifra i Mateu Ventura.

## Estructura del repositori

```
.
├── memoria/                 Text de la memòria, un fitxer .md per pregunta
│   └── entrega1/            Lliurament del 4 de desembre (preguntes 1 a 5)
├── diagrames/
│   ├── drawio/              Fitxers editables (draw.io)
│   └── png/                 Imatges que fa servir la memòria
└── scrum/                   Actes de les reunions (kick-off, plannings, review i retrospectiva)
```
https://trello.com/b/SpL9PBQo/seniorlife-caliu-software

## Memòria

**Memòria completa (P1 a P9):** [memoria/README.md](memoria/README.md) · Versió en PDF: [Memoria_SeniorLife_v2.0.pdf](memoria/Memoria_SeniorLife_v2.0.pdf)

| Pregunta | Fitxer |
|---|---|
| P1 i P2. Requisits no funcionals i funcionals | [Preguntes1_Preguntes2.pdf](memoria/entrega1/Preguntes1_Preguntes2.pdf) |
| P3. Conflictes i dependències entre requisits | [seniorlife-3a-3b.md](memoria/entrega1/seniorlife-3a-3b.md) |
| P4. Llista de casos d'ús | [04_casos_us.md](memoria/04_casos_us.md) |
| P5. Diagrames de casos d'ús i DCUS | [05_dcus.md](memoria/05_dcus.md) |
| P6a. CU05 (activitat) | [06a_CU05.md](memoria/06a_CU05.md) |
| P6b i P7a. CU14 (activitat i seqüència) | [06b_07a_CU14.md](memoria/06b_07a_CU14.md) |
| P7b. CU09 i CU10 (seqüència) | [07b_CU09.md](memoria/07b_CU09.md) |
| P8. Diagrama de classes de la xarxa social | [08_classes_xarxa_social.md](memoria/08_classes_xarxa_social.md) |
| P9. Diagrama de classes de salut i IoT | [09_classes_salut.md](memoria/09_classes_salut.md) |

## Diagrames

| Diagrama | Editable | Imatge |
|---|---|---|
| Casos d'ús (general) | [05_dcus.drawio](diagrames/drawio/05_dcus.drawio) | [05_dcus.png](diagrames/png/05_dcus.png) |
| Casos d'ús: xarxa social | [UCD1_xarxa_social.drawio](diagrames/drawio/UCD1_xarxa_social.drawio) | [UCD1_xarxa_social.png](diagrames/png/UCD1_xarxa_social.png) |
| Casos d'ús: registre mèdic | [UCD2_registre_medic.drawio](diagrames/drawio/UCD2_registre_medic.drawio) | [UCD2_registre_medic.png](diagrames/png/UCD2_registre_medic.png) |
| Casos d'ús: monitoratge i alertes | [UCD3_monitoratge_alertes.drawio](diagrames/drawio/UCD3_monitoratge_alertes.drawio) | [UCD3_monitoratge_alertes.png](diagrames/png/UCD3_monitoratge_alertes.png) |
| Activitat: CU05 registre mèdic | [AD_CU05_registre_medic.drawio](diagrames/drawio/AD_CU05_registre_medic.drawio) | [AD_CU05_registre_medic.png](diagrames/png/AD_CU05_registre_medic.png) |
| Activitat: CU14 alerta de salut | [AD_CU14_alerta_salut.drawio](diagrames/drawio/AD_CU14_alerta_salut.drawio) | [AD_CU14_alerta_salut.png](diagrames/png/AD_CU14_alerta_salut.png) |
| Seqüència: CU14 alerta de salut | [SD_CU14_alerta_salut.drawio](diagrames/drawio/SD_CU14_alerta_salut.drawio) | [SD_CU14_alerta_salut.png](diagrames/png/SD_CU14_alerta_salut.png) |
| Seqüència: CU09 desactivar paràmetre | [SD_CU09_desactivar_parametre.drawio](diagrames/drawio/SD_CU09_desactivar_parametre.drawio) | [SD_CU09_desactivar_parametre.png](diagrames/png/SD_CU09_desactivar_parametre.png) |
| Seqüència: CU10 consultar monitoratge | [SD_CU10_consultar_monitoratge.drawio](diagrames/drawio/SD_CU10_consultar_monitoratge.drawio) | [SD_CU10_consultar_monitoratge.png](diagrames/png/SD_CU10_consultar_monitoratge.png) |
| Classes: xarxa social (P8) | [CD_xarxa_social.drawio](diagrames/drawio/CD_xarxa_social.drawio) | [CD_xarxa_social.png](diagrames/png/CD_xarxa_social.png) |
| Classes: salut i IoT (P9) | [CD_salut_iot.drawio](diagrames/drawio/CD_salut_iot.drawio) | [CD_salut_iot.png](diagrames/png/CD_salut_iot.png) |

Quan pugeu un diagrama nou, poseu el `.drawio` a `diagrames/drawio/` i el `.png` a `diagrames/png/`, amb el mateix nom. Des dels `.md` de `memoria/`, enllaceu la imatge amb `../diagrames/png/NOM.png`.
