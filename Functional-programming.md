## Functional programming
TL;DR: je houdt je variabelen binnen de functies, cluttered daarmee niet de global scope en zorgt er zo voor dat je code alleen bestaat uit blokken die al geprocessede info eruit yeeten.


> = **_minder spaghetticode._**

> = **_minder 'onopvallende invloeden op andere stukken code'._**

> = **_minder bugs._**

# In a Nutshell
## Currying
Het deels invullen van een formule zodat je ‘m later volledig kan invullen (—> re-usable)     
- Bij declareren variabele: unbound     
- Bij gebruiken variabele (invullen): bound.     

## Object-oriented programming     
Was top om zo met meerdere programmeurs samen te kunnen werken aan een programma.     
Werd alleen steeds minder efficient naarmate de applicatie groter wordt.     

## **Functional** daarentegen:     
• Bugproof     
• Geautomatiseerd testen     
• Maakt gebruik van recursie     
• inFInItEloOps     
• Er bestaat geen state     
• Kost dan ook geen werkgeheugen (behalve bij het parsen)     
• Bij page refresh moet de hele f**\***g structuur weer worden doorlopen bij OOP     
• Als je programma klaar is, is het klaar.     
• Functies doen in principe maar 1 ding en da's herbruikbaar     
• Doet niets buiten hun eigen scope          
• Makkelijk te begrijpen wat er gebeurt     
• Soort fabrieksstraat;lopendebandwerk waarbij elk machientje een functie is     

## Procedural programming
• Zie je code als een soort boom die afgelopen wordt     
• Genereerde output dmv doorlopen van die boomstructuur      
• Blockscopes     
--> functies aanroepen     

**Imperative**: go-to statements (lineair je code doorlopen) 

### Wat mag wel?     
• Anonieme functies (middels arrowfunctions)     
• Functies hebben maximaal 1 argument en maximaal 1 returnwaarde(~argumentarray:return arguments) (unary function)
• Oneliners

```js
MaakUser()      
MaakNaam()       
MaakGeboortejaar()      
MaakEmailadres()      
CheckEmailadres()      
```

## Pure en impure functies
### Impure:
```js
function magSpelen(leeftijd) {
  return leeftijd >= PEGI
} 
```
_(pakt externe data)_


### Pure:
```js
function makeAdder(a) {
  return function (b) {
    return a + b
  }
}
```

```js
const add42 = makeAdder(42)
Console.log(add42(4))
```

## Higher-order functions
Dit is een functional pattern waarbij je een een functie als variabele gebruikt (en ook direct kan returnen).
Als je bijv over een array heen mapt en daar een transformatie op loslaat, hoef je niet eerst iets te doen als

```js
function removeWhitespace(data, variable) {
  const getrimdeVariabele = data.map((item) => {
    const trimmed = item[variabele].trim()
    return {[variable]: trimmed}
  })
  return getrimdeVariabele
}

```

maar kun je dat gewoon als volgt doen:

```js
function removeWhitespace(data, variable) {
  return data.map((item) => {
    return {[variable]: item[variable].trim()}
  })
}

```

## Immutability
Eigenlijk wil je niet continu de originele databron/input aanpassen, maar een nieuwe gemuteerde output geven.
Als ik bijv een array met objecten heb:
```js
const people = [
{
 naam: "Jan",
 mood: "boos"
},
{
 naam: "Nadie",
 mood: "blij"
},
{
 naam: "Levi",
 mood: "sad"
}
]
```
en daaraan de leeftijd wil toevoegen, dan wil ik niet die specifieke array editten. Ik wil dan de array gewoon aanroepen, deze modificeren door leeftijd te adden en vervolgens die array met naam+leeftijd+mood als nieuwe array hebben.

## Interesting takes
>  Vanaf nu heten IIFE’s dog’s balls
>
> —> runt 1 keer, valt daarna weg en valt niet meer te manipuleren
> - J. Sturkenboom

> "Gooi anders ook eens Object.freeze om je functie heen en zie waar je fout zit."


Elk programma dat je schrijft is niet meer dan .map, .filter en .reduce     
Schrijf eerst je filter;     
• Filter bijv wachtwoorden eruit     
• Map de achtergebleven gegevens naar een html-representatie     
• Reduce de output naar de browser als whateverweergave  

Deze is mooi: https://medium.com/poka-techblog/simplify-your-javascript-use-map-reduce-and-filter-bd02c593cc2d

Je kunt beter lege items niet zomaar eruit jassen, maar opvullen (- Danny)   

# Hoe heb ik dit toegepast?
_(en wat zou ik nog kunnen refactoren)_     
Ik heb zo veel mogelijk m'n filterfuncties opgedeeld in modules; zo bleef ik met steeds kleinere functies over.     
De data wordt per kolom middels promise chaining in 1 file gedaan om zo alles goed gescheiden te houden.     
Daarnaast heb ik geen global variables gebruikt, en gebruik ik alleen een soort for-loop binnen eleventy.        
   
Momenteel geef ik wel twee variabelen mee; de input, en bijbehorende variabele/columnnaam. Dit kan ik tackelen door de columnnaam gewoon in de data te verwerken/de naam daaruit te halen. Heb ik alleen geen tijd meer voor gehad, en is niet extreem vuil als ik het laat zoals het is.

Verder ben ik in _iedere_ functie eerst over de data aan het mappen; da's echt totaal niet functional en zou ik waarschijnlijk op kunnen lossen door in het begin van m'n promise chain te loopen en daarin door te gaan. Ook kan ik meer met arrowfunctions werken zodat ik niet continu `returnreturnreturn` gooi.
 
