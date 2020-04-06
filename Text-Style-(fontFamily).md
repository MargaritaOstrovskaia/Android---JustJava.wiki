Find font and download from: [Google Fonts](https://fonts.google.com/) or [Font Squirrel](https://www.fontsquirrel.com/fonts/list/popular)
1. Add a font directory to your project.
<br>- `New -> Android Resource Directory`</br>
<br>- type name `font`</br>
2. Add the downloaded font to the font directory.
<br>- Copy and paste your font into `res/font`</br>
<br>- Rename correctly. I call `pacifico`</br>
3. Create a font-family XML file.
<br>- New -> Font Resource File</br>
<br>- I call `pacifico_font`</br>
```xml
<font-family xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <!-- regular -->
    <font
        android:font="@font/pacifico"
        android:fontStyle="normal"
        android:fontWeight="600"

        app:font="@font/pacifico"
        app:fontStyle="normal"
        app:fontWeight="600" />

    <!-- italic -->
    <font
        android:font="@font/pacifico"
        android:fontStyle="italic"
        android:fontWeight="400"

        app:font="@font/pacifico"
        app:fontStyle="italic"
        app:fontWeight="400" />

    <!-- bold -->
    <font
        android:font="@font/pacifico"
        android:fontStyle="normal"
        android:fontWeight="700"

        app:font="@font/pacifico"
        app:fontStyle="normal"
        app:fontWeight="700" />

</font-family>
```
4. Set the font in the XML.
<br>- Now you can use the font-family attribute to set the font in XML.</br>
```xml
            <TextView
                android:id="@+id/logo_text_view"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_margin="@dimen/top_margin"
                android:text="@string/coffee_order"
                android:textSize="38sp"
                android:fontFamily="@font/pacifico"
                android:textColor="@android:color/white"
                android:gravity="center" />
```

[Read more here.](https://blog.mindorks.com/using-custom-and-downloadable-fonts-in-android)