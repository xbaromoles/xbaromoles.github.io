# Portfoli de Xavi Baró: document de traspàs

Llegeix aquest document sencer abans de fer res. Recull tot el que s'ha decidit a la primera conversa (web + PDF). L'objectiu de la conversa nova és **provar una web alternativa** per veure com queda, sense tocar la que ja està publicada.

---

## 1. Qui és i com treballar amb ell

- **Xavi Baró**, estudiant de 3r del Grau en Disseny i Innovació a **ELISAVA** (Barcelona). És d'**Andorra**.
- Disciplina: **disseny de producte i mobiliari**. Li interessen els materials honestos (fusta, pedra, formigó, acer), l'arquitectura sòbria i la precisió del disseny d'automoció. Treballa amb les mans: maquetes, prototips a taller, fotografia.
- Parla en **català** (de vegades castellà). Respon-li en català, proper i concís.
- Vol que actuïs com a **director creatiu**: pensa com vendre cada projecte, no copiïs i enganxis textos.
- Instrucció permanent: **el que es canvia en un projecte s'ha de replicar, adaptat, als altres projectes**.

## 2. On és tot

| Què | On |
|---|---|
| Web actual (publicada) | https://xbaromoles.github.io (aquest repositori, `index.html`) |
| Còpia a Claude (artifact) | https://claude.ai/artifact/BCfo3gGKgxUg63hpkxYbC8 (no l'actualitzis per a la prova) |
| Imatges que fa servir la web | `img/` |
| Imatges de Tanit no fetes servir | `recursos/img-extra/` |
| Tipografies | `fonts/` (Elisava Sans Regular, Bold, BoldItalic) |
| three.js (per al 3D) | `js/three.min.js` (r128) |
| PDF del portfoli i el seu codi | `recursos/pdf/` (`portfoli.html` es converteix en PDF amb Playwright, 1920×1080 per pàgina) |
| Normes ELISAVA del portfoli | `recursos/NORMES_PORTFOLI.md` |
| Referents de webs de dissenyadors | `recursos/REFERENTS.md` + captures a `recursos/referents/` |

**Per a la web nova:** fes-la en una carpeta a part, per exemple `v2/index.html` (es veurà a https://xbaromoles.github.io/v2/), i reutilitza `../img/`, `../fonts/`, `../js/`. **No sobreescriguis l'`index.html` de l'arrel** si ell no ho demana.

GitHub Pages està activat a la branca `main`, carpeta arrel. Fes commit i push a `main` i en un parell de minuts es veu publicat.

## 3. Identitat visual actual (la pots canviar a la prova, però és el punt de partida)

- Colors: os `#e8e3da`, tinta `#101010`, negre `#0e0e0d`, accent vermell `#d3271d`.
- Tipografies: **Big Shoulders Display** 800/900 (Google Fonts) per als títols grans en majúscules; **Elisava Sans** per al text.
- Logo: un petit triangle vermell (un "ull") davant del nom.
- Foto de portada: `img/hero.jpg`, ell assegut a la cadira Kursiva (en blanc i negre). A `recursos/pdf/hero-cut.png` hi ha la seva figura retallada amb fons transparent (per posar text DARRERE seu).

## 4. Preferències que ha anat dient (respecta-les)

- **Cap text ni peu de foto sota les imatges** (ni a les de procés).
- Imatges **ben ordenades en una retícula** neta, combinant mides; res de títols tipus "ritual".
- **No posar fotos semblants una al costat de l'altra.**
- Títols de secció **grans i amb força**.
- Textos dels projectes **centrats en el moble/objecte, no en "jo vaig fer…"**. A Tanit: parlar de materials amb pes, presència, durabilitat, "mobles com els d'abans, per a tota la vida", sense comparar amb altres materials i **sense descriure la safata lateral** d'aquella manera.
- A la portada del PDF: **sense "Portfoli 2026"**; **ANDORRA i BARCELONA** en gran **darrere seu** i **molt subtils** (blanc al 30%).
- Li agrada que el cursor interactuï i un moviment cuidat, sense passar-se.
- Hi ha una **finestra "Work in progress / Midterm"** que surt en entrar a la web actual (per al professor). Pregunta si la vol també a la nova.

## 5. Projectes (ordre de l'índex: Tanit, Aguantaflors, Kursiva)

Els textos complets i les dades de cada projecte són a l'array `PROJECTS` de l'`index.html` de l'arrel.

### 01 · Tanit: Mobiliari · Tauleta de nit · 2026 · ELISAVA × Kave Home
- Tauleta de nit de xapa d'acer plegada (to bronze fosc) i pi massís. Una sola xapa fa la safata a terra (plega cap amunt i cap enfora, i la manta i el coixí s'hi recolzen), el lateral esquerre, el sobre i una petita aleta a la dreta. El cos de pi té un nínxol obert a dalt (safata amb vora, separador vertical) i una porta amb frontisses a la dreta.
- **Col·laboració ELISAVA × Kave Home**: cal fer-la visible.
- Imatges: `tanit-hero`, `tanit-lamp`, `tanit-seat`, `tanit-read`, `tanit-room`, `tanit-mag`, `tanit-s1`, `tanit-s5`, `tanit-back`, `tanit-wood`. Procés (ell treballant): `tanit-p1` (polint), `tanit-p2` (muntant les frontisses), `tanit-p3` (sessió de fotos).
- **Model 3D** fet amb three.js (funció `tanit3d` a `index.html`): es gira arrossegant, té un botó per obrir la porta i es pot moure amb les fletxes del teclat. Mides aproximades: 45 × 40 × 50 cm.
- Rol: projecte individual. Tasques: observació d'ús, concepte, esbossos, plànols, prototip, direcció de fotografia.

