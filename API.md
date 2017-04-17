Everything in this library is scoped under the webcodebook namespace:

# webcodebook
`object`

the webcodebook namespace represented as an object whose properties and methods provide access to the functions needed to create a [web codebook](), an [explorer](), or to initialize a stand-alone instance of one of the [charts]() used in the webcodebook. 

## webcodebook.createCodebook(element, config)
a factory to create a codebook.

**returns:** [`codebook`](codebook)

| Param | Type | Description |
| --- | --- | --- |
| element | `string` | CSS selector identifying the element in which to create the chart; defaults to `"body"` |
| config | `object` | config object specifying all options for how the chart is to appear and behave; see [Chart Configuration](Chart-Configuration) |