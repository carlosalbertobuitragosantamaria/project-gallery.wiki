## Project Gallery
This project is fairly simple. Actually it is now that I'm looking at it. When I was at it, it was very hard work.

I created an array of objects that displays information about several projects that I have created in the past (in this examples some values are omitted for simplicity):

```javascript
const cardsArray = [
    card1 = {
        id,
        img,
        alt,
        description,
        features: []
    },
    card1 = {
        id,
        img,
        alt,
        description,
        features: []
    }
    ...
} 
```

With this array I inserted the information into the HTML using titles, paragraphs, images and lists:

```javascript
cardsArray.forEach(card => {
    container.insertAdjacentHTML(
        'beforeend', 
        `<div class='card'>
            <div class='photo__container'>
                <img class='img' src= '${card.img}' alt='${card.alt}'>
            </div>

            <p class='card__description'>${card.description}</p>

            <button class='${card.id}'>Read more...</button>

            <div id='${card.id}', class='hide'>  // this element is hidden from the beginning
                <div class='features'>
                <p>Features:</p>
                <ul class='card__list'> 
                    <li class='card__list_item'>${card.features[0]}</li>
                    <li class='card__list_item'>${card.features[1]}</li>
                    <li class='card__list_item'>${card.features[2]}</li>
                    <li class='card__list_item'>${card.features[3]}</li>
                </ul>
                </div>
            </div>
        </div>`  
    );
});
```

And that's it really. The rest of the magic happens with CSS, which I can tell you about on the next page if you care to know. 