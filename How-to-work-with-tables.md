## Table
![Table](./images/table.png)

Use table actions, that assigned to the buttons in the standard screen to add a new value to the table.

Suppose that you need to change the particular row in the table,`selectRow(By rowBy)` method may be used for this purpose.
This method allows selecting a particular row using the following selectors (see the Java doc for details):
* Selectors#byText(String)
* Selectors#byCells(String...)
* Selectors#withText(String)
* Selectors#isSelected()
* Selectors#byRowIndex(int)
* Selectors#byIndex(int)

```
_$(Table.class, "<cuba-id>").selectRow(By rowBy)
```
The only way to open an entity for editing is by using the 'Edit' button.

If there is a need to select several rows at the same time, then you can use the `selectRows(By rowBy)` method. This method works similar to the single row selection

```
_$(Table.class, "<cuba-id>").selectRows(By rowBy)
```

After the entity creation or editing, you may need to check that the changes were saved in the table.


## DataGrid
![DataGrid](./images/dataGrid.png)