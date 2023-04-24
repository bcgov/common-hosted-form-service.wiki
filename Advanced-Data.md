[Home](https://github.com/bcgov/common-hosted-form-service/wiki) > [Form Builder Components](https://github.com/bcgov/common-hosted-form-service/wiki/Form-Builder-Components) > **[Advanced Data](https://github.com/bcgov/common-hosted-form-service/wiki/Advanced-Data)**

![image](https://user-images.githubusercontent.com/87393930/233499960-de7d2c9b-a3ad-43c8-90f7-cee8e64a4094.png)

# On this page:

* [Hidden](#Hidden)    
* [Container](#Container)
* [Data Map](#Data-Map)
* [Data Grid](#Data-Grid)
* [Edit Grid](#Edit-Grid)
* [Tree](#Tree)

## Hidden
**[Back to top](#top)**

The Hidden component is more of an open-ended tool to be used within the form or application.  While there is no front-end widget or display for hidden components, the component will be visible within the form builder. The Hidden component can handle behind-the-scenes calculations or logic needed to facilitate more advanced workflows on your form or application.

## Container
**[Back to top](#top)**

A Container is a wrapper around a set of fields, similar to a Field Set. What makes the Container unique is the way the data is stored. The fields inside the Container are put into an object with the container key. This is useful for creating more complex objects and data sets within your form.

## Data Map
**[Back to top](#top)**

A Data Map component allows users to create key/value pairs. Both the key and the value fields can get the values while filling out the form. New pairs can be added to the form by the 'Add Another' button and removed by the 'X' (Remove Row) button.

## Data Grid
**[Back to top](#top)**

Data Grids allow users to add a grouping of components on a line item grid. Users can then add multiple rows of the component grouping inside the Data Grid. Additionally, any number of grids can be added within a form, which is especially useful when needing the ability to add or duplicate multiple fieldsets.

You can create multiple rows of data to create a set of Data points.
Use the Data Grid Component in the Form Builder to start creating new rows.

On this page:
* [Data grids](#data-grids)
* [Tips](#tips)
* [Examples](#examples)

## Data Grids

Drag and drop a `Data Grid` Component into the designer.

![](images/data-grid-drag.png)

Add other components into the Data Grid's columns to populate the rows of the Data Grid.

![](images/data-grid-columns.png)

Once you have populated all of the columns that you want for this Data Grid, you can save your form to test it out. You will simply be able to click the `+ Add Another` when filling out the form.

![](images/data-grid-add.png)

### Tips

If you require a high volume of columns in your Data Grid, we suggest that you organize your Components within your Data Grid by inserting additional Columns to organize all of the Data.

> You can also download an example file and [import](Importing-and-exporting-form-designs) it into your design to test out columns in the Data Grid<br>
> Example: [advanced-data-grid.json](examples/advanced-data-grid.json)

### Examples
> Try a working example:<br>
> [View simple example](https://submit.digital.gov.bc.ca/app/form/submit?f=c07fb298-afce-41c5-8f53-8bb838546347)<br>
> [View advanced example](https://submit.digital.gov.bc.ca/app/form/submit?f=285efa0d-e3d7-457c-9d34-67a9719cac1c)

> You can also download the example files and [import](Importing-and-exporting-form-designs) it into your design<br>
> Simple: [simple-data-grid.json](examples/simple-data-grid.json)<br>
> Advanced: [advanced-data-grid.json](examples/advanced-data-grid.json)


## Edit Grid
**[Back to top](#top)**

The Edit Grid replicates a table-like structure when it comes to the capture and display of form data. Users can add multiple components inside the Edit Grid. Additionally, any number of grids can be added within a form, which is especially useful when needing the ability to add or duplicate multiple fieldsets. There is also flexibility in how the Edit Grid data rows are saved and displayed to the end user.

## Tree
**[Back to top](#top)**

A Tree component is very similar to the Edit Grid component. It replicates a table-like, hierarchical structure when it comes to the capture and display of form data. However, in comparison with the Edit Grid, the Tree component creates a tree-like pattern where users can create a number of data branches. There is only one top-level data entry - a root data entry, which is followed by level 1 data branches, which then are followed by level 2 data branches, and so on. Each level is shaded differently to easily decipher the different relationships.