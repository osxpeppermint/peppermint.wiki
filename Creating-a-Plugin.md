### What is a Plugin?

- the easiest way to extend Peppermint's core functionalities and make it fit your own needs
- a tool that runs on-demand (the user have to trigger it, by executing it) and sits on the Tools menu

### What languages to use?

Peppermint plugins can be written:

- CoffeeScript (this is the preferred one; though still a matter of taste)
- JavaScript
- ES6/Babel (*experimental*)

### Where do I start?

All you have to do is:

- create a folder with your Plugin's title and the extension `.ppPlugin`
- create to blank files in there: `info.json` and `script.coffee` (or `script.js` - if you choose JavaScript)

Generally, you have to follow this folder structure:

--[ My Plugin Title.ppPlugin ]
-------[ info.json ]
-------[ script.js ]

- *"My Plugin Title" is the title of the plugin as shown in the Tools menu.*
- *Obviously, any additional files can be added (e.g. as in the case of Preview-based plugins)*

### The description file (info.json)

    {
        "name"          : "MyPlugin",
        "category"      : "",
        "author"        : "",
        "author_email"  : "",
        "last_update"   : "",
        "shortcut"      : "",
        "scope"         : "Global"
    }

The only *required* options are: "name" (the name of the class/function as described in `script.js`) and "scope" (= the Spec/Language it is to be attached to. E.g. "C++", "JavaScript", "HTML", or "Global" for Spec-independent plugins).

### Writing the plugin (in CoffeeScript)

or... the *absolute minimum* `script.coffee`

      class MyPlugin extends $Plugin
            init:->
                  # Initialisation code to be executed once
                  # the first time the plugin runs

            run:->
                  # This is the core function
       
                  # Code to be executed, every time the user
                  # "runs" the plugin

            halt:->
                  # Termination/cleanup code to be executed
                  # when the plugin is terminated manually
                  # or a different plugin is executed


### Writing the plugin (in JavaScript)

or... the *absolute minimum* `script.js`

      function MyPlugin() {
            this.init = function() {
                  // Initialisation code to be executed once
                  // the first time the plugin runs
            }

            this.run = function() {
                  // This is the core function
       
                  // Code to be executed, every time the user
                  // "runs" the plugin
            }

            this.halt = function() {
                  // Termination/cleanup code to be executed
                  // when the plugin is terminated manually
                  // or a different plugin is executed
            }
      }
