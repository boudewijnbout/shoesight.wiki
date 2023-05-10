# Basis

Alle programmeurs hebben een persoonlijke voorkeur als het gaat om code structureren, maar bij het werken in een team is het belangrijk dat er duidelijke regels zijn die er voor zorgen dat onze codebase overzichtelijk en netjes blijft.

## Branches

Wij hebben er als team voor gekozen om een structuur aan te houden voor onze branch namen waarbij het nummer en de naam van de desbetreffende issue die bij een branch hoort centraal staan. Hierdoor zien onze branch namen er als volgt uit:

> `25-create-footernav-component`

> `20-create-highlightarticlelarge-component`

## Commits

Op het gebied van commits hebben wij er samen voor gekozen om gebruik te maken van `conventional commits`. Wij hebben hiervoor gekozen, omdat dit de commit messages netjes en overzichtelijk houd en dit ook bijdraagt aan het overzichtelijk houden van onze codebase.

Zo zien onze commit messages er nu als volgt uit:

> `feat: Created footernav component`

> `fix: Navbar overflow bug`

Lees hier meer over [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)

## Pull requests

Binnen ons team hebben wij er voor gekozen om onze `main` branch op slot te zetten, zodat hier niet direct naar gepushed kan worden en er dus altijd eerst een pull-request gemaakt moet worden. Hier komt nog bij dat de pull request altijd door minimaal 1 persoon goedgekeurd moet worden voordat de merge kan plaatsvinden. Hierdoor proberen wij de kwaliteit van onze code zo hoog mogelijk te houden en elkaar te wijzen op foutjes en/of verbeteringen. Bovendien draagt dit ook weer bij aan het behouden van een schone codebase.

Wij hebben er ook voor gekozen om net zoals bij de branches een bepaalde naam structuur aan te houden voor onze pull requests. Deze is als volgt: 

> `<issue id> - <titel>`

Hierdoor zien de namen van onze pull requests er zo uit:

> `25 - create footernav component`

> `20 - create hightlightartcilelarge component`

## Comments

Comments zijn voor ons enorm belangrijk binnen dit project, maar wij hebben als team wel afgesproken dat wij het gebruik van comments proberen te minimaliseren behalve als een comment echt nodig is. Dit betekend dat wij proberen om logische of vooruitstrevende zaken in onze code niet te commenten. Wij proberen alleen de code te commenten als er echt een uitleg nodig is omdat de code dusdanig ingewikkeld is.