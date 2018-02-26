The website is primarily built using Jekyll and Vue. Although not a first choice, the API is implemented in JavaScript (using [Express](https://expressjs.com/)) in order to unify the application API with the Forest Admin API and prevent the need for maintaining multiple API systems.

## How Jekyll is used

Jekyll takes all of the project files and builds them into a completed website (output under the `_site` directory by default). It is essentially the build system for the entire website.

In order for Jekyll to understand how to compose content from different files into complete pages, metadata known as _front matter_ must be placed at the top of each file. The beginning and end of a _front matter_ section are delimited by three dashes (i.e. `---`).

Directories and files that are **not** prefixed with an underscore (such as `_pages`) are considered _static assets_ (do not need to be compiled) and will be placed directly into the finished build without being further handled by Jekyll.

## How Vue is used

Vue uses modularized functionality through what are called _components_. Each component is a self-contained module that is inserted into the page when the JavaScript loads.

The Vue components are currently implemented as [_single-file components_](https://vuejs.org/v2/guide/single-file-components.html). The files containing the components and their templates should be located under `_app/vue`.

### Why was it done this way?

While the templating markup and JavaScript for the components is held within the component files, the styling has been left to the Sass system in Jekyll for the purposes of maintenance coherence.

Originally, the component templates were implemented as includes (i.e. under `_include`) in order to keep everything managed by Jekyll and prevent the fragmentation of templating into multiple systems. However, in the end, the templates were moved to single-file component files to keep them from unnecessarily cluttering the page markup, among other concerns.