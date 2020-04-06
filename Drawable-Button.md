### Draw round button
In `res/drawable` create round_btn.xml file
<br>- `New -> Drawable Resource File`</br>
<br>- Call `round_btn`</br>
<br>- Add code in file:</br>
```xml
<shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="rectangle"  >

    <corners
        android:radius="1000dp" />
    <stroke
        android:width="2dip"
        android:color="@color/colorButton" />

    <padding
        android:bottom="4dp"
        android:left="4dp"
        android:right="4dp"
        android:top="4dp" />

</shape>
```
### Draw rectangle button
In `res/drawable` create rect_btn.xml file
<br>- `New -> Drawable Resource File`</br>
<br>- Call `rect_btn`</br>
<br>- Add code in file:</br>
```xml
<shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="rectangle"  >

    <corners
        android:radius="8dp" />
    <stroke
        android:width="1dp"
        android:color="#af9393" />

</shape>
```