# Overview

The web codebook is a javascript library that provides a summary of any 2-dimensional data table with minimal user configuration. [Click here for can a live demo](https://rhoinc.github.io/viz-library/examples/0009-web-codebook-demo/example.html). When the page loads, the user sees a "codebook" providing a graphical data summary for each data column:

![Codebook - Charts](https://github.com/RhoInc/web-codebook/wiki/img/codebook_charts.png)

The user can also see a searchable, sortable data table:  

![Codebook - Table](https://github.com/RhoInc/web-codebook/wiki/img/codebook_data.png)

## Background

The web-codebook is inspired Frank Harrell's the excellent `summarize` method from the [hmisc R package](https://cran.r-project.org/web/packages/Hmisc/Hmisc.pdf) which creates concise data set summaries with minimal user configuration. Our goal was to create a web-based data summary that used the same general principles (concise data display, minimal configuration), but with added interactivity (filters, paneled displays, data listings) that is not possible in the static displays created by hmisc. 

## Typical Usage
Generally speaking, no configurations is needed to create a web-codebook. Just [load a json data set]() and initialize the chart like so: 

```javascript
webcodebook.createChart('#chartLocation', {}).init(data);
```

See the [API]() and [configuration]() pages for more details about custom configurations. 

## Example
- [Basic Example](https://rhoinc.github.io/viz-library/examples/0008-safetyExplorer-default/ae-table/index.html)
