# Data cleaning

## Server-side
### Unsplash API

Nadat ik de data heb opgehaald, reduceer ik het tot:

```js
function cleanData(data) {
  return data.map(data => {
    return {
      id: data.id,
      url: data.urls.regular,
      width: data.width,
      height: data.height,
      color: data.color,
      alt_description: data.alt_description,
      photographer: data.user.name,
      location: data.location.title
    }
  })
}
```

### Data emitten

Zodra de data heen-en-weer is gegaan, en de clients in een room zitten en hun data gemerged is, voeg ik een photoID toe aan iedere roomPhoto.
Hierdoor kan ik client-side de foto's door elkaar husselen in het formulier.

```js
function addID(array) {
  return array.map((x, i) => {
    x.photoid = i + 1
    return x
  })
}
```

### Result ontvangen
Zodra de user diens vote heeft uitgebracht op de foto's, worden de gekozen foto's uit de formdata weer gematched aan de roomfoto's in het room-object.

```js
function matchFormtoRoomPhotos(data, results) {
  let roomPhotos = data.room.roomPhotos
  
  return results.map(photo => {
    return roomPhotos.filter(item => item.id == photo)
  })
}
```

### Results ontvangen
Hierna wordt er gekeken of de resultaten van beide users al binnen zijn; er wordt gezocht naar of het roomnummer al voorkomt in de `quizResults`-array.

Indien dat nog niet zo is, worden de gekozen foto's van de user die al 'klaar' is, wel vast getoond op diens scherm, en diens gekozen foto's toegevoegd aan de `quizResults`-array onder `chosenPhotos` in het dataobject van de room.

Indien dat wel al zo is, worden diens foto's toegevoegd aan de chosenPhotos-array, flattened, in een Set gestopt (wat ook de duplicates eruit haalt!) en deze resultaten teruggestuurd naar de room.

```js
function checkUserMatches(data, chosenPhotos) {
  const resultArray = quizResults.find(element => element.room.roomID == data.room.roomID)
   if (resultArray != undefined ){
     resultArray.room.chosenPhotos.push(chosenPhotos)
     const bothChosenPhotos = [...new Set(resultArray.room.chosenPhotos.flat())]
      io.to(data.room.roomID).emit('results', bothChosenPhotos, 'showResults')
  } else {
    quizResults.push(data)
    io.to(data.room.roomID).emit('results', chosenPhotos, 'hideResults')
  }
}
```

## Client-side

### Start game-  fotoduo's maken
De te kiezen foto's worden uit het room-object gehaald en om-en-om in duo's gezet.
Ik vind dit wel een lelijke notatie, wellicht kan ik hiervoor beter eroverheen mappen en een aparte functie shufflePhotos aanmaken.

```js
function startGame(data) {
  const photos = data.room.roomPhotos

  photoduo1 = [photos[0], photos[6]] 
  photoduo2 = [photos[1], photos[7]] 
  photoduo3 = [photos[4], photos[2]] 
  photoduo4 = [photos[5], photos[3]] 

  renderFormPhotos(photoduo1, 1)
  renderFormPhotos(photoduo2, 2)
  renderFormPhotos(photoduo3, 3)
  renderFormPhotos(photoduo4, 4)
  toggleNone(".photographForm")
  scrollView(".photographForm")

  handleForm(data)
}
```


### Form samenstellen
Per foto wordt er een passende label+input aangemaakt op basis van de gegeven data, en gerenderd naar de user.

Wederom een imo lelijke notatie.

```js
function renderFormPhotos(data, question) {
  const questionPhotos = document.querySelector(`.q${question}-photos`)

  let div1 = document.createElement("div")
  let div2 = document.createElement("div")
  let photoA = `
    <label for="photo${question}a"><span>Photo ${question}- option A</span>
      <input type="radio" name="photo${question}" value="${data[0].id}" id="photo${question}a checked">
      <img src="${data[0].url}" alt="${data[0].alt_description}"</label>`

  let photoB = `<label for="photo${question}b"><span>Photo ${question}- option B</span>
      <input type="radio" name="photo${question}" value="${data[1].id}" id="photo${question}b">
      <img src="${data[1].url}" alt="${data[1].alt_description}"
    </label>`

  div1.innerHTML = photoA
  div2.innerHTML = photoB

  questionPhotos.appendChild(div1)
  questionPhotos.appendChild(div2)
}
```


