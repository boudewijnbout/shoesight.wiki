## 🧊 Introductie

> Startdatum: `5 juni`

> Duur: `1 week`

Een aantal van de opgepakte issues:

- [SearchResults page - Issue 10](https://github.com/boudewijnbout/shoesight/issues/10)
- [Create styleguide (PDF) - Issue 27](https://github.com/boudewijnbout/shoesight/issues/27)
- [Fix image outlining highlightsSlice - Issue  97](https://github.com/boudewijnbout/shoesight/issues/97)
- [Hide dropdown when selecting another - Issue 91](https://github.com/boudewijnbout/shoesight/issues/91)
- [Use SEO fields from prismic on homepage - Issue 79](https://github.com/boudewijnbout/shoesight/issues/79)
- [Change "Shoesight" in "volg Shoesight" to full caps - Issue 92](https://github.com/boudewijnbout/shoesight/issues/92)
- [Format article headers properly - Issue 72](https://github.com/boudewijnbout/shoesight/issues/72)
- [Center nav items - Issue 50](https://github.com/boudewijnbout/shoesight/issues/50)
- [Create detailpage for nieuw article - Issue 58](https://github.com/boudewijnbout/shoesight/issues/58)

<hr>
 
## 🔎 Analyseren

In deze sprint hebben we alle onderdelen (slices) van de homepagina afgerond. Ook hebben wij tijdens deze sprint een detailpage voor de artikelen van de `nieuwSlice` ontworpen en gebouwd. Ook hebben wij deze sprint een pagina ontworpen en gebouwd waar de gezochte resultaten op werden getoond vanuit de zoekbalk in de header, een styleguide gemaakt tot slot hebben wij in deze sprint een aantal kleine issues opgepakt en verbeteringen doorgevoerd die de applicatie nog net iets beter maakten.

<hr>

## ✏️ Ontwerpen

### ✍🏼 Analoge schetsen

**Detailpagina (Boudewijn)**

![IMG_0958](https://github.com/boudewijnbout/shoesight/assets/45170095/22573f78-18b1-43e8-a826-737823b421c9)
![IMG_0959](https://github.com/boudewijnbout/shoesight/assets/45170095/0b9cf8e6-c5ad-4bb3-8f11-9f5850841efb)
![IMG_0960](https://github.com/boudewijnbout/shoesight/assets/45170095/47cdafdf-3d11-4d88-b850-523c43a5791d)

**Detailpagina (Finn)**

<img height="800px" src="https://github.com/boudewijnbout/shoesight/assets/26089533/e42f48b0-a945-4346-a974-4d406ed35980"/>


**Styleguide (Shauri)**

[Styleguide schetsen](https://www.figma.com/file/eka6lC382TMU75t9RymbQI/Styleguide-shoesight?type=design&t=bSI7X1ChtvTNpDoI-0)

**Search results pagina (Finn)**

[Prototype](https://www.figma.com/file/nW7wGsUn94SK4viRvHRxOd/Shoesight-SearchResults-page?type=design&node-id=0-1&t=2BxFuomyGztmikYn-0)

## 💻 Figma prototypes

**Detailpage**

**Boudewijn**

- [Prototype 1](https://www.figma.com/proto/1GyzsnhC7Qi6a8lG1acGMG/Shoesight-platform?type=design&node-id=1042-5&scaling=min-zoom&page-id=1042%3A2)
- [Prototype 2](https://www.figma.com/proto/1GyzsnhC7Qi6a8lG1acGMG/Shoesight-platform?type=design&node-id=1042-66&scaling=min-zoom&page-id=1042%3A2)
- [Prototype 3](https://www.figma.com/proto/1GyzsnhC7Qi6a8lG1acGMG/Shoesight-platform?type=design&node-id=1045-43&scaling=min-zoom&page-id=1042%3A2)

**Shauri**

- [Prototype 1](https://www.figma.com/proto/1GyzsnhC7Qi6a8lG1acGMG/Shoesight-platform?type=design&node-id=1062-2&scaling=scale-down-width&page-id=1042%3A2)
- [Prototype 2](https://www.figma.com/proto/1GyzsnhC7Qi6a8lG1acGMG/Shoesight-platform?type=design&node-id=1062-96&scaling=scale-down-width&page-id=1042%3A2) 

**Finn** 

- [Prototype](https://www.figma.com/file/2dzvEtYi1finm96aFHlbPs/Shoesight-detailpage?type=design&node-id=0-1&t=2BxFuomyGztmikYn-0)

<hr>

## 🔧 Bouwen

**Detailpagina**

Het bouwen van de detailpagina tijdens deze sprint was een groot en belangrijk onderdeel voor de shoesight applicatie en was gelukkig relatief makkelijk om te realiseren. Het meest complex was het ophalen van de data aan de hand van de `uid`. Hierdoor kon je op de homepagina op een artikel klikken en werd je naar de detailpagina doorgestuurd waarop je de data te zien kreeg van het artikel dat je had geselecteerd. Toen de logica voor de data er eenmaal was was het puur een kwestie van stijlen en was de detailpagina zo af.

Zie hieronder de code voor de detailpagina:

```js
import { PrismicNextImage } from "@prismicio/next";
import { createClient } from "../../../prismicio";
import { PrismicRichText } from "@prismicio/react";
import Link from "next/link";

// Components
import Label from "@/components/Label";

// Styles
import styles from "../../styles/pages/nieuwDetail.module.css";
import Head from "next/head";

const Page = ({ page }) => {
    const article = page.data;
    const publishDate = page.data.publishdate;
    const date = new Date(publishDate);

    const publishDateOptions = {
        weekday: 'long',
        day: 'numeric',
        month: 'long',
    };

    // Format publish date to NL format
    const formattedPublishDate = date.toLocaleString('nl-NL', publishDateOptions);

    return (
        <>
            <Head>
                <title>{article.title[0].text}</title>
                <meta name="description" content={article.shortdescription[0].text} />
            </Head>

            <main>

                {/* Nieuw detail article */}
                <section className={styles.nieuwDetail}>
                    <article className={styles.nieuwDetailArticle}>
                        <h3>{article.title[0].text}</h3>

                        <div className={styles.publishInformation}>
                            publisher
                            <p>{formattedPublishDate}</p>
                        </div>

                        <picture>
                            <PrismicNextImage priority field={article.featuredimage} />
                            <Label title={article.label[0].text} />
                        </picture>

                        <div className={styles.nieuwDetailBody}>
                            <p className={styles.introduction}>{article.introduction[0].text}</p>
                            <PrismicRichText field={article.body} />
                        </div>
                    </article>

                    <hr />

                    {/* Related articles */}
                    <div className={styles.relatedArticles}>
                        <h4>gerelateerde artikelen</h4>

                        <div>
                            {article.relatedarticles.map((relatedArticle) => {
                                return (
                                    <>
                                        <Link href={`/nieuw/${relatedArticle.articlelink.data.uid}`}>
                                            <article>
                                                <picture>
                                                    <PrismicNextImage field={relatedArticle.articlelink.data.featuredimage} />
                                                    <Label title={relatedArticle.articlelink.data.label[0].text} />
                                                </picture>

                                                <h5>{relatedArticle.articlelink.data.title[0].text}</h5>
                                                <PrismicRichText field={relatedArticle.articlelink.data.shortdescription} />
                                            </article>
                                        </Link>
                                    </>
                                )
                            })}
                        </div>
                    </div>
                </section>
            </main>
        </>
    )
}

export async function getStaticProps({ params }) {
    const { uid } = params;
    const client = createClient();
    const page = await client.getByUID("article", uid, {
        fetchLinks: [
            "article.title, article.featuredimage, article.label, article.shortdescription, article.uid"
        ]
    });

    return {
        props: {
            page,
        },

        revalidate: 60,
    }
}

export async function getStaticPaths() {
    const client = createClient();

    const res = await client.getByType("article");

    const articleUids = res.results.map((result) => result.uid);

    const paths = articleUids.map((uid) => ({ params: { uid } }));

    return {
        paths,
        fallback: false,
    }
}

export default Page;
```

**Hide dropdown when selecting another**

Op verzoek van onze opdrachtgever hebben wij de dropdowns van de header aangepast, zodat deze niet meer allemaal tegelijk geopend konden worden. Na onderstaande wijziging is het nu alleen maar mogelijk om één dropdown tegelijk te openen en niet meer allemaal.

```js
import styles from "@/styles/components/header/Dropdown.module.css";

import { useState, useEffect } from "react";

const Dropdown = ({ children, title, openDropdown, setOpenDropdown }) => {
  const isOpen = openDropdown === title;  

  const toggleDropdown = () => {
    setOpenDropdown(isOpen ? null : title)
  } 

  return (
    <>

      <div className={styles.dropdownContainer}>

        {/* Toggle dropdown btn */}
        <button className={styles.dropdownBtn} onClick={toggleDropdown}>
          {title}
        </button>

        {/* Dropdown menu */}
        <ul className={isOpen ? styles.dropdownVisible : styles.dropdownHidden}>
          {children}
        </ul>
      </div>
    </>
  );
};

export default Dropdown;
```

**Searchbar**



```js
import styles from "@/styles/components/header/Searchbar.module.css";
import { useState } from "react";
import { useRouter } from "next/router";
const SearchBar = ({ onSubmit }) => {
  const router = useRouter();
  const [searchTerm, setSearchTerm] = useState("");

  const handleSearch = (e) => {
    e.preventDefault();
    const searchQuery = e.target.search.value;
    router.push({
      pathname: "/search-results",
      query: { query: searchQuery },
    });
  };

  return (
    <>
      <form className={styles.searchBar} onSubmit={handleSearch}>
        <input
          type="search"
          name="search"
          placeholder="Artikelen zoeken..."
          onChange={(event) => {
            setSearchTerm(event.target.value);
          }}
        />
      </form>
    </>
  );
};

export default SearchBar;
```
SearchResults page

Een ander grote toevoeging aan ons project was de mogelijkheid om te zoeken naar een specifiek artikel via de zoekbalk. De zoekbalk kijkt naar de waarde die is ingevuld en vergelijkt deze met alle artikelen van de applicatie waarin de ingevulde zoekterm overeenkomt met de titel van een artikel. Deze taak is door Finn individueel opgepakt en hij heeft hem ook voor het grootste gedeelte zelf afgerond.

Zie hieronder de code die het zoeken naar artikelen mogelijk maakt:

```js
import { PrismicNextImage } from "@prismicio/next";
import { createClient } from "../../../prismicio";
import { PrismicRichText } from "@prismicio/react";
import Label from "@/components/Label";
import styles from "../../styles/pages/searchResults.module.css";
import { useRouter } from "next/router";
import { useState, useEffect } from "react";

const Page = ({ page }) => {
  const router = useRouter();
  const [filteredData, setFilteredData] = useState([]);
  const { query } = router.query;
  const [activeFilters, setActiveFilters] = useState([]);
  const filters = ["trends", "brands", "shoe of the day", "icons"];

  useEffect(() => {
    const searchQuery = query.toLowerCase();

    const filtered = page.filter((article) => {
      const title = article.data.title[0].text.toLowerCase();
      return title.includes(searchQuery);
    });

    setFilteredData(filtered);
  }, [query, page]);

  const filterByLabel = (category) => {
    let updatedFilters = [...activeFilters];

    if (updatedFilters.includes(category)) {
      updatedFilters = updatedFilters.filter((filter) => filter !== category);
    } else {
      updatedFilters.push(category);
    }

    setActiveFilters(updatedFilters);
    applyFilters(updatedFilters, query);
  };

  const applyFilters = (filters, searchQuery) => {
    let filteredByLabels = page;

    if (filters.length > 0) {
      filteredByLabels = page.filter((article) =>
        article.data.label.some((label) =>
          filters.includes(label.text.toLowerCase())
        )
      );
    }

    const filteredBySearchQuery = filteredByLabels.filter((article) => {
      const title = article.data.title[0].text.toLowerCase();
      return title.includes(searchQuery);
    });

    setFilteredData(filteredBySearchQuery);
  };

  return (
    <>
      <main>
        <section className={styles.searchResults}>
          <h3 className={styles.header}>
            ({filteredData.length}) Zoekresultaten voor {query}:
          </h3>

          <div className={styles.filterButtons}>
            <p>Categorie</p>

            {filters.map((filter) => (
              <button
                key={filter}
                onClick={() => filterByLabel(filter)}
                className={
                  activeFilters.includes(filter)
                    ? styles.active
                    : styles.categoryBtn
                }
              >
                {filter}
              </button>
            ))}
          </div>

          <div className={styles.searchResultContainer}>
            {filteredData.length === 0 ? (
              <p className={styles.noResults}>Geen artikelen gevonden.</p>
            ) : (
              filteredData.map((article) => {
                return (
                  <article key={article.id} className={styles.article}>
                    <picture>
                      <PrismicNextImage field={article.data.featuredimage} />
                      <Label title={article.data.label[0].text} />
                    </picture>
                    <div>
                      <PrismicRichText field={article.data.title} />
                    </div>
                  </article>
                );
              })
            )}
          </div>
        </section>
      </main>
    </>
  );
};

export async function getServerSideProps({ previewData }) {
  const client = createClient({ previewData });
  const page = await client.getAllByType("article");

  return {
    props: {
      page,
    },
  };
}

export default Page;
```

<hr>

## 📤 Integreren

Wij hebben in deze sprint niet alle functionaliteiten kunnen integreren, zo is het zoeken naar artikelen nog niet daadwerkelijk gepubliceerd, maar deze staat wel klaar. Voor de rest zijn de issues die bovenaan deze sprint stonden wel allemaal doorgevoerd en deze staan gepubliceerd op Vercel. Net als in voorgaande sprints deed Vercel alles automatisch en hadden wij hier geen omkijken naar.

<hr>

## 🔬 Testen

We hebben tijdens dit project gewerkt door middel van pull requests. Er wordt een pull request gedaan en een van ons test of het component of het stukje code klopt volgens de code conventies die zijn opgesteld, performance, toegankelijkheid en responsiveness. Zodra er goedkeuring wordt gegeven wordt dat component of stukje code toegevoegd aan de main branch. Omdat wij deze sprint nogal wat verbeteringen, bug fixes en zelfs een nieuwe pagina hadden gepubliceerd hebben wij op onze live URL goed gecontroleerd of alle functionaliteiten nog steeds (goed) werkten en of er geen andere problemen waren onstaan.
