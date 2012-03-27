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

Soon...