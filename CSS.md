In this project I started with all the HTML rendered correctly with no CSS. Then I made a few tests:

* It is screen reader - proof.

This simple test usually highlights some error, whether it is spelling mistakes or structural mistakes (Have you ever read only the titles and see if they make sense on their own? Most people skim websites by just reading titles)

* You can navigate through buttons or any interactive elements with the tab key.

Some people struggle using a keyboard and so it's important to include them in your conversation.

## Viewport

After that I begin styling. The first magical tricks I used are:

```javascript
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Apple introduced this meta tag in 2007 with the release of the iPhone. 

Note that this tag goes in the `<head>` of the HTML file and not CSS.

The `viewport` is the visible area of the webpage, so for example on a desktop you can resize the window to make it smaller and so part of the site may be hidden and you would need to scroll sideways to see the hidden content. 

The meta tag above is saying the viewport should be as wide as the width of the device, therefore we don't need to scroll sideways anymore which is good news. 

`initial-scale = 1` means the page renders at 100% the width of the the viewport, which is the width of the device.

## Max-width

The second bit of magic is this:

```javascript
img {
    max-width: 100%;
}
```

All this bit of code is saying is:
*  All images should grow to be a maximum of 100% of their size.
*  The image will scale to display as large as it can within their constrain (a `div` or the viewport).

These two pieces of code should make the site responsive to all screen sizes. 

## Flexbox

We have several sections or cards that display a picture and some description related to it. 

On small screens content is displayed vertically, since we have the restriction of our viewport. All we need to do is style our cards as we wish.

On bigger displays we want to show the cards side by side, and here's when `flexbox` becomes useful:

```javascript
@media screen and (min-width : 800px) {
  
    .cards__container {
        display: flex;
        flex-wrap: wrap;
    }
}
```

The above code display the cards side by side but allows them to spread several rows `flex-wrap: wrap;` if needed.

## Show More...

Each card has some information that is hidden from view and can be accessed by clicking a button:

First we set the element to `position: absolute;` and its parent element to `position: relative;`.

Then all we need is an event listener to remove the class with `display: none`:

```javascript
const buttons = document.querySelectorAll('button');

buttons.forEach(button => {
    const id = button.className;
    const showMore = document.getElementById(`${id}`); 

    button.addEventListener('click', () => {
        showMore.classList.toggle('hide');
    });
});
``` 

In order to make this work, each card was set so as to have the button's class the same as the element's id (the one we want to show).

For example, in `card1`:

` const id = button.className` returns `card1`

and 

```javascript
const showMore = document.getElementById(`${id}`)
```

 returns the element we're trying to manipulate.

 