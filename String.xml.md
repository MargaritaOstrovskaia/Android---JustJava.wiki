string.xml:
```xml
<resources>
    <string name="price_val">Name: %1$s \n
        Add whipped cream: %2$s  \n
        Add chocolate: %3$s  \n
        Quantity: %4$d  \n
        Total: $%5$d  \n
        Thank you!
    </string>
</resources>
```
Use this resource in java file:
```java
    String text = getString(R.string.price_val, "Margo", "yes", "no", 3, (5 + 1) * 3);
```
<br>**%1**, **%2**, **%3** - sequence number of the argument.</br>
<br>**$s** - type of argument: `String`.</br>
<br>**$d** - type of argument: `int`.</br>
<br>**$b** - type of argument: `boolean`.</br>

[More about Class Formatter.](https://docs.oracle.com/javase/1.5.0/docs/api/java/util/Formatter.html)