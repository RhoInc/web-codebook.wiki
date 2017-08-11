Users can interact with a codebook in the following ways.

* See the codebook for a high level summary of the data set
* View a title for the codebook along with total columns shown
* Navigate to the codebook, data listing, and settings tabs
* View controls header along with totals rows shown
* Show/hide the codebook controls
* Change the input on the group by filter and see an updated chart
  * Change display type on categorical grouped variables 
* View a tab header that explains the tab's functionality
* Show/hide all of the charts in the codebook
* View a loading indicator when the system is processing input
* Hide columns by default using a custom setting
* Highlight a bar in a chart and see that subset of data highlighted in all charts 
* View the metadata provided for each variable
* Summarize categorical variables by rate or frequency
* Sort levels on categorical variables with more than 5 levels
* Change display type on categorical grouped variables 
* Change the input on the data filters, and see an updated chart
* Display metadata when hovering over a bar, histogram, dot plot, and data values
* View data listings
  * Search for a term
  * Sort the data listing by clicking on the column header
  * View data in multiple pages using pagination
* Update the codebook settings
  * Update filters and groups columns
  * Add custom labels to variables
* Update the codebook's data file

## Title
Above the navigation and controls is a header showing the name of the file in the following format: 'myFileName' Codebook. The name of the file used to create the codebook is inserted into the title. 

## Total Data Columns Shown
The header also displays the number of columns being summarized in the codebook. This statement provides the total number of data set columns shown in the codebook in integers as well as percentages to one decimal place. In the default view, column data is included in the codebook, or 100%. When columns are hidden or unhidden by the user, the number of data set rows shown at the top of the page may increase or decrease, depending on the variable selected. 

## Navigation Tabs
The codebook has navigation tabs so the user can access the codebook, data listing, and settings views. When less than 2 tabs are available to a user, the navigation tabs will be automatically hidden.

## Controls Header
The controls header is located at the top of the controls panel, underneath the navigation tabs. This header includes the title "Controls" to explain the content include below it.

## Total Data Rows Shown
The header also displays the number of rows being summarized in the codebook. The statement provides the total number of data set rows shown in the codebook in integers as well as percentages of to one decimal place. In the default view, all row data is included in the codebook, or 100%. When filters are used, the data shown in the codebook is manipulated and the number of data set rows shown at the top of the page may increase or decrease, depending on the variable selected. 
 
## Show/Hide Controls Button
Users can opt to show or hide the codebook controls. By clicking on the button in the top right of the codebook controls box, the controls will disappear when the user selects "Hide" and reappear when the user selects "Show". The controls included in the codebook controls box are the group by feature, show/hide all charts, and the filters.
 
## Group by Feature
This drop-down menu is used to group the data by a selected variable. One group variable can be selected at a time. The default group variable is set to none, but the default can be adjusted to any group upon the project team's request. Users can select any variable associated with the data file and may vary by data file. Selecting a group will display the file's data points by group.
Display Type:
Another feature that categorical variables assume when the data is grouped is the ability to display the data as paneled bar charts or as grouped dot plots. This feature is available for all categorical variables with 5 or fewer levels. The default is set to show the data as a paneled bar chart.

## Tab Header
The tab header is located directly below the controls and includes a text explanation of functionality of the given tab. This header also and introduces tab-specific controls, if applicable.
 
### Show/Hide All Charts
The "Show All Charts" and "Hide All Charts" buttons are located beneath the controls section in the codebook header. The "Show All Charts" button allows users to show all of the charts within the codebook on a single click and the "Hide All Charts" button allows users to hide all of the charts within the codebook on a single click. Charts can also be expanded or collapsed individually by clicking the grey arrow to the left of the variable name.
 
## Loading Indicator
This indicator appears when a user is grouping by a variable, highlighting, filtering, or manipulating the charts and the chart is processing the input. The indicator is intended to let the user know that the input has been received and the chart should update with the changes momentarily. 
 
## Hide Columns by Default
Users can implement settings in the object model that hides selected columns on default. This option to hide columns when a chart is loaded is dictated by the needs of the study team. These columns can still be accessed by changing the settings in the settings tab.

## Highlighting
Users can click on a bar to highlight that subset of the data. Once a bar is selected, the color of the bar will change from grey to orange. The codebook will also highlight that subset of data in all of the other charts in the codebook.  Once a bar has been highlighted, the number of records affected will be noted in controls title next to number of rows selected. Users can select multiple grey bars to highlight and add their values to the highlighted population. Selecting a bar with highlight will remove the highlight from that bar and all associated highlighted data. In addition to highlighting the selected data in the codebook, highlighted records will have an orange background in the data listing view and will be sorted to appear first in the data listing. Users can remove the highlight by selecting the "Clear Highlighting" button and the highlight will reset if the user selects a grouping variable, changes the file, or changes a setting in the codebook. 

