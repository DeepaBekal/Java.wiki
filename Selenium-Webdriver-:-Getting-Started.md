#### Selenium Webdriver
Latest version 3.0.0 beta 4

Create a object of class which implements the interface.  
Class : Browser being used for test Eg. Firefox, Chrome, IE, Safari etc.  
Interface : Webdriver which has methods implemented in the respective browser class.  

```java
Webdriver driver = new FirefoxDriver(); //launches Firefox browser
Webdriver driver1 = new ChromeDriver(); //launches Chrome browser
driver.get("http://google.com"); //loads google website
System.out.println(driver.getTitle()); //prints website title to console, title which is displayed in browser tab
System.out.println(driver.getCurrentURL()); //prints the current URL to console, to verify if the target website itself is launched
System.out.println(driver.getPageSource()); //prints page source to console, at times right click view source feature will be disabled by the website
drive.close(); //Closes the browser
```


