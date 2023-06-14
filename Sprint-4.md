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
In deze sprint hebben we alle onderdelen (slices) van de homepagina gemaakt en afgerond. Deze sprint hebben we voornamelijk besteed aan bugfixes, verbetering van de header, searchbar werkend krijgen en is er een styleguide gemaakt.

<hr>

## ✏️ Ontwerpen

Shauri heeft in deze sprint gewerkt aan de styleguide voor Shoesight. 

[Styleguide](https://www.figma.com/file/eka6lC382TMU75t9RymbQI/Untitled?type=design&node-id=0-1&t=lppkNn6X8NDZaVQ5-0)

Voor de searchbar component heeft Finn een Figma design gemaakt omdat het om een apart pagina gaat. 

[SearchResults page](https://www.figma.com/file/nW7wGsUn94SK4viRvHRxOd/Shoesight-SearchResults-page?type=design&t=Yj7oAk29vIHKQFGf-0)


<hr>

## 🔧 Bouwen

Deze sprint hebben we gewerkt aan een aantal bugfixes en hebben we feedback verwerkt van de opdrachtgever. Zo is ervoor gezorgd dat er maar één dropdown tegelijkertijd uitgeklapt kan zijn op. Ook hebben we ervoor gezorgd dat de searchbar werkt. Je kunt nu zoeken naar titels van artikelen en ook filteren op categorie. Zie hieronder een paar code snippets:

Hide dropdown when selecting another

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

Searchbar component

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
We hebben gebruik gemaakt van `Vercel` om het project te integreren.

<hr>

## 🔬 Testen
We hebben tijdens dit project gewerkt door middel van pull requests. Er wordt een pull request gedaan en een van ons test of het component of het stukje code klopt volgens de code conventies die zijn opgesteld, performance, toegankelijkheid en responsiveness. Zodra er goedkeuring wordt gegeven wordt dat component of stukje code toegevoegd aan de main branch.
