# API Research
Because I'm making a site to find locations, I already knew I wanted to do something with location data. For my feature (the form to add locations), I thought the best way to help the user would be by autocompleting the address input field. But I also looked at what the native web API's could do.

## Autocompleting the location
I found a few options for an API that could help me with autocompleting an address. In the Netherlands, the most popular one is the *Postal Code Table*, but I would not be able to use that because it is very expensive.

I tried two other options: the *Algolia places API* and the *Google places API*.
I first tried the *Algolia API* only to find out they no longer have the places API since about a year ago. Then why does it still have a webpage and full documentation, just as if it is still available 😡.

Anyway, my last option was the *Google places API*. It is a paid API, but luckily I can use about 70 thousand request for free every month. They also have very good documentation, that made it really easy to implement it in my form.

The API is very simple. First I need to send the API key along with a callback function. The callback function in ```/js/location-autocomplete.js``` creates a new autocomplete instance and provides it with a text input and what field I want to get in the response.
```js
function initAutocomplete() {
	autocomplete = new google.maps.places.Autocomplete(

		locationInput, {
			types: [],
			componentRestrictions: { 'country': ['NL'] },
			fields: ['formatted_address', 'geometry'],

		})
}
```
Every time a user changes the text input, a new API call is send, and the API provides the UI with a dropdown of possible locations. Once the user picks a location, another function will get the details about the location I asked for.

```js
autocomplete.addListener('place_changed', () => {

	place = autocomplete.getPlace()
}
```

## Web API's
For web API's I looked at the *Mozilla Developer Network* (MDN) documentation. I realized I was already using the file API with my file input to display the images to the user. I did find that the input supports inputting multiple files, so I might remake my file input to use just one ```<input type=file>``` element.

I don't know if I will get this far, but the fetch API could be useful to send the form without reloading the page. This way, the user does not lose data until it is certain that the data is saved in the database.