### 02 · Aguantaflors: Disseny d'objecte · Gerro · 2026 · ELISAVA (Identitat Personal)
- Gerro escultòric d'espuma de poliuretà pintada que sembla formigó, amb un tub de metacrilat amagat a dins. Ranura horitzontal i base inclinada, "com un edifici sobre el seu sòcol". L'únic color el posa la flor.
- Referents: Van Duysen, Liaigre, Riva 1920, Porsche Design.
- Imatges: `aguanta-1`, `aguanta-2`, `aguanta-3`. **No hi ha imatges de procés** (cal demanar-les).

### 03 · Kursiva: Mobiliari · Cadira · 2026 · ELISAVA (Disseny de producte, grup 6)
- Reinterpretació de la cadira Robin d'IKEA, amb contraxapat de 10 mm. Els dos laterals es creuen en X (quatre punts de suport amb dues peces); la diagonal "com una lletra inclinada" li dona el nom. Ranures i cargols Spax vistos.
- Cita: "A fresh take on an IKEA Ibérica classic." (ELISAVA).
- Imatges: `cadira-1`, `cadira-2`, `cadira-3` (ell assegut), taller `cadira-p1`, `cadira-p2`, procés `cadira-sk` (esbossos), `cadira-maq` (5 maquetes), `cadira-pla` (plànols). Disseny i construcció: Xavi Baró.

## 6. Carta de presentació (text aprovat)

> Soc estudiant de tercer curs del Grau en Disseny i Innovació a ELISAVA, Barcelona. Vinc d'Andorra, i créixer envoltat de muntanya m'ha fet mirar els objectes pel seu pes, pel seu material i per com envelleixen.
>
> M'interessa el disseny de producte i de mobiliari fet amb materials honestos (fusta, pedra, formigó, acer) i la precisió tècnica del disseny d'automoció. Treballo amb les mans: maquetes, prototips a taller i fotografia del resultat. Per a mi, un projecte no s'acaba al render, s'acaba quan la peça existeix.

Falta el paràgraf "per què vull fer pràctiques a [empresa]".

## 7. CV

- **Educació:** Grau en Disseny i Innovació, ELISAVA, Barcelona (2024 – actualitat) · Batxillerat Social i Econòmic, Col·legi Sant Ermengol · ESO, Col·legi Anna Maria Janer.
- **Experiència:** Conductor de camió, Gramoter SL (jun – set 2025) · Manteniment d'estadis, SAETDE (des 2024 – abr 2025) · Agricultor i ramader, Borda Nova SLU (estius 2023 i 2024) · Monitor de lleure, Naturland, Bosc de la Rabassa (jul – set 2022) · Cambrer, Restaurant Prat del Roure (jun – jul 2021).
- **Programari:** InDesign expert · Rhino alt · Photoshop alt · Procreate alt · KeyShot intermedi.
- **Idiomes:** català natiu · castellà natiu · anglès avançat · francès bàsic.
- **No té altres formacions** (no posar l'apartat).
- **Contacte aprovat per publicar:** xavibaromoles@gmail.com · 00 376 666 233 · xbaromoles.github.io. Al seu CV en PDF hi surt una altra adreça de correu; pregunta-li quina vol fer servir.

## 8. Encara falta (pregunta-ho, no t'ho inventis)

- **Empresa destinatària** (va a la portada del PDF i a la carta).
- **LinkedIn i Instagram.**
- **Fotos de procés d'Aguantaflors.**
- Quin **correu** vol fer servir.
- **Més projectes.**
- Textos d'Aguantaflors i Kursiva: encara en primera persona; potser els vol centrats en l'objecte, com Tanit.

## 9. Eines que ha demanat fer servir

- Skills/plugins de disseny: **Impeccable**, **Emil Kowalski (emil-design-eng)**, **Taste Skill**. A la primera conversa també s'hi va fer una auditoria d'accessibilitat (contrast, àrees de clic de 44 px, `aria`, teclat), que cal mantenir.
- Per mirar referents de dissenyadors, l'entorn té permesos uns quants llocs web (Jasper Morrison, LAYER, Note Design Studio, Formafantasma, Industrial Facility, etc.).
- Comprova sempre el resultat amb captures de Playwright (escriptori 1440×900 i mòbil 390×844) abans de publicar.