## Variable Headers
A title each variable is provided in bold text. The header also includes the drop-down option to view the stats, meta, and value details of a chart. Stats details include the number of non-missing values, the number of missing values, and the number of unique values for categorical variables. Continuous variables are summarized using the mean, standard deviation, min, max, median, and quartiles. Meta details include the variable type. Values details include the most frequent values for a given variable and the remaining number of values not displayed. Users can also define properties in the config.meta object to be shown in the header for the variable summary on the codebook page.

## Chart Displays
Categorical variables will either be displayed as a horizontal or vertical bar chart. Categorical variables that contain 5 or fewer levels will be a horizontal bar chart and categorical variables with more than 5 levels will be rendered as a vertical bar chart. Continuous variables are summarized graphically using a combination histogram/boxplot. Charts can also include column metadata to the right of each vertical bar if the user chooses to include it.

## Total Data Columns and Rows Shown
Displayed under the row of filters, this statement provides the total number of data set columns shown in the codebook. The statement also displays the number of data set rows in integers as well as the percentage of rows to one decimal place. The total number of columns is static when the user manipulates the data, but the number of rows shown changes. In the default view, all row data is included in the codebook, or 100%. When filters are used, the data shown in the codebook is manipulated and the number of data set rows shown at the top of the page may increase or decrease, depending on the variable selected. When columns are hidden or unhidden, the number of columns changes.
 
## Variable Metadata
Metadata is provided for each variable in bold text. This metadata includes the variable's name, type, and most frequent values. If the most frequent values for a variable are a tie, the top few are listed alphabetically. To the right of the metadata, there are the number of non-missing values, the number of missing values, and the number of unique values for categorical variables. Categorical variables will either be displayed as a horizontal or vertical bar chart. Categorical variables that contain 5 or fewer levels will be a horizontal bar chart and categorical variables with more than 5 levels will be rendered as a vertical bar chart. Continuous variables are summarized graphically using a combination histogram/boxplot. Continuous variables are also summarized tabularly using the mean, standard deviation, min, max, median, and quartiles. Labels for each variable name can also be added within the settings to display a user-defined label next to each variable name.

## Summarize by:
Categorical variables can be summarized by rate or frequency. The default is to show the data by rate, which shows the data as a percentage. When the user selects to summarize the data by frequency, the data changes to counts.

## Sort Levels:
Categorical variables with more than 5 levels will show the option to sort the levels alphabetically, in ascending, or in descending order. The default is to show the data in alphabetical order.

## Filter by Column Filters
The chart can be configured to have any number of data filters. Each column provided in the data set can be loaded into a specified filter with a drop-down menu. These filters can be used to filter the data records captured in the codebook. If the data is filtered down to values that do not match any data points, then a message will display stating “No values selected. Update the filters above or load a different data set.”
 
## Hover
By moving a mouse cursor over a continuous variable's bar in the chart, users can view metadata for some variables. Hovering the cursor over a particular bar will display the n and the range for that data point. Hovering over a vertical bar will display metadata (n and an additional variable) and hovering over a horizontal bar will display metadata (variable, n, percent, and number and line corresponding to difference from overall rate). Hovering over one of the data values listed underneath a categorical variable will display the n and hover over the "…" in a variable with continuous data will display the number of values not shown. When categorical data is grouped, users can hover over a grouped dot plot to display its metadata (variable, n, and percent).

## Data Listing Tab
The data listing tab takes the user to another screen to view the underlying data records in the codebook. The data captured here can be filtered and grouped like the codebook. 
 
### Search box:
This view allows the user to search for a specific term to locate it in the data. To initiate this feature, users can type text into the box and the entry automatically searches through the data listing and displays results with matching text. To return to the default view, the user can click in the search box and delete the entered text.
 
### Sort using Column Header:
Users can click on a column header and sort the data within a column in ascending and descending order. The first time a user clicks the column header, the column is sorted in ascending order and a box appears above the data listing containing the variable name that has been selected and an arrow indicating the direction of the ordered data. When a user clicks the column header a second time, the data will be sorted in descending order and the direction of the arrow in the box above the data listing will change to match the new sort. The box containing the variable name can be closed out.

### Pagination
On the bottom of the page in the data listing, there is pagination and links to other pages of records. Each page defaults to show 25 records, so the pagination allows users to explore more data records than what is presented on the default page.
 
## Settings Tab
The settings tab takes the user to another screen to view and edit the codebook settings. These settings include manipulating the ability to group by, filter by, and hide variable columns.
 
### Update filter and group columns
When the settings column is accessed, users can choose to add or remove columns from the codebook interface by checking or unchecking a box in a row with the column. Users can manipulate a column's ability to group by, filter by, or hide that variable.

### Add Labels
Users can add labels for each variable name can also be added within the settings to display a user-defined label next to each variable name; these labels will also appear in the data listing tab when a user hovers over the variable name.

## Files Tab
The files table takes users to another screen to view files that can be loaded into the codebook. The tab shows a list of available files, and once a file is selected, a codebook is created for that file. The title, row count, and column count updates when a new file is selected.