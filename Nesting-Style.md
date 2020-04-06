### One way, is to define the parent attribute in the XML description.
```xml
<resources>

    <style name="TextStyle">
        <item name="android:textColor">@android:color/white</item>
        <item name="android:textSize">16sp</item>
        <item name="android:textStyle">bold</item>
    </style>

    <style name="HeaderTextStyle" parent="TextStyle">
        <item name="android:layout_width">wrap_content</item>
        <item name="android:layout_height">@dimen/btn_size</item>
        <item name="android:gravity">center_vertical</item>
        <item name="textAllCaps">true</item>
        <item name="android:layout_marginBottom">@dimen/bottom_margin</item>
    </style>

</resources>

```