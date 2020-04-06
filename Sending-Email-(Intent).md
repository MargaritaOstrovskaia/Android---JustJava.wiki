### Action to send Email
`ACTION_SEND` - It’s an activity action that specifies that we are sending some data.
```java
Intent emailIntent = new Intent(Intent.ACTION_SEND);
```

### Data/Type to send Email
To send an email you need to specify mailto: as URI using `setData()` method.
<br>`setType` - use this property to set the MIME type of data that we want to send: `text/plain`, `image/jpg`.</br>
```java
emailIntent.setData(Uri.parse("mailto:"));
emailIntent.setType("text/plain");
```

### Extra to send Email
`putExtra` - we use this `putExtra()` method to add extra information to our Intent.
|               | Description.                                                   |
|---------------|----------------------------------------------------------------|
| EXTRA_EMAIL   | A String holding e-mail addresses that should be delivered to. |
| EXTRA_SUBJECT | The subject of the email that we want to send.                 |
| EXTRA_TEXT    | The body of the email.                                         |

### Example
```java
        Intent intent = new Intent(Intent.ACTION_SENDTO);
        intent.setData(Uri.parse("mailto:")); // only email apps should handle this
        intent.putExtra(Intent.EXTRA_SUBJECT, "Coffee order");
        intent.putExtra(Intent.EXTRA_TEXT, priceMessage);

        if (intent.resolveActivity(getPackageManager()) != null)
            startActivity(intent);
```

[Moore about Common Intents](https://developer.android.com/guide/components/intents-common)