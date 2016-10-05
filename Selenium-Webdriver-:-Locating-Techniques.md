### Tools:  
Firefox : Firebug, Firepath  
Chrome : Inspect (Right click)  
IE : F12  

### Locating Techniques :  
1. __XPATH__ :  
```java
driver.findElement(By.xpath(".//*[@id='u_0_n']")).click();
```  

2. __ID__ :  
```java
driver.findElement(By.id("email")).sendKeys("deepa.dbs@gmail.com"); // search by id and enter text i.e., sendKeys
```  

3. __Class Name :  
```java
driver.findElement(By.className("pass")).sendKeys("xyz");
```

4. __Name__ :  
```java
driver.findElement(By.name("pass")).sendKeys("abc");
```

5. __Link Text__ :  
```java
driver.findElement(By.linkText("Forgot account?")).click(); //for anchor tags, using the link displayed text
```

6. __Partial Link Text__ :  
```java
driver.findElement(By.partialLinkText("Forgot")).click(); //when you know park of link or changes might happen to part of displayed link text
```
