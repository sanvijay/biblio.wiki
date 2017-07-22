Elements are the items that appear on the html page. Using biblio you can find and interact with a large number of elements. This page lists the elements,the methods, and info on what values you can use to find an element.

**Button**
```
current_page.buttons.get("save").click();    # clicks the Button
current_page.buttons.get("save").element;    # returns the Button element
```

You can locate a Button by providing one or more of the following values:
* :id => Watir and Selenium

***
**Text Field**
```
current_page.text_fields.get("last_name").value();             # returns the value in the TextField
current_page.text_fields.get("last_name").set("Set Value");    # sets the value in the TextField
current_page.text_fields.get("last_name").element;             # returns the Text field element
```

You can locate a Text field by providing one or more of the following values:
* :id => Watir and Selenium
