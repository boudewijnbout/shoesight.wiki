## 🧊 Introductie

> Startdatum: `11 mei`

> Duur: `1 week`

Een aantal van de opgepakte issues:

- [Load article data - Issue 28](https://github.com/boudewijnbout/shoesight/issues/28)
- [Create nieuw article component - Issue 18](https://github.com/boudewijnbout/shoesight/issues/18)
- [Create label component - Issue 26](https://github.com/boudewijnbout/shoesight/issues/26)
- [Make nieuwSlice more like design - Issue 34](https://github.com/boudewijnbout/shoesight/issues/34) 
- [Create nieuwSlice - Issue 17](https://github.com/boudewijnbout/shoesight/issues/17)

<hr>

## 🔎 Analyseren

Wij begonnen als team aan deze eerste sprint door verschillende homepagina's te bezoeken en hier ideeen en inspiratie uit te halen, omdat de homepagina de eerste pagina die was wij voor deze applicatie gingen maken. Het hielp dat wij vanuit onze opdrachtgever al een overzicht hadden gehad van alle pagina's die bij de applicatie horen en een aantal links van voorbeeld websites die de opdrachtgever mooi vond. Wij hebben als team goed naar deze voorbeeld websites gekeken, zodat wij een goed beeld van onze applicatie hadden tegen de tijd dat wij overgingen in de ontwerpfase.

Zie hier een aantal links die wij als voorbeeld kregen van onze opdrachtgever:

- [Voorbeeld 1](https://femme.ancorathemes.com/?storefront=envato-elements) 
- [Voorbeeld 2](https://themebubble.com/demo/magplus/fashionpro/)
- [Voorbeeld 3](https://thefox.withemes.com/times/)

<hr>

## ✏️ Ontwerpen

### ✍🏼 Analoge schetsen

**Boudewijn**: 

<img height="400" src="https://github.com/boudewijnbout/shoesight/blob/2a489467182ff86ace15bc6b87c8ea5d712407d2/docs/IMG_0948.jpg">

<img height="400" src="https://github.com/boudewijnbout/shoesight/blob/4c3afa93133c0659a56ae57a9de81b86a9994f95/docs/IMG_0949.jpg">

**Finn**:

<img height="400" alt="Schets 1" src="https://github.com/boudewijnbout/shoesight/assets/26089533/c8161f60-c3ea-4346-8140-8d2dae1462d5">

<img height="400" alt="Schets 2" src="https://github.com/boudewijnbout/shoesight/assets/26089533/dba806e1-9193-4813-a48e-d90b8ec5021d">

<img height="400" alt="Schets 3" src="https://github.com/boudewijnbout/shoesight/assets/26089533/ae359b39-7fc7-48a4-9cc3-d2b9c56bb7ff">

**Shauri**:

<img width="400" alt="Schermafbeelding 2023-06-15 om 13 18 11" src="https://github.com/boudewijnbout/shoesight/assets/90189750/62a01b3f-3488-4f9e-885e-2ad8dd13b350">
<img width="400" alt="Schermafbeelding 2023-06-15 om 13 17 46" src="https://github.com/boudewijnbout/shoesight/assets/90189750/1834a436-16cd-4972-bee3-80dee5aa36b0">

### 💻 Figma prototypes

**Boudewijn**:

- [Prototype 1](https://www.figma.com/proto/1GyzsnhC7Qi6a8lG1acGMG/Shoesight-platform?type=design&node-id=1-2&scaling=scale-down-width&page-id=0%3A1)
- [Prototype 2](https://www.figma.com/proto/1GyzsnhC7Qi6a8lG1acGMG/Shoesight-platform?type=design&node-id=39-16&scaling=scale-down-width&page-id=0%3A1)
- [Prototype 3](https://www.figma.com/proto/1GyzsnhC7Qi6a8lG1acGMG/Shoesight-platform?type=design&node-id=115-2&scaling=scale-down-width&page-id=0%3A1)
- [Prototype 4](https://www.figma.com/proto/1GyzsnhC7Qi6a8lG1acGMG/Shoesight-platform?type=design&node-id=456-2&scaling=scale-down-width&page-id=0%3A1)

**Finn**:
- [Prototype 1](https://www.figma.com/proto/uoSOv7mVdAJlXACuXDnJ4E/Shoesight?type=design&node-id=7-2&scaling=min-zoom&page-id=0%3A1)
- [Prototype 2](https://www.figma.com/proto/uoSOv7mVdAJlXACuXDnJ4E/Shoesight?type=design&node-id=7-3&scaling=min-zoom&page-id=0%3A1)
- [Prototype 3](https://www.figma.com/proto/uoSOv7mVdAJlXACuXDnJ4E/Shoesight?type=design&node-id=48-4&scaling=min-zoom&page-id=0%3A1)

**Shauri**:

- [Prototype 1](https://www.figma.com/file/JnO0C50xkAjyBEdKHXpUAd/Shoesight?type=design&node-id=0-1&t=FIkB1r5q879SIwli-0) 
- [Prototype 2](https://www.figma.com/file/h1uO6uR5KTC5DCAN1CXEmq/Untitled?type=design&t=FIkB1r5q879SIwli-0)
- [Prototype 3](https://www.figma.com/file/q7cL4ufAmwBv653EyGiSBa/Shoesight-detailpage?type=design&t=FIkB1r5q879SIwli-0) 

### Datamodel

![WhatsApp Image 2023-05-31 at 14 29 50](https://github.com/boudewijnbout/shoesight/assets/45170095/5195c01f-0e49-4acf-8ebb-f5a1fe0f1c5b)

<hr>

## 🔧 Bouwen

Wij begonnen met de bouwfase door een basis `NextJS` project op te zetten, zodat wij een leeg project hadden waarin wij de verschillende job stories konden realiseren.

Voordat wij als team de verschillende job stories gingen verdelen voegde Boudewijn alvast de nodige integraties, packages en globale CSS bestanden `theme.css` en `globals.css` toe, zodat er na het verdelen van de taken direct kon worden begonnen met bouwen.

Toen wij de taken eenmaal hadden verdeeld begon iedereen zijn job stories te bouwen in de applicatie. Zo begon Finn met het bouwen van de header, Shauri met de "nieuw" slice en Boudewijn met het maken van de "highlightsSlice". De meeste job stories die wij in deze sprint moesten bouwen bestonden uit globale componenten, zoals de header, footer, andere kleine componenten die vaker terug zouden komen op de homepagina en wij moesten een aantal `slices` maken voor de homepagina. Een slice bestond eigenlijk puur uit een apart component waarin de data uit ons headless-cms (prismic.io) werd getoond. 

Het stylen van een slice stelde ook niet veel voor. Wij maakte hiervoor gebruik van de ingebouwde CSS modules van NextJS. Hierdoor is het mogelijk om een apart CSS bestand te maken voor in ons geval iedere slice en/of component van de applicatie.

Zie hieronder een voorbeeld van hoe een slice er in code uitziet:

```js
import { PrismicRichText } from "@prismicio/react";
import { PrismicNextImage } from "@prismicio/next";
import styles from "../../styles/slices/nieuwSlice.module.css";
import Label from "@/components/Label";

/**
 * @typedef {import("@prismicio/client").Content.NieuwSliceSlice} NieuwSliceSlice
 * @typedef {import("@prismicio/react").SliceComponentProps<NieuwSliceSlice>} NieuwSliceProps
 * @param {NieuwSliceProps}
 */
const NieuwSlice = ({ slice }) => {
	const articles = slice.items.map((obj) => obj.articlelink.data);

	return (
		<section className={styles.nieuw}>

			{/* Section title */}
			<PrismicRichText field={slice.primary.title} />

			<div>
				{articles.map((article) => {
					return (
						<>

							{/* Nieuw article */}
							<article>
								<picture>
									<PrismicNextImage priority sizes="(max-width: 30rem) 100vw, (max-width: 75rem) 33vw, 33vw" field={article.featuredimage} />
									<Label title={article.label[0].text} />
								</picture>
								<PrismicRichText field={article.title} />
								<PrismicRichText field={article.shortdescription} />
							</article>
						</>
					);
				})}
			</div>
		</section>
	);
};

export default NieuwSlice;
```

Zie hieronder ook de bijbehorende CSS code van deze slice:

```css
.nieuw {
	display: flex;
	flex-direction: column;
}

/* Section title */
.nieuw h3 {
	font-size: 1.15rem;
}

/* Horizontal scroll wrapper */
.nieuw div {
	margin-top: 1rem;
	display: flex;
	flex-direction: row;
	gap: 1.5rem;
        overscroll-behavior-x:contain;
        scroll-snap-type: x mandatory;
        overflow: scroll;
}

/* Disable horizontal scrollbar */
.nieuw div::-webkit-scrollbar {
        display: none;
}

/* Article */
.nieuw article {
	display: flex;
	flex-direction: column;
}

/* Article featured image */
.nieuw picture {
	width: 15rem;
	height: 10rem;
	position: relative;
	margin-bottom: 0.75rem;
}

.nieuw img {
	width: inherit;
	height: inherit;
	object-fit: cover;
	border-radius: 10px;
        scroll-snap-align: start;
	border: 1px solid var(--border-color);
}

/* Article title */
.nieuw h4 {
	margin-bottom: 0.75rem;
}

/* Article description */
.nieuw p {
	font-size: 0.95rem;
	font-family: "Cormorant";
}

/* Media querys */
@media (min-width: 75rem) {
	.nieuw picture {
		width: 100%;
		height: 12rem;
	}
}
``` 

Doordat wij onze applicatie op deze wijze opbouwde met herbruikbare componenten en slices is de website enorm aanpasbaar geworden voor de opdrachtgever en is het voor ons als ontwikkelaars makkelijk om nieuwe slices toe te voegen waarmee onze opdrachtgever de site kan veranderen / vernieuwen.

<hr>

## 📤 Integreren

Het integreren van dit project was vrij gemakkelijk om op te zetten. Wij kozen ervoor om tijdens de ontwikkeling van dit project `Vercel` te gebruiken, zodat wij een live URL hadden waarop wij konden testen en de opdrachtgever voortgang konden laten zien. 

<hr>

## 🔬 Testen

Het testen van onze applicatie gebeurde in deze sprint van het project nog niet op een volledige pagina, omdat deze er simpelweg gewoon nog niet was. In plaats daarvan maakte wij veel gebruik van lokaal testen. Dit ging als volgt: als iemand van het team een pull-request had gemaakt dan werd zijn code lokaal getest op netheid, performance, toegankelijkheid en responsiveness. Op deze wijze konden wij ieder individueel component en/of slice grondig testen voordat deze op de main branch werd samengevoegd.