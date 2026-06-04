# Memòria del projecte web: MetalForge Merch

**Alumne:** Joel De Arcos  
**Curs:** 1r ASIX  
**Projecte:** Disseny i implementació d'una pàgina web personalitzada  
**Temàtica:** Botiga fictícia de marxandatge de Heavy Metal

---

## 1. Contextualització i recerca

El projecte consisteix en crear una pàgina web fictícia per a una botiga de marxandatge de Heavy Metal anomenada **MetalForge Merch**. La idea és fer una web senzilla però creïble, pensada per vendre productes com samarretes, vinils, patches i accessoris relacionats amb la música metal.

L'objectiu principal és aplicar coneixements bàsics d'HTML i CSS treballats durant el primer curs d'ASIX. La web no és una botiga real amb passarel·la de pagament, sinó una maqueta funcional amb pàgines informatives, catàleg i formulari de contacte.

### Públic objectiu

El públic objectiu són persones joves i adultes interessades en el Heavy Metal, concerts, festivals i marxandatge musical. També pot interessar a col·leccionistes de vinils i persones que personalitzen jaquetes o motxilles amb patches.

### Referents visuals

S'han tingut en compte webs de bandes de metal, botigues de marxandatge musical i pàgines de festivals. Els elements comuns observats són:

- Fons foscos.
- Colors vermells o metàl·lics.
- Títols grans i contundents.
- Imatges de producte en targetes.
- Navegació clara i directa.

---

## 2. Identitat visual

### Nom de la marca

El nom triat és **MetalForge Merch**. La paraula "Forge" recorda una forja, metall i força, conceptes relacionats amb l'estètica del Heavy Metal.

### Logotip textual

El logotip s'ha creat en format textual dins de la navegació:

**MetalForgeMerch**

La paraula "Merch" apareix en color vermell per destacar-la.

### Paleta de colors

S'ha utilitzat una paleta senzilla:

- Negre `#111111`: color principal de fons.
- Gris fosc `#1b1b1f`: targetes i blocs secundaris.
- Vermell `#b31324`: color corporatiu destacat.
- Gris clar `#d7d7d7`: textos i contrast.
- Blanc trencat `#f7f7f7`: text principal.

Aquesta paleta encaixa amb la temàtica Heavy Metal i manté una bona llegibilitat.

### Tipografia

S'ha utilitzat **Arial / Helvetica / sans-serif** perquè és una font comuna, fàcil de llegir i adequada per a una pràctica de primer curs. Els títols es mostren en majúscules i amb més pes visual.

---

## 3. Prototipat i maquetació

Abans de fer el codi, s'ha plantejat una estructura senzilla de pàgines:

1. **Inici:** presentació general de la marca i seccions destacades.
2. **Productes:** catàleg amb targetes visuals.
3. **Sobre nosaltres:** explicació de la marca fictícia i valors.
4. **Contacte:** formulari amb consentiment RGPD.
5. **Privadesa:** política de privadesa fictícia.

### Prototip plantejat amb Figma

Per al prototip es podria crear un frame d'escriptori amb:

- Capçalera superior amb logotip i menú.
- Hero principal amb títol, text i botó.
- Targetes de productes.
- Footer amb copyright i política de privadesa.

També es podria crear una versió mòbil amb el menú en columna.

---

## 4. Implementació HTML i CSS

La web està implementada amb fitxers HTML i un full CSS extern.

### Fitxers HTML

- `index.html`
- `productes.html`
- `sobre-nosaltres.html`
- `contacte.html`
- `privadesa.html`

S'han utilitzat etiquetes HTML5 semàntiques com:

- `<header>`
- `<nav>`
- `<main>`
- `<section>`
- `<article>`
- `<footer>`
- `<form>`

### Fitxer CSS

El fitxer `css/styles.css` conté tota la part visual:

- Colors corporatius amb variables CSS.
- Disseny responsive amb `@media`.
- Targetes de productes.
- Botons.
- Formulari.
- Banner de galetes.

---

## 5. Metadades, semàntica i SEO

Cada pàgina inclou metadades bàsiques:

- `charset UTF-8`
- `viewport`
- `description`
- `author`
- `title`

A la pàgina principal també s'ha afegit un bloc JSON-LD de **Schema.org** amb el tipus `Store`, per simular dades estructurades d'una botiga.

Exemple d'objectiu SEO:

> Que la pàgina pugui ser entesa pels cercadors com una botiga fictícia de marxandatge Heavy Metal.

---

## 6. LOPD i RGPD

Tot i ser una web educativa, s'han afegit elements relacionats amb la protecció de dades:

- Pàgina de política de privadesa.
- Formulari amb casella de consentiment obligatòria.
- Explicació de les dades recollides: nom, correu i missatge.
- Avís de galetes fictici.

La finalitat de les dades seria respondre consultes enviades pel formulari.

---

## 7. Hosting i publicació

La web es podria publicar a **GitHub Pages** seguint aquests passos:

1. Crear un repositori anomenat `metalforge-merch`.
2. Pujar tots els fitxers del projecte.
3. Entrar a `Settings > Pages`.
4. Seleccionar la branca `main`.
5. Publicar la web.

URL fictícia del projecte:

`https://joeldearcos.github.io/metalforge-merch/`

---

## 8. Gestió i seguiment amb Trello

Per organitzar el projecte es podria crear un tauler de Trello amb aquestes columnes:

### Per fer

- Buscar referents visuals.
- Definir paleta de colors.
- Pensar estructura de pàgines.

### En procés

- Crear HTML de les pàgines.
- Crear CSS.
- Afegir formulari i privadesa.

### Fet

- Pàgina d'inici finalitzada.
- Catàleg de productes finalitzat.
- Web responsive.
- Memòria del projecte finalitzada.

---

## 9. Proves i optimització

S'han revisat els següents aspectes:

- Navegació entre pàgines.
- Estructura clara de carpetes.
- CSS extern correctament enllaçat.
- Textos llegibles amb bon contrast.
- Disseny adaptat a mòbil mitjançant media queries.
- Formulari amb camps obligatoris.

També es podria validar el codi amb:

- Validador HTML del W3C.
- Validador CSS del W3C.
- Lighthouse del navegador Chrome.

---

## 10. Conclusió

Aquest projecte ha permès aplicar de manera pràctica els coneixements bàsics d'HTML i CSS. La web de **MetalForge Merch** té una estructura completa, una identitat visual coherent i elements bàsics de SEO, accessibilitat i RGPD.

Encara que és una web fictícia, el resultat és prou realista per a una entrega de primer curs d'ASIX, ja que inclou diferents pàgines, navegació, formulari, política de privadesa i disseny responsive.
