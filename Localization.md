English strings (default locale), `/values/strings.xml`:
```xml
<resources>
    <string name="app_name" translatable="false">Just Java</string>
    <string name="quantity">quantity</string>
    <string name="order">send order</string>
    <string name="whipped_cream">Whipped cream</string>
    <string name="toppings">toppings</string>
    <string name="chocolate">Chocolate</string>
    <string name="name">Name</string>
    <string name="price">Price</string>
    <string name="total_price" translatable="false">$%1$d.00</string>
</resources>
```
<br>Open editor:</br>
<br><img src="https://github.com/MargaritaOstrovskaia/AndroidBasics---JustJava/blob/master/screenshots/string.png" height="50%" width="50%"></br>

<br>Choose language and add translation:</br>
<br><img src="https://github.com/MargaritaOstrovskaia/AndroidBasics---JustJava/blob/master/screenshots/editor.png" height="50%" width="50%"></br>

### Use the resources in your app
```java
        String priceText = getString(R.string.total_price, totalPrice);
```
```java
        TextView textViewQuantity = findViewById(R.id.quantity_text_view);
        textViewQuantity.setText(R.string.quantity);
```
