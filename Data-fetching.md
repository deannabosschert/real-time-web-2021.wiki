# Data fetching

Ik haal mijn data op uit de Unsplash API, en uit een gekoppelde MongoDB database.

## Unsplash API
Dit is een beetje een matige structuur; je zou het tweede deel in principe ook in een .catch kunnen verwerken ~maar dat kreeg ik na veel pogingen niet aan de praat~.

De API heeft zelf geen automatisch Plan-B wanneer er een request wordt gedaan met een faulty query, dus ik heb er voor nu een zo opgesteld.
Als er niets kan worden gevonden met de category die de user heeft ingevoerd, worden er gewoon 4 _random_ foto's opgehaald.

Idealiter wil je hier iets van een tussentijdse query-check tussen zetten.


```js
function getData(category) {
  try {
    return fetch(`https://api.unsplash.com/photos/random/?count=4&query=${category}&client_id=${process.env.API_KEY}`)
    .then(res => res.json())
    .then(data => {
      if (data.errors) {
        return fetch(`https://api.unsplash.com/photos/random/?count=4&client_id=${process.env.API_KEY}`)
         .then(res => res.json())
      } else {
        return data
      }
    }) 
  }
  catch (err) {
    console.error(err)
  }
}
```

## Database
Ik haal de resultaten op uit de database, sorteer deze dan middels de method `sort` van MongoDB zelf, reduceer de data tot de eerste 10 (dus; de 10 met de hoogste scores) en zet dit om naar een bruikbare Array.

```js
async function getScoreboard() {
  try {
    return MongoClient.connect(url, options)
      .then(client => {
         return client.db(dbName).collection('unsplash_scores').find({}).sort([["score", -1]]).limit(10).toArray()
      })
  } catch (err) {
    console.error(err)
  }
}
```

Zodra een vote session is afgelopen, store ik de voteresultaten één voor één in een database.
Voor iedere 'winnende' foto check ik eerst of deze al in de database voorkomt; zoja, dan update ik alleen de value van de property "score" met +1. Indien de foto nog niet in de database voorkomt, insert ik deze. Aangezien dit een async functie is en het risico op dubbele insert wellicht wat hoger is daardoor, heb ik de MongoDB-method `multi: true` toegevoegd; dit handelt eventuele duplicate inserts af.

Ik had graag gewoon 1x de connectie geopend, bovenstaande doorlopen en daarna 1x gesloten, maar dat handelde MongoDB niet zo lekker (heb het op veel verschillende manieren geprobeerd..) dus is dit voor nu een werkende oplossing.


```js
async function addToScoreboard(data) {
  data.map(async (data) => {
    const client = await MongoClient.connect(url, options)
    await client.db(dbName).collection('unsplash_scores').findOneAndUpdate({
      "id": data.id
    }, {
      $inc: {
        "score": 1
      },
      $setOnInsert: {
        id: data.id,
        url: data.url,
        width: data.width,
        height: data.height,
        color: data.color,
        alt_description: data.alt_description,
        photographer: data.photographer,
        location: data.location,
        photoid: data.photoid
      }
    }, {
      upsert: true,
      multi: true,
    })
    client.close()
  })
}
```
