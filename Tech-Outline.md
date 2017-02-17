v0.1 
- framework

- prep the data preprocess(data)
 - Set config defaults
 - pre-parse the data frame
 - get a list of variables 
 - for each variables calculate:
   - with a "type" (cont. vs. cat.) - getVarType(data, value_col)
   - for continuous calculate summart stats - getContSummary(data, value_col)
   - for categorical calculate freqs./props - getCatSummary(data, value_col)


- draw the codebook
 - init function
 - render a row for a given variable (just the divs) - renderRow(codebook)
 - render a data summary chart - renderRowChart(codebook)
 - render the data summary text - renderRowSummary(codebook)

- codebook obj
 - raw_data
 - filtered_data
 - config
 - config.vars
 - summary_data = [
		{
			values_col:"sex",
			"type":"categorical",
			stats:{
				counts:[{value:male,n:10,prop:.3},...]
		}

}}]