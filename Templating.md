# Templating Engine
For a template engine, I wanted something simple, where I could just write regular HTML and then insert the templating options.

I have looked at three different ones: *Pug*, *EJS* and *Handlebars*. *Handlebars* stood out to me because its syntax looks really simple, almost like native JavaScript. Its helper function also looked a bit like plain JavaScript. *EJS* also works with normal HTML, but I find its syntax a bit unclear.

Installing *Handlebars* was a bit difficult. There seemed to be a lot of different versions. I am now using *express-handlebars*, because it is the first one I got working. Even with their own documentation, it did not work. Eventually I found a [Stack Overflow answer](https://stackoverflow.com/questions/69962757/typeerror-handlebars-is-not-a-function) that worked.

*Handlebars* has a lot of helpful built-in helpers, like if-else statements en for-each loops. There are also a lot more helper features I can install if I ever need them.

## Usage
Handlebars has helped me to write less HTML code by using templates. I only used the really simple stuff with some native helper functions like a for-each loop and an if statement.

```handlebars
{{#each data}}
<div class="advertisement">
	<a href="/advertentie/{{this._id}}"><h3>{{this.title}}</h3></a>
	<p>{{this.description}}</p>
	<img src="/upload/{{this.images.[0]}}" alt="">
</div>
{{/each}}
```	

I liked the simple syntax and it's file structure. This made the more difficult installation worth it.
It's a pity that autocomplete and *Emmet* don't understand what is going on and break the experience.

## Sources
- Salvino D'sa. (2021, November 14) TypeError: handlebars is not a function. Stack Overflow https://stackoverflow.com/a/69962894

- Handlebars. (2021, December 21) Built-in Helpers. HandlebarsJS. https://handlebarsjs.com/guide/builtin-helpers.html