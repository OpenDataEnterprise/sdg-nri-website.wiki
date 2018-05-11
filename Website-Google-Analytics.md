## Configuration

The Google Analytics [tracking ID](https://support.google.com/analytics/answer/1008080?hl=en) for the website is configured via JavaScript and should be set in the appropriate environment's configuration file under `_app/config/` for the [SDG National Reporting Initiative website](https://github.com/OpenDataEnterprise/sdg-nri-website/).

Within each configuration file, you will see a configuration object named `config`. Set the `analyticsID` attribute (create it if it does not exist) to the tracking ID you want. Wait for the website to rebuild (or rebuild the site manually if required) and it should be using the newly configured tracking ID.

## Event Tracking

Please read the [official Google Analytics documentation on implementing event tracking](https://developers.google.com/analytics/devguides/collection/analyticsjs/events) for detailed guidance.

The only events being tracked are resource link clicks. This is performed using the `trackResource` method for the `resource-list` Vue component defined in `_app/vue/resource-list.vue`.
