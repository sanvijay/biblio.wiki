Biblio - Document the web page, Wrapper of Selenium.

***

How to create page-object class for a web page.?

_search_page.java_
```
package com.google.pages;

import java.io.File;

import org.openqa.selenium.WebDriver;

import pageObjectBase.pageBase;

public class GoogleSearchPage extends pageBase {
	public HomePage(WebDriver dr) {
		super(dr);
	}

	public File page_xml_file() {
		File doc = new File("C:/pages/google_search_page.xml");
		return doc;
	}
}

```

***

_google_search_page.xml_
```
<?xml version="1.0"?>
<body>
	<input id='lst-ib' var_name='search' type="text"></input>
</body>
```

***

_search_test_case.java_
```
package com.google.tests;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

import com.google.pages.SearchPage;

public class Home {

	public static void main() {
		WebDriver driver = new ChromeDriver();
		driver.get("https://www.google.com");
		SearchPage hp = new SearchPage(driver);

		hp.text_fields.get("search").set("Biblio");
		hp.screenShot("C:/screen_shots/search_page.png"); # Take a screenshot

	}
}
```