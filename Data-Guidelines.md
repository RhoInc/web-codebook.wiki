# Data Guidelines

Codebooks are initialized using JSON data files that match the format created by [d3.csv()](https://github.com/mbostock/d3/wiki/CSV) - basically an array of objects, where each object represents a row of data. There are no other data requirements for the web-codebook, but users are likely to experience browser performance issues with very large data sets (>10k rows). 