## 🧊 Introductie

> Startdatum: `26 mei`

> Duur: `8 dagen`

Een aantal van de opgepakte issues:

- [Create funstuff slice - Issue 22](https://github.com/boudewijnbout/shoesight/issues/22)
- [Change labels to new name - Issue 47](https://github.com/boudewijnbout/shoesight/issues/47)
- [Mobile nav overflow - Issue  48](https://github.com/boudewijnbout/shoesight/issues/48)
- [Improve nieuw section - Issue 51](https://github.com/boudewijnbout/shoesight/issues/51)
- [Increase logo font size - Issue 53](https://github.com/boudewijnbout/shoesight/issues/53)
- [Implement ISR with SSG - Issue 54](https://github.com/boudewijnbout/shoesight/issues/54)
- [Label size and padding fix - Issue 62](https://github.com/boudewijnbout/shoesight/issues/62)

<hr>

## 🔎 Analyseren

In deze sprint hebben wij issues die wij niet hebben kunnen afronden meegenomen, daarnaast zijn er ook weer nieuwe issues bijgekomen waaran we in deze sprint hebben gewerkt. Om te weten wat wij precies vanuit de vorige sprint moeten meenemen hebben wij een sprint review gehouden aan het eind van de vorige sprint. 

Een korte samenvatting van deze sprintreview is hier te lezen: [Sprintreview 2](https://github.com/boudewijnbout/shoesight/wiki/%F0%9F%97%92%EF%B8%8F-Meetings-&-gesprekken#-sprint-review-2)

<hr>

## ✏️ Ontwerpen

Tijdens de meeting met onze opdrachtgever op 29 mei hebben wij aangegeven dat de funStuff slice technisch niet haalbaar was op de manier hoe wij deze in eerste instantie hadden ontworpen. Tijdens deze feedbacksessie hebben wij samen met onze opdrachtgever gebrainstormd over alternatieve opties en hebben wij een aantal nieuwe schetsen bedacht:

[Nieuwe ontwerpen funStuff slice](https://www.figma.com/file/g4Hj2KtPMhCTbo1tmigKzV/Shoesight-fun-stuff-section?type=design&node-id=0-1&t=2qP3VJbGOnwvRYO5-0
)

## 🔧 Bouwen 

**Incremental static regeneration**

Voorbeeld van de funstuff slice code: 

```js
import { PrismicRichText } from "@prismicio/react";
import { PrismicNextImage } from "@prismicio/next";
import styles from "../../styles/slices/funstuffSlice.module.css";
import Label from "@/components/Label";

/**
 * @typedef {import("@prismicio/client").Content.FunstuffSliceSlice} FunstuffSliceSlice
 * @typedef {import("@prismicio/react").SliceComponentProps<FunstuffSliceSlice>} FunstuffSliceProps
 * @param {FunstuffSliceProps}
 */
const FunstuffSlice = ({ slice }) => {
  const articles = slice.items.map((obj) => obj.article_link.data);

  return (
    <section className={styles.section}>
      <PrismicRichText field={slice.primary.title} />

      <div className={styles.funstuffContainer}>
        {articles.map((article) => {
          return (
            <article key={article.uid} className={styles.article}>
              <picture>
                <PrismicNextImage field={article.featuredimage} />
              </picture>
              <Label title={article.label[0].text} />
              <div>
                <h4>{article.title[0].text}</h4>
                <PrismicRichText field={article.shortdescription} />
              </div>
            </article>
          );
        })}
      </div>
    </section>
  );
};

export default FunstuffSlice;
```
<hr>

## 📤 Integreren 

<hr>

## 🔬 Testen 

Elk issue werd gecheckt door middel van een pull request. Daarnaast hebben wij in het team afgesproken om de issue lokaal te testen omdat je dan daadwerkelijk kan zien wat er veranderd is en of er nog dingen zijn die aangepast moeten worden.

