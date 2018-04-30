The files under `_pages/topic` contain the description content for each topic, which is injected by Jeykll into the topic page template.

There are a few front matter items that should be defined for every topic page:

- `layout`
- `permalink`
- `title`
- `topic-tag`
- `show-resources`

## `layout`

The value of `layout` determines the template under which this page's content is rendered. This should specifically be set to the topic page layout.

## `permalink`

This value specifies the relative URL path the page should be available under.

The navigation sidebar on topic pages links each topic to a corresponding page under the `/topic/` URL path.

## `title`

This value is fairly self-explanatory. The title should be set to value of the topic's label.

## `topic-tag`

This value is the the one-word tag that uniquely identifies the topic and is used for determining which link (i.e. the active topic) should be highlighted in the topic navigation sidebar.

## `show-resources`

This value determines whether or not the `resource-list` Vue component, which displays any topic-specific resources, should be loaded for the page.