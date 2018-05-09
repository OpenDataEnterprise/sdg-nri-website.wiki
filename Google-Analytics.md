This page is meant only to highlight project-specific caveats when using Google Analytics. For more detailed help with the usage of Google Analytics, please consult the [official documentation](https://support.google.com/analytics/?hl=en#topic=3544906).

## Events

Distinct from tracking page visits, Google Analytics uses [events](https://support.google.com/analytics/answer/1033068?hl=en) to track interactions within pages.

For this project, resource download counts are measured by tracking when a resource link has been selected as "click" events. In order to see a detailed breakdown of events, from the left-hand sidebar, select `Behavior` > `Events` > `Top Events`.

In the _Explorer_ panel, directly under the graph is a list of options after _Primary Dimension_:

- Event Category
- Event Action
- Event Label

![](images/ga-top-events-select-primary-dimension.jpg)

The resource link click events are all labeled with the link URL, so select `Event Label` to see which resources have been downloaded.
