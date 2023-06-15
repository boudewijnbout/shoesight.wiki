## 🧊 Introductie

> Startdatum: `12 juni`

> Duur: `1 week`

Een aantal van de opgepakte issues:

- [Check media querys - Issue 105](https://github.com/boudewijnbout/shoesight/issues/105)
- [Add picture hover zoom - Issue 101](https://github.com/boudewijnbout/shoesight/issues/101)
- [Fix outlining for "highlightsSlice" - Issue 99](https://github.com/boudewijnbout/shoesight/issues/99)
- [Check / improve footer - Issue 104](https://github.com/boudewijnbout/shoesight/issues/105)
- [Check namings - Issue 110](https://github.com/boudewijnbout/shoesight/issues/110)
- [Remove hover effect from detailpage - Issue 111](https://github.com/boudewijnbout/shoesight/issues/111)
- [Remove duplicate section borders - Issue 108](https://github.com/boudewijnbout/shoesight/issues/108)

<hr>

## 🔎 Analyseren

In deze laatste sprint hebben wij als team onze aandacht volledig gericht op het zo net mogelijk schrijven van onze code, het schrijven van deze wiki en het oplossen van bugs. Wij hadden met onze opdrachtgever al afgesproken dat wij deze laatste week geen nieuwe features meer zouden toevoegen en onze opdrachtgever ging hiermee akkoord. Tot slot hebben wij deze week nog gebruikt voor het testen van onze homepage en detailpage op performance en toegankelijkheid.

<hr>

## 🔧 Bouwen

**Check media querys**

Dit was geen hele grote taak, maar het viel ons tijdens het testen van de homepagina en detailpagina op dat er veel media querys in het project bestonden en deze nogal dicht bij elkaar lagen (soms maar een verschil van 3rem). Het leek ons dus een goed idee om de media querys te verminderen naar een aantal vaste waardes, zodat wij minder media querys in het algehele project hadden.

**Check improve footer**

Het footer component was al een aantal sprints terug gemaakt en tijdens het nachecken van onze code deze sprint kwam naar boven dat de code van de footer wel wat liefde kon gebruiken. Dit heeft Boudewijn op zich genomen en hij heeft zoveel mogelijk overtollige CSS weggehaald, de footer opgeplitst in herbruikbare componenten waar nodig en de media querys van de footer iets veranderd, zodat deze overeenkwamen met de aangepaste media querys.

Zie hieronder de huidige footer code:

```js
// Components
import FooterNavMenu from "./FooterNavMenu";
import SocialMediaIcons from "../../components/SocialMediaIcons";

// Styles
import styles from "@/styles/components/footer/Footer.module.css";

const Footer = () => {
  return (
    <>
      <footer className={styles.footer}>
        <div className={styles.footerContainer}>

          {/* Logo text */}
          <div className={styles.footerLogo}>
            <h2>SHOESIGHT</h2>
            <h3>Always keep your eyes on the prize</h3>
          </div>

          {/* Navigation */}
          <FooterNavMenu />
        </div>

        {/* Separator line */}
        <hr />

        {/* Copyright */}
        <div className={styles.footerCopyright}>
          <p>© 2023. Alle rechten voorbehouden</p>

          {/* Social media icons */}
          <div className={styles.footerSocials}>
            <p>Volg <span>SHOESIGHT</span></p>
            <SocialMediaIcons />
          </div>
        </div>
      </footer>
    </>
  );
};

export default Footer;
```

<hr>

## 📤 Integreren

Het integreren van dit project was vrij gemakkelijk om op te zetten. Wij kozen ervoor om tijdens de ontwikkeling van dit project `Vercel` te gebruiken, zodat wij een live URL hadden waarop wij konden testen en de opdrachtgever voortgang konden laten zien. Deze sprint had voor de rest geen verassingen voor ons in petto. Wij hadden natuurlijk ook geen grote wijzigingen of nieuwe features doorgevoerd dus er was ook niet zoveel wat fout kon gaan.

<hr>

## 🔬 Testen

In deze laatste sprint waren alle features en pagina's samengevoegd en dit leek ons dan ook het beste moment om alles te testen op het gebied van performance en toegankelijkheid. De resultaten van deze tests staan hieronder.

Voor het testen van ons project hebben wij een aantal manieren gebruikt. Deze manieren waren: de keyboard test, testen met echte mensen en geautomatiseerd testen met lighthouse.

## ⌨️ Keyboard test

De keyboard test hebben wij uitgevoerd op onze applicatie door met onze `Tab` toets over de overzichtspagina en detailpagina heen te navigeren. Tijdens het gebruiken van onze tab toets keek ik dan of er een logische volgorde zat in de geselecteerde elementen en of alle elementen die geselecteerd moesten kunnen worden ook daadwerkelijk geselecteerd konden worden. Wij hadden tijdens het maken van zowel de overzichtspagina als de detailpagina rekening gehouden met keyboard navigatie dus deze test ging ook zonder problemen.

## 🙋 User test

Voor het uitvoeren van deze test heb ik mijn moeder (een schoenenfanaat) een test case voorgelegd waarbij zij op zowel een desktop device als op een mobiele device (telefoon) naar de homepagina moest gaan en hier een artikel moest selecteren dat zij interessant vond en vervolgens een gerelateerd artikel zoeken op de detailpagina en deze ook lezen.

Ik zag mijn moeder in eerste instantie wel een beetje zoeken, maar toen zij eenmaal op de detailpagina was had ze het al snel door. Ze vertelde mij dat ze het zo snel doorhad omdat gerelateerde artikelen vaak onder aan de pagina worden gezet dus dit was een goede ontwerpkeuze wat betreft de detailpagina.

## 🗼 Lighthouse

**Homepagina performance**

<img width="800" alt="image" src="https://github.com/boudewijnbout/shoesight/assets/45170095/297b7ee2-43ac-498f-94cf-b69a35656896">

**Detailpagina performance**

<img width="800" alt="image" src="https://github.com/boudewijnbout/shoesight/assets/45170095/bc132e4d-6899-4f19-abca-9e6fc3f3a153">

<img width="800" alt="Scherm­afbeelding 2023-01-26 om 21 58 31" src="https://user-images.githubusercontent.com/45170095/214949183-f1cf3f24-130f-4f2c-adc7-9a966eecbd31.png">

<hr>

**Homepagina toegankelijkheid**

<img width="800" alt="image" src="https://github.com/boudewijnbout/shoesight/assets/45170095/bde28761-831e-4f17-ab2f-e97902909c7f">

**Detailpagina toegankelijkheid**

<img width="800" alt="image" src="https://github.com/boudewijnbout/shoesight/assets/45170095/15fc85e5-ce4d-45a1-9258-f5f5402ab805">