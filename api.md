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
For web API's I looked at the *Mozilla Developer Network* (MDN) documentation. 

### File API
I realized I was already using the file API with my file input to display the images to the user. I did find that the input supports inputting multiple files, so I am going to remake my file input to use just one ```<input type=file>``` element.

**The code before where I used multiple inputs:**

```html
<fieldset id="images">
	<legend>Upload afbeeldingen</legend>
	<input type="file" required >
	<input type="file" required>
	<input type="file" required>
	<input type="file" required>
	<input type="file" required>
</fieldset>
```

**Now I use just one input:**

```html
<div class="form-group">
	<label for="images">Voeg afbeeldingen toe</label>
	<div class="input file-input">
		<div class="image-list"></div>
		<input type="file" name="images" id="images" multiple accept="image/">
	</div>
	<p>Voeg zowel foto's toe van de gehele locatie als van belangrijke detail.</p>
</div>
```

With file API in javascript I add the images to an array and display them in the ```<div class="image-list"></div>```.

```js
uploadInput.addEventListener('change', () => {

	if (uploadInput.files.length == 0) {
		return
	}

	for (let i = 0; i < uploadInput.files.length; i++) {
		images.push(uploadInput.files[i])
	}
})
```


### fetch API
I also use the fetch API to send my form data to the server. To make sure the form still works without javascript I used the default elements such as the submit button and disabled their default action with javascript. You can read more about this on [Client-Side Component](https://github.com/joppekoops/blok-tech/wiki/Component)

```js
fetch(endPoint, {
	method: 'POST',
	headers: {
		Accept: 'application/json'
	},
	body: formData
}).then(response => response.json()).then(data => {
	if(data.success) {
		submitButton.classList.remove('loading')
	}
})
```