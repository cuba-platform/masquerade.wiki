## TextField

Use the `value` attribute to set the value to the TextField

```java
_$(TextField, byCubaId(<cubaId>))
              .value = 'value';
```
In order to check the values of the TextField use the special `Conditions.value` condition:

```java
_$(TextField, byCubaId(<cubaId>))
              .shouldHave(Conditions.value(<value>);
```
All the standard conditions are also available.

## DateField

Use the `setDateValue()` method to set the value to the DateField. The value passed to the method must 
have the following format: `DDMMYYYY`:

```java
_$(DateField, byCubaId(<cubaId>))
              .setDateValue(<DDMMYYYY>);
```
In order to check the values of the DateField use the special `Conditions.value` condition. The value passed to the method must have the following format: `DDMMYYYY`:

```java
_$(DateField, byCubaId(<cubaId>))
                    .shouldHave(Conditions.value(<DDMMYYYY>);
```
All the standard conditions are also available.

## DateTimeField

Use the `setDateValue()` and `setTimeValue()` methods to set the value to the DateTimeField. The value passed to the date 
method must have the following format: `DDMMYYYY`. The value passed to the time method must have the following 
format: `hhmm`:

```java
_$(DateTimeField, byCubaId(<cubaId>))
                  .setDateValue(<DDMMYYYY>)
                  .setTimeValue(<hhmm>);
```
In order to check the values of the DateTimeField use the special `Conditions.value` condition. The value passed to the method must have the following format: `DDMMYYYY`:

```java
_$(DateTimeField, byCubaId(<cubaId>))
                  .shouldHave(Conditions.value(<DDMMYYYY>);
```
All the standard conditions are also available.

## LookupField

There are two ways to set the value in the LookupField component. The first way is to use `setValue()` method:

```java
_$(LookupField, byCubaId(<cubaId>))
                .setValue(<value>);
```
Another way is to filter the drop-down list and select the required value from the filtered list:

```java
_$(LookupField, <cubaId>).setFilter(<filter_value>)
                .getOptionsPopup()
                .select(<value>);
```
Sometimes we need to check if the drop-down list contains the required values. 
To do so use the special `visibleOptions` condition:

```java
_$(LookupField, <cubaId>)
                .openOptionsPopup()
                .shouldHave(visibleOptions(<value>));
```
If the popup option contains a lot of values and the necessary values are not displayed 
on the first page, it is useful to filter the values first:

```java
_$(LookupField, <cubaId>).setFilter(<filter_value>)
                .getOptionsPopup()
                .shouldHave(visibleOptions(<value>));
```
## PickerField
Click the lookup button to set the value to the PickerField:

```java
_$(Button, 'lookup').click;
```
This action will open the Lookup screen of the Entity. Here you will be able to select 
the value from the table, then click the Select button and return to the PickerField component. 
The selected value will be set to the PickerField component.

In order to check the values of the PickerField use the special `Conditions.value` condition:

```java
_$(PickerField, byCubaId(<cubaId>))
                .shouldHave(Conditions.value(<value>);
```
All the standard conditions are also available:

```java
_$(PickerField, byCubaId(<cubaId>))
                .shouldBe(Conditions.VISIBLE);
```