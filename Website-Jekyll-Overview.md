## Introduction

[Jekyll](https://jekyllrb.com/docs/home/) is a static site generator that constructs web pages from smaller written parts. This promotes flexibility and code reuse. For the SDG National Reporting Initiative website, to keep the architecture extensible and reduce strict dependency on Jekyll, the role of Jekyll has been minimized into strictly being a page build system, with [Webpack](https://webpack.js.org/) handling the preparation of most assets.

## How it Works

Since the scope of this section is not to provide a complete understanding of how Jekyll works, but rather how it is used for this project, for Jekyll-specific questions, you can familiarize yourself with the [official Jekyll documentation](https://jekyllrb.com/docs/home/).

Jekyll does have a few components it uses that you should be familiar with:

* [Front Matter](https://jekyllrb.com/docs/frontmatter/)
* [Includes](https://jekyllrb.com/docs/includes/)
* [Templates](https://jekyllrb.com/docs/templates/)
* Pages

### Front Matter

The front matter is simply the Jekyll-specific metadata you'd like to provide for any file to be processed by Jekyll. The data included here can be used by Jekyll to understand how to build the page.

### Includes

Located in the `_includes` directory, includes are "snippets" that can be injected into specific locations on other pages or templates. This is useful if you have a repeated segment across multiple pages.

For example, it's common to have a page head section as an insert and a page footer section as another insert. Since most websites have the same head and footer structure for every page, instead of having to edit the headers and footers in every page, _only the includes need to be edited_. When Jekyll builds the pages, the changes are then reflected on every page using those includes.

### Templates

Typically located in the `_layouts` directory, templates provide a standard structure into which both includes and page content can be injected.

Templates should have a special [Liquid](https://shopify.github.io/liquid/) templating tag `{{ content }}` where any page using the template is inserted into.

### Pages

Page files are a little more flexible and nebulously defined in Jekyll. They can define full pages by themselves, or content to be inserted into a broader template. Pages operate with templates similarly to how _includes_ work.

Page files use templates by defining a template in their front matter.

For the SDG National Reporting Initiative website, any pages not expected in the root directory (i.e. `index.html` and `404.html`) should be located within the `_pages` directory.

### Jekyll Builds

When Jekyll runs a site build, typically kicked off by running the `jekyll build` or `jekyll serve` commands, it combines includes, pages, and templates into the finished pages which comprise the site. Whenever changes are made to the page components, Jekyll has to run a build to reflect those changes.

Jekyll automatically outputs its builds into the `_site` directory.