Ik ben/was wel van plan om alles verder door te refactoren waarbij ik oa dat fix, en uitkom op de filterfuncties van maar 1 input, en da's aangegeven in de code.## Functional programming
TL;DR: je houdt je variabelen binnen de functies, cluttered daarmee niet de global scope en zorgt er zo voor dat je code alleen bestaat uit blokken die al geprocessede info eruit yeeten.


> = **_minder spaghetticode._**

> = **_minder 'onopvallende invloeden op andere stukken code'._**

> = **_minder bugs._**

# In a Nutshell
## Currying
Het deels invullen van een formule zodat je ‘m later volledig kan invullen (—> re-usable)     
- Bij declareren variabele: unbound     
- Bij gebruiken variabele (invullen): bound.     

## Object-oriented programming     
Was top om zo met meerdere programmeurs samen te kunnen werken aan een programma.     
Werd alleen steeds minder efficient naarmate de applicatie groter wordt.     

## **Functional** daarentegen:     
• Bugproof     
• Geautomatiseerd testen     
• Maakt gebruik van recursie     
• inFInItEloOps     
• Er bestaat geen state     
• Kost dan ook geen werkgeheugen (behalve bij het parsen)     
• Bij page refresh moet de hele f**\***g structuur weer worden doorlopen bij OOP     
• Als je programma klaar is, is het klaar.     
• Functies doen in principe maar 1 ding en da's herbruikbaar     
• Doet niets buiten hun eigen scope          
• Makkelijk te begrijpen wat er gebeurt     
• Soort fabrieksstraat;lopendebandwerk waarbij elk machientje een functie is     

## Procedural programming
• Zie je code als een soort boom die afgelopen wordt     
• Genereerde output dmv doorlopen van die boomstructuur      
• Blockscopes     
--> functies aanroepen     

**Imperative**: go-to statements (lineair je code doorlopen) 

### Wat mag wel?     
• Anonieme functies (middels arrowfunctions)     
• Functies hebben maximaal 1 argument en maximaal 1 returnwaarde(~argumentarray:return arguments) (unary function)
• Oneliners

```js
MaakUser()      
MaakNaam()       
MaakGeboortejaar()      
MaakEmailadres()      
CheckEmailadres()      
```

## Pure en impure functies
### Impure:
```js
function magSpelen(leeftijd) {
  return leeftijd >= PEGI
} 
```
_(pakt externe data)_


### Pure:
```js
function makeAdder(a) {
  return function (b) {
    return a + b
  }
}
```

```js
const add42 = makeAdder(42)
Console.log(add42(4))
```

## Higher-order functions
Dit is een functional pattern waarbij je een een functie als variabele gebruikt (en ook direct kan returnen).
Als je bijv over een array heen mapt en daar een transformatie op loslaat, hoef je niet eerst iets te doen als

```js
function removeWhitespace(data, variable) {
  const getrimdeVariabele = data.map((item) => {
    const trimmed = item[variabele].trim()
    return {[variable]: trimmed}
  })
  return getrimdeVariabele
}

```

maar kun je dat gewoon als volgt doen:

```js
function removeWhitespace(data, variable) {
  return data.map((item) => {
    return {[variable]: item[variable].trim()}
  })
}

```

## Immutability
Eigenlijk wil je niet continu de originele databron/input aanpassen, maar een nieuwe gemuteerde output geven.
Als ik bijv een array met objecten heb:
```js
const people = [
{
 naam: "Jan",
 mood: "boos"
},
{
 naam: "Nadie",
 mood: "blij"
},
{
 naam: "Levi",
 mood: "sad"
}
]
```
en daaraan de leeftijd wil toevoegen, dan wil ik niet die specifieke array editten. Ik wil dan de array gewoon aanroepen, deze modificeren door leeftijd te adden en vervolgens die array met naam+leeftijd+mood als nieuwe array hebben.

## Interesting takes
>  Vanaf nu heten IIFE’s dog’s balls
>
> —> runt 1 keer, valt daarna weg en valt niet meer te manipuleren
> - J. Sturkenboom

> "Gooi anders ook eens Object.freeze om je functie heen en zie waar je fout zit."


Elk programma dat je schrijft is niet meer dan .map, .filter en .reduce     
Schrijf eerst je filter;     
• Filter bijv wachtwoorden eruit     
• Map de achtergebleven gegevens naar een html-representatie     
• Reduce de output naar de browser als whateverweergave  

Deze is mooi: https://medium.com/poka-techblog/simplify-your-javascript-use-map-reduce-and-filter-bd02c593cc2d

Je kunt beter lege items niet zomaar eruit jassen, maar opvullen (- Danny)   

# Hoe heb ik dit toegepast?
_(en wat zou ik nog kunnen refactoren)_     
Ik heb zo veel mogelijk m'n filterfuncties opgedeeld in modules; zo bleef ik met steeds kleinere functies over.     
De data wordt per kolom middels promise chaining in 1 file gedaan om zo alles goed gescheiden te houden.     
Daarnaast heb ik geen global variables gebruikt, en gebruik ik alleen een soort for-loop binnen eleventy.        
   
Momenteel geef ik wel twee variabelen mee; de input, en bijbehorende variabele/columnnaam. Dit kan ik tackelen door de columnnaam gewoon in de data te verwerken/de naam daaruit te halen. Heb ik alleen geen tijd meer voor gehad, en is niet extreem vuil als ik het laat zoals het is.

Verder ben ik in _iedere_ functie eerst over de data aan het mappen; da's echt totaal niet functional en zou ik waarschijnlijk op kunnen lossen door in het begin van m'n promise chain te loopen en daarin door te gaan. Ook kan ik meer met arrowfunctions werken zodat ik niet continu `returnreturnreturn` gooi.
 
Ik ben/was wel van plan om alles verder door te refactoren waarbij ik oa dat fix, en uitkom op de filterfuncties van maar 1 input, en da's aangegeven in de code.