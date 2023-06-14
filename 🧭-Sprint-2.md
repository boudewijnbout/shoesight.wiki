## 🧊 Introductie

> Startdatum: `18 mei`

> Duur: `1 week`

Een aantal van de opgepakte issues:

- [Create header component - Issue 15](https://github.com/boudewijnbout/shoesight/issues/15)
- [Create searchbar component - Issue 16](https://github.com/boudewijnbout/shoesight/issues/16)
- [Create highlightsSlice - Issue 19](https://github.com/boudewijnbout/shoesight/issues/19)
- [Improve header - Issue 36](https://github.com/boudewijnbout/shoesight/issues/36)
- [Rework header components - Issue 42](https://github.com/boudewijnbout/shoesight/issues/42) 

<hr>

## 🔎 Analyseren

In deze tweede sprint zijn wij voornamelijk bezig geweest met het verder uitwerken van de homepagina. Hier waren wij namelijk in de eerste sprint al mee begonnen, maar hadden wij nog niet volledig af kunnen ronden in de week waarvoor Sprint 1 stond ingepland. 

Lees hier een korte samenvatting van de sprint review: [Sprint review 1](https://github.com/boudewijnbout/shoesight/wiki/%F0%9F%97%92%EF%B8%8F-Meetings-&-gesprekken#-sprint-review-1)

### Data model uitschetsen

In deze week hebben wij goedkeuring gekregen om de homepagina te gaan bouwen. Maar voordat wij überhaupt hiermee konden beginnen moesten wij een duidelijk beeld krijgen van hoe wij onze prismic gingen inrichten. Dit was een moeilijke vraag omdat wij met slices wilden gaan werken en wij hiermee niet eerder mee gewerkt hebben. Wij wilden dit op een logische en duidelijke manier uitwerken. Daarom hebben wij dit uitgeschreven op een bord.

<img width="704" alt="Schermafbeelding 2023-06-14 om 23 44 33" src="https://github.com/boudewijnbout/shoesight/assets/90189750/ef62d235-fd3f-40d5-8199-1ba188405e20">

<hr>



## 🔧 Bouwen

In de bouwfase van deze tweede sprint zaten niet veel verschillen ten opzichte van de eerste bouwfase in Sprint 1. Wij moesten namelijk een aantal globale componenten maken, zoals de header en searchbar en ook weer een slice voor de highlights sectie op de homepagina. De header bleek wel een flinke klus te zijn, omdat verschillende componenten allemaal met elkaar moesten samenwerken om zowel de header goed te maken op mobiele apparaten en op normale laptops en desktops, daarnaast maakte de header ook gebruik van een aantal dropdowns die ook allemaal logica nodig hadden om te werken.

De header code die hieronder staat is de verbeterde code die hoort bij de issue: [Rework header components - Issue 42](https://github.com/boudewijnbout/shoesight/issues/42) Tijdens deze bouwfase werd de header in eerste instantie gemaakt op andere wijze met andere code, maar het eindresultaat was niet helemaal wat wij ervan hadden verwacht dus kozen wij ervoor om de header en bijbehorende component opnieuw te maken.

Zie hieronder een aantal stukjes code van de componenten van de header en de highlights slice:

Globaal header component:

```js
import { useEffect, useRef, useState } from "react";
import {useCallback} from "react";

import styles from "@/styles/components/header/Header.module.css";

// Components
import SocialMediaIcons from "../SocialMediaIcons";
import NavMenu from "./NavMenu";
import Searchbar from "./Searchbar";
import HamburgerIcon from "./HamburgerIcon";

const Header = () => {
  const [isNavbarVisible, setNavbarVisible] = useState(true);
  const [prevScrollPos, setPrevScrollPos] = useState(0);

  const handleScroll = () => {
    const currentScrollPos = window.scrollY;

    const isVisible = prevScrollPos > currentScrollPos || currentScrollPos < 10;
    setNavbarVisible(isVisible);
    setPrevScrollPos(currentScrollPos);
  };

  useEffect(() => {
    window.addEventListener("scroll", handleScroll);

    return () => {
      window.removeEventListener("scroll", handleScroll);
    };
  }, [[]]);

  return (
    <header
      className={`${styles.header} ${!isNavbarVisible ? styles.active : ""}`}
    >
      {/* Logo text */}
      <div className={styles.headerLogo}>
        <h1>Shoesight</h1>
        <h2>Always keep your eyes at the prize</h2>
      </div>

      {/* Header items */}
      <div
        className={`${styles.headerItems} ${
          !isNavbarVisible ? styles["active"] : ""
        }`}
      >
        {/* Social media icons */}
        <SocialMediaIcons />

        {/* Navigation menu */}
        <NavMenu />

        {/* SearchBar */}
        <Searchbar label="Artikelen zoeken..." />

        {/* Hamburger icon (mobile) */}
        <HamburgerIcon />
      </div>
    </header>
  );
};

export default Header;
```

Mobiel navigatie menu:

```js
import { useState } from "react";

import styles from "@/styles/components/header/NavMenuMobile.module.css";

// Components
import NavItem from "./NavItem";
import Dropdown from "./Dropdown";
import DropdownItem from "./DropdownItem";
import SearchBar from "./Searchbar";

const NavMenuMobile = ({ open }) => {
  const [openDropdown, setOpenDropdown] = useState(null);
  
  return (
    <>
      <nav className={`${styles.nav} ${open ? styles.open : ''}`}>
        <ul className={styles.navItemsMobile}>
          <NavItem linkUrl="/" title="Home" />

          {/* Nieuw link + dropdown */}
          <li className={styles.navMenuMobileItem}>
            <Dropdown title="Nieuw" openDropdown={openDropdown} setOpenDropdown={setOpenDropdown}>
              <DropdownItem linkUrl="/" title="trends" />
              <DropdownItem linkUrl="/" title="brands" />
            </Dropdown>
          </li>

          {/* Fun stuff link + dropdown */}
          <li className={styles.navMenuMobileItem}>
            <Dropdown title="Fun stuff" openDropdown={openDropdown} setOpenDropdown={setOpenDropdown}>
              <DropdownItem linkUrl="/" title="top 10" />
              <DropdownItem linkUrl="/" title="facts & figures" />
              <DropdownItem linkUrl="/" title="flashback" />
            </Dropdown>
          </li>

          {/* Highlights link + dropdown */}
          <li className={styles.navMenuMobileItem}>
            <Dropdown title="Highlights" openDropdown={openDropdown} setOpenDropdown={setOpenDropdown}>
              <DropdownItem linkUrl="/" title="icons" />
              <DropdownItem linkUrl="/" title="shoe of the day" />
              <DropdownItem linkUrl="/" title="media" />
            </Dropdown>
          </li>

          {/* Over ons link + dropdown */}
          <li className={styles.navMenuMobileItem}>
            <Dropdown title="Over ons" openDropdown={openDropdown} setOpenDropdown={setOpenDropdown}>
              <DropdownItem linkUrl="/" title="shoesight" />
              <DropdownItem linkUrl="/" title="ads & collabs" />
              <DropdownItem linkUrl="/" title="contact" />
            </Dropdown>
          </li>
        </ul>

        {/* Searchbar */}
        <SearchBar label="Artikelen zoeken..." />
      </nav>
    </>
  );
};

export default NavMenuMobile;
```
Highlights slice:

```js
import { PrismicRichText } from "@prismicio/react";
import styles from "../../styles/slices/highlightsSlice.module.css";
import HighlightArticleLarge from "@/components/highlightArticleLarge";
import { PrismicNextImage } from "@prismicio/next";

/**
 * @typedef {import("@prismicio/client").Content.NieuwSliceSlice} NieuwSliceSlice
 * @typedef {import("@prismicio/react").SliceComponentProps<NieuwSliceSlice>} NieuwSliceProps
 * @param {NieuwSliceProps}
 */
const HighlightsSlice = ({ slice }) => {
  const articles = slice.items.map(obj => obj.articlelink.data)
  const icons = articles.slice(1);

  return (
    <section className={styles.section}>
      <PrismicRichText field={slice.primary.title} />

      <div className={styles.highlightsArticleWrapper}>
        <HighlightArticleLarge imageUrl={articles[0].featuredimage} label={articles[0].label[0].text} />

        <div className={styles.iconsWrapper}>
          {icons.map((icon) => {

            return (
                <article key={icon.uid} className={styles.iconCard}>
                  <picture>
                    <PrismicNextImage field={icon.featuredimage} />
                  </picture>

                  <div>
                    <span>{icon.label[0].text}</span>
                    <h4>{icon.title[0].text}</h4>
                    <PrismicRichText field={icon.shortdescription} />
                  </div>
                </article>
            )
          })}
        </div>
      </div>
    </section>
  );
};

export default HighlightsSlice;
```

<hr>

## 📤 Integreren

Om de afgemaakte issues van deze tweede sprint te integreren in de `main` branch van dit project en deze te publiceren naar onze `Vercel` applicatie maakten wij gebruik van pull-requests. Hierdoor konden wij elkaars code bekijken, controleren en feedback geven, voordat deze in de main branch werd geïntegreerd en online werd gezet. Als een pull-request eenmaal was goedgekeurd ging de rest vanzelf, omdat vercel dan automatisch een build deed vanaf de main branch op onze GitHub met de nieuwe code. 

<hr>

## 🔬 Testen

Het testen tijdens deze sprint ging praktisch hetzelfde als in de vorige sprint, omdat wij nog bezig waren met het maken van globale/lokale componenten en slices die goed lokaal te testen waren als een teamgenoot een pull-request had aangemaakt.