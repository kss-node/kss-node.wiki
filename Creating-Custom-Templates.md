Unlike the original Ruby library, kss-node comes bundled with a command-line tool - this way, you should only need to supply a [Handlebars template](http://handlebarsjs.com/) to generate a static styleguide from scratch. To get started, make sure you've installed the module globally:

    npm install kss -g

You should now be able to type the following into your terminal (filling in the blanks of course), and have a working styleguide for your project:

    kss-node [Stylesheet Directory] [Output Directory] --css [Main CSS File]

Chances are things aren't quite right &ndash; for one, you'll want to modify the core template to match your site's markup, much like Github did for [its own styleguide](https://github.com/styleguide/css). So, you can create a new template to work on like so:

    kss-node --init [New Template Directory]
    cd [New Template Directory]

In this new directory you'll find a file called `index.html`. This is the main template file, used to generate all of your styleguide pages. There's also a directory called `public`, which is copied over to your generated styleguide and helpful for including external assets such as images or javascript files. Play around with these, and once you've made your changes, you can just use the `--template` flag to substitude the default template with your own:

    kss-node [Stylesheet Directory] [Output Directory] --css [Main CSS File] --template [Template Directory]

## Handlebars Helpers

Thanks to Handlebars, it's quick to get your own templates together. For example, here's what you could use to create a navigation bar for your styleguide:

``` html
<ul>
    {{#eachRoot}}
        <li><a href="section-{{reference}}.html">{{reference}}: {{header}}</a></li>
    {{/eachRoot}}
</ul>
```

To loop over each of the sections under this page and output their header/description, you could use:

``` html
{{#eachSection rootNumber}}
    <h1>{{header}}</h1>
    {{html description}}
{{/eachSection}}
```

Put simply, `{{#eachSection rootNumber}}` will "loop" over each section on the current page. You could reference
a specific section by using `{{#section "1.1"}}` too. Inside the section loop, you can use the following (to name a few):

* `{{header}}` - The title of this section.
* `{{html description}}` - The Markdown-formatted description for this section.
* `{{html markup}}` - The markup example for this section, as HTML.
* `{{markup}}` - The escaped markup example for this section.
* `{{reference}}` - The reference number for this section.
* `{{#eachModifier}}` - Another loop, for each modifier in this section.

Going deeper, you could output the description and examples for each modifier like so:

``` html
{{#eachSection rootNumber}}
    <h1>{{header}}</h1>
    {{html description}}

    {{#eachModifier}}
        <div class="modifier">
            <h1>{{name}}</h1>
            {{html description}}

            <div class="example">
                {{modifierMarkup}}
            </div>
        </div>
    {{/eachModifier}}
{{/eachSection}}
```

Check out the [handlebars template](https://github.com/kss-node/kss-node/blob/master/generators/handlebars/template/index.html) for a complete example in action.