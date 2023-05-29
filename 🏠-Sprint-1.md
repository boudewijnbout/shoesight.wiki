## 🔎 Analyseren

Wij begonnen als team aan deze eerste sprint door verschillende homepagina's te bezoeken en hier ideeen en inspiratie uit te halen, omdat de homepagina de eerste pagina die is wij voor deze applicatie gingen maken. Het hielp dat wij vanuit onze opdrachtgever al een overzicht hadden gehad van alle pagina's die bij de applicatie horen en een aantal links van voorbeeld websites die de opdrachtgever mooi vond. Wij hebben als team goed naar deze voorbeeld websites gekeken, zodat wij een goed beeld van onze applicatie hadden tegen de tijd dat wij overgingen in de ontwerpfase.

Zie hier een aantal links die wij als voorbeeld kregen van onze opdrachtgever:

- [Voorbeeld 1](https://femme.ancorathemes.com/?storefront=envato-elements) 
- [Voorbeeld 2](https://themebubble.com/demo/magplus/fashionpro/)
- [Voorbeeld 3](https://thefox.withemes.com/times/)

<hr>

## ✏️ Ontwerpen


<hr>

## 🔧 Bouwen

Wij begonnen met de bouwfase door een basis `NextJS` project op te zetten, zodat wij een leeg project hadden waarin wij de verschillende job stories konden realiseren.

Voordat wij als team de verschillende job stories gingen verdelen voegde Boudewijn alvast de nodige integraties, packages en globale CSS bestanden `theme.css` en `globals.css` toe, zodat er na het verdelen van de taken direct kon worden begonnen met bouwen.

Toen wij de taken eenmaal hadden verdeeld begon iedereen zijn job stories te bouwen in de applicatie. Zo begon Finn met het bouwen van de header, Shauri met de "nieuw" slice en Boudewijn met het maken van de "highlightsSlice". De meeste job stories die wij in deze sprint moesten bouwen bestonden uit globale componenten, zoals de header, footer, andere kleine componenten die vaker terug zouden komen op de homepagina en wij moesten een aantal `slices` maken voor de homepagina. Een slice bestond eigenlijk puur uit een apart component waarin de data uit ons headless-cms (prismic.io) werd getoond. 

Alle door ons gemaakte slices samen vormen dan de homepagina als een geheel.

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

Doordat wij onze applicatie op deze wijze opbouwde met herbruikbare componenten en slices is de website enorm aanpasbaar geworden voor de opdrachtgever en is het voor ons als ontwikkelaars makkelijk om nieuwe slices toe te voegen waarmee onze opdrachtgever de site kan veranderen / vernieuwen.

