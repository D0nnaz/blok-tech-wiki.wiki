Write about how you implemented linters and how you researched them.

### What linters did you research and why did you chose a specific linter to install into your project?
JSHint en JSLint zijn beide linters voor JavaScript, maar hebben minder configuratiemogelijkheden dan ESLint. Hoewel ze wel enige waarde kunnen bieden, heb ik gekozen voor ESLint vanwege zijn populariteit, uitgebreide configuratiemogelijkheden en brede community-ondersteuning.

Voor CSS-linting was CSSLint een andere optie die ik overwoog. Hoewel het een goede keuze kan zijn voor basis-CSS-linting, heeft het minder geavanceerde functies en aanpasbaarheid in vergelijking met Stylelint. Stylelint biedt meer dan 100 ingebouwde regels, ondersteunt plugins voor aangepaste regels en heeft een sterke focus op moderne CSS-syntax en functies.

Uiteindelijk heb ik gekozen voor ESLint en Stylelint vanwege hun populariteit, uitgebreide configuratiemogelijkheden, brede community-ondersteuning en geavanceerde functionaliteiten. Deze linters stellen me in staat om consistente codekwaliteit te handhaven en mogelijke fouten in zowel mijn JavaScript- als CSS-code te verminderen.

### What formatters did you research and why did you chose a specific linter to install into your project?
Na het onderzoeken van verschillende formatters, heb ik ervoor gekozen om bij Prettier te blijven voor mijn project vanwege verschillende factoren. Ten eerste heeft Prettier een breed scala aan taalondersteuning, waardoor het geschikt is voor meerdere programmeertalen, waaronder JavaScript, CSS en HTML. Verder gebruikte ik prettier al langer en vond ik dat tot op de dag van vandaag prima werken. Anderen zijn vaak afhankelijk van een linter of ondersteunen maar 1 taal.

### How are your linters and formatters being used? Through NPM run script? With an extension in your code editor?
In mijn ontwikkelingsproces gebruik ik code-editor-extensies om mijn linters en formatters te integreren. Ik installeer de relevante extensies in mijn code-editor, zoals ESLint, Stylelint en Prettier. Vervolgens configureer ik de linters en formatters door specifieke regels en instellingen toe te voegen aan het package.json-bestand van mijn project.


### How did you configure the linters and what rules are you using?
Om ESLint te configureren, heb ik de module.exports syntax gebruikt in een JavaScript-bestand, genaamd .eslintrc.js.

* module.exports = {
*   env: {
*     node: true, // Hiermee worden de Node.js globale variabelen ingeschakeld
*     browser: true, // Hiermee worden de browser globale variabelen ingeschakeld
*     commonjs: true, // Hiermee worden de CommonJS globale variabelen ingeschakeld
*     es6: true, // Hiermee worden de ES6 globale variabelen ingeschakeld
*   },
*   extends: "eslint:recommended", // Hiermee wordt de aanbevolen ESLint-configuratie uitgebreid
*   overrides: [], // Hier kunnen aanvullende configuraties voor specifieke bestanden of mappen worden toegevoegd
*   parserOptions: {
*     ecmaVersion: "latest", // Hiermee wordt aangegeven dat de nieuwste ECMAScript-versie wordt gebruikt
*   },
*   rules: {
*     "linebreak-style": ["error", "unix"], // Hiermee wordt Unix-stijl voor regelovergangen afgedwongen
*     quotes: ["error", "double"], // Hiermee worden dubbele aanhalingstekens afgedwongen voor strings
*     semi: ["error", "always"], // Hiermee wordt afgedwongen dat er altijd puntkomma's aan het einde van regels staan
*     indent: ["error", 2], // Hiermee wordt een inkeping van 2 spaties afgedwongen
*     camelcase: "warn", // Hiermee wordt een waarschuwing gegenereerd als camelCase-notatie niet wordt gebruikt
*   },
* };

Om Stylelint te configuren gebruik ik de settings.json.

 * "rules": {
 * "color-no-invalid-hex": true, // Voorkomt het gebruik van ongeldige hexadecimale kleurwaarden.
 * "declaration-block-no-duplicate-properties": true, // Voorkomt duplicatie van eigenschappen in een declaratieblok.
 * "string-quotes": "double", // Specificeert dat dubbele aanhalingstekens moeten worden gebruikt voor tekenreeksen.
 * "property-no-unknown": true, // Waarschuwt voor het gebruik van onbekende eigenschappen.
 * "block-no-empty": true, // Voorkomt lege blokken.
 * "selector-no-unsupported-media-feature": true, // Controleert of er geen onondersteunde mediafuncties worden gebruikt in selectors.
 * "unit-no-unknown": true, // Waarschuwt voor het gebruik van onbekende eenheden.
 * "declaration-block-no-shorthand-property-overrides": true, // Voorkomt het overschrijven van shorthand eigenschappen met individuele eigenschappen in een declaratieblok.
* "selector-pseudo-element-no-unknown": true, // Waarschuwt voor het gebruik van onbekende pseudoelementen in selectors.
 * }

Comments zijn gegenereerd door chatGPT
