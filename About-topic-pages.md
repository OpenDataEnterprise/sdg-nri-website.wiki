The files in the `topic` directory should be fairly straightforward to edit. The content in the file for each topic page is injected into the configured template when Jekyll rebuilds the site.

There are a few front matter items that should be in every topic page:

- `layout`
- `permalink`
- `topic-tag`

## Layout

The value of `layout` determines the template under which this page's content is rendered. This should currently be `resources-topic`.

## Permalink

This value specifies the relative URL path the page should be available under.

The navigation sidebar in the current `resources-topic` layout is designed to link each topic to a corresponding page under `/topic/{{ topic.tag }}`, where the `topic.tag` is the unique tag for the topic.

## Topic tag

This value lets Jekyll know which topic this page should be associated with. This is currently used for determining which topic link should be highlighted in the navigation sidebar.