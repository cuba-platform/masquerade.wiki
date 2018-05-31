## Standard conditions

The following conditions are available for all components:
* READONLY
* EDITABLE
* REQUIRED
* ENABLED
* DISABLED
* VISIBLE
* HIDDEN

Conditions are described in class ```com.haulmont.masquerade.Conditions```.

Add the following import to the test class to use these conditions:
```java
import static com.haulmont.masquerade.Conditions.*
```

Note, that some components may have unique conditions, thus, each component class is provided with Javadoc containing a full list of supported conditions.

## Assertions

Selenide provides the methods that allow checking the components conditions:

```java
should(Condition);
shouldNot(Condition);
shouldBe(Condition);
shouldNotBe(Condition);
shouldHave(Condition);
shouldNotHave(Condition);
```
It is recommended to choose such a method, so that the line of code is easily perceived, like a common phrase, e.g. :
```java
_$(PickerField, byCubaId('+CollectionString'))
                .shouldHave(Conditions.value('one, two'));

_$(LookupPickerField, byCubaId('+CollectionString'))
                .shouldBe(VISIBLE);

_$(CheckBox, byCubaId('rememberMeCheckBox'))
                .shouldBe(CHECKED);

_$(TextField, byCubaId('email))
                .shouldNotHave(Conditions.value('value');

_$(DateField, byCubaId('endDateField'))
                .shouldNotBe(REQUIRED);
```

Assertions play the role of explicit expectations (explicit waits). They wait the condition is satisfied (`visible, enabled, text ("some text")`) until the timeout (`Configuration.timeout` value, which is set by default to 4000 milliseconds) expires.
You can use assertions explicitly - to expect the desired state of the elements before the action, e.g. :
```java
_$(Button, 'create').shouldBe(ENABLED).click();
```
                    