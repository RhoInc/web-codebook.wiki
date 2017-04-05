# User Requirements
Users can interact with a safety histogram in the following ways.

* See the codebook for a high level summary of the data set
* See the number of data columns and number and percentage of data rows displayed in the current view (updates with each user interaction)
* See the metadata provided for each variable
* Change the input on the pick a file filter, and see an updated chart
* Change the input on the group by filter, and see an updated chart
* Change the input on the data filters, and see an updated chart
* Display metadata when hovering over a bar

## Total Data Columns and Rows Shown
Displayed under the row of filters, this statement provides the total number of data set columns shown in the codebook. The statement also displays the number of data set rows in integers as well as the percentage of rows to one decimal place. The total number of columns is static when the user manipulates the data, but the number of rows shown changes. In the default view, all row data is included in the codebook, or 100%. When filters are used, the data shown in the codebook is manipulated and the number of data set rows shown at the top of the page may increase or decrease, depending on the variable selected. 

## Variable Metadata
Metadata is provided for each variable in bold text. This metadata includes the variable's name, label, type, and (if applicable) format. Below the metadata are the number of non-missing values, the number of missing values, and the number of unique values. Continuous variables are summarized graphically using a combination histogram/boxplot. Continuous variables are also summarized tabularly using the mean, standard deviation, min, max, median, and quartiles.

## Pick a File Filter
This drop-down menu is used to filter the files available to use within the codebook. One file can be selected to view its data at a time. The default file is set to the first data file in the associated data folder, but the default file can be adjusted to any file upon the project team's request. Users can select any file using this filter.  Selecting a file will display the file's data columns and their metadata as well as the data contained in the rows of the selected file.

## Pick a Group Filter
This drop-down menu is used to filter the data by a selected variable. One group variable can be selected at a time. The default group variable is set to none, but the default can be adjusted to any group upon the project team's request. Users can select any variable associated with the data file and may vary by data file. Selecting a group will display the file's data points by group.

## Filter by Column Filters
The chart can be configured to have any number of data filters. Each column provided in the data set can be loaded into a specified filter with a drop-down menu. These filters can be used to filter the data records captured in the codebook.

## Hover
By moving a mouse cursor over a continuous variable's bar in the chart, users can view metadata for some variables. Hovering the cursor over a particular bar will display the n and the range for that data point.