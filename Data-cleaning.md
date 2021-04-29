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
### Unsplash API


