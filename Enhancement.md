# Progressive Enhancement
Progressive enhancement makes sure a webpage is still useable when styles or scripts stop working for some reason. This also ensures that the site is more accesible.
This means you start with just HTML, than add the CSS and finish by adding JS where necessary.

## My component
For 'blok tech' I am focussing on making it possible to post an advertisement. To do this the user will need to use some kind of form. That is the part that I want to progressively enhance.

## Inspiration
I know *Marktplaats* has a pretty good experience for posting a advertisement, but unfortunatly it quickly breaks down when I remove the javascript. The first step is already impossible.

|![marktplaats choose category](./assets/marktplaats-find-category.png)|![marktplaats choose category whitout javascript](./assets/marktplaats-without-javascript.png)|
|---|---|
|Choosing a category with javascript|Choosing a category without javascript|

However, the form components for different steps are very usable, so I will be able to use them as inspiration.

|![marktplaats add photos](./assets/marktplaats-add-photo.png)|![marktplaats choose features](./assets/marktplaats-features.png)|
|---|---|
|Marktplaats add photos|Marktplaats choose features|  

All the forms I have tried, were al like this. They al needed javascript to work. Mostly because they needed acces to some kind of data or because they needed form validation. I don't think this is a good excuse however. I think it is possible to make it progresively enhanced.  

The search function of *Bol.com* is an example of something that is progressively enhanced.

With javascript the search works like normal. Without javascript it does not give suggestions, but it does still give results.

|![bol search with javascript](./assets/bol-search.png)|![bol search without javascript](./assets/bol-search-without-js.png)|
|---|---|
|Bol search with javascript|Bol search without javascript|

|![bol results without javascript](./assets/bol-results-without-js.png)|
|---|
|Bol results without javascript|

Without styles it technically stil works, but it is pritty much unusable.

|![bol search without styles](./assets/bol-search-without-css.png)|![bol results without styles](./assets/bol-results-without-css.png)![bol results without styles](./assets/bol-results-without-css2.png)|
|---|---|
|Bol search without styles|Bol results without styles|

## Server Side vs. Client Side
I think a lot of things that can be done with javascript in the browser, might be better to do with *Node.js* in the backend. This way if javascript gets enabled, the page is stil working.

For now I don't really know what is possible where, so I might change this later.

## API's
When a user posts a location to my application it makes sense to fill in the location data. To help the user with this I could maybe use the Google Maps API.
Here again I don't know yet what is possible.

## What if javascript is disabled?
Right now I have already made an input method for uploading images. When the javascript gets disabled the experience is a bit different, but still very usable.
So I think it will be possible to make the whole post form work with and without javascript.