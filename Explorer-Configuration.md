# Overview

The `webcodebook.createExplorer()` method is a simple method that allows users to use the web-codebook library on several  different data sets from a single web page. Parameters for the settings object are described in detail below. 

# settings 

`object`

an object passed to `webcodebook.createExplorer()` which controls the settings and appearance of the explorer.

## settings.files

`array` or `object`

An array of objects describing files and settings used to create `codebook` objects.

**default:** none

### files[].label

`string`

A brief description of the file used in the select dropdown. 

**default:** none

### files[].path

`string`

The location of a csv file to be parsed using `d3.csv()` and then used to create a codebook.

**default:** none

### files[].settings

`object`

A settings file appropriate for `webcodebook.createCodebook()`. See config documentation [here](https://github.com/RhoInc/web-codebook/wiki/Codebook-Configuration).

**default:** none
 
