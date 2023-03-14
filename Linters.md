# Linters & Formatters
Linters and formatters are used to check code for mistakes and notify you, or fix it themselves.

As mentioned in [Local Development Environment](https://github.com/joppekoops/blok-tech/wiki/Local), I use one formatter called ***HTML-CSS-JS Prettify*** Just like *Prettier* for *VS Code*. 

I later found out *Prettier* is also available for *Sublime*, but after I tried it, I found it is less configurable than *HTML-CSS-JS Prettify*. So I could not use the same settings.

Because it was recommended, I also installed ***Eslint***. Although it checks some very useful things, such as code standards I use, I find it also does some very annoying things. So I did not configure it to auto run on save. I now have to manually run it through the *Sublime* menus.

**Some of the annoying errors:**

![Annoying Eslint error](./assets/eslint-error1.png)

I don't see any unnecessary escaped characters.

![Annoying Eslint error](./assets/eslint-error2.png)

The variable is defined in another JavaScript file.

It also likes to fight my formatter sometimes:

![Eslint fighting my formatter](./assets/eslint-error3.png)

I want to choose one of the styles, but neither *HTML-CSS-JS Prettify* nor *Eslint* lets me configure this option.