<a name="top" />

<a name="step1" />
##Register your app in the dashboard

Register your app in the [http://1dk-dashboard.onebip.com/](http://1dk-dashboard.onebip.com/ "1DK Dashboard"), add advertising units and purchasable items. See [[Dashboard]].

[Back to top](#top)

<a name="step2" />
##Download the 1DK .AAR library

The latest version of the 1DK .AAR library can be downloaded from:

https://github.com/onebip-1dk/1dk/blob/master/android/release/1dk.aar?raw=true

[Back to top](#top)

<a name="step3" />
##Import the 1DK .AAR library into your Android Studio project

- Open "File > Project Structure".

<img src="https://github.com/onebip-1dk/1dk/wiki/images/Android/01.png" width="600px" />

- Use the '+' icon to add a new module to the project.

- Pick "Import .JAR/.AAR Package" and click "Next".

<img src="https://github.com/onebip-1dk/1dk/wiki/images/Android/02.png" width="600px" />

- Browse to the 1dk.aar file previously downloaded. Suggested subproject name: "1dk".

<img src="https://github.com/onebip-1dk/1dk/wiki/images/Android/03.png" width="600px" />

- Confirm with "Finish" button.

[Back to top](#top)

<a name="step4" />
##Add 1dk module dependency to your app

- Open your app *build.gradle* file

- Add following lines in the *dependencies* section:

```gradle    
compile 'com.koushikdutta.ion:ion:2.+'
compile project(':1dk')
```

> If you named the .AAR module in a different way than "1dk", change the second line accordingly.

[Back to top](#top)

<a name="step5" />
##Init the 1DK

You have to init the 1DK once in a app life cycle, with the following line of code:

```java
OneDk.getInstance().init(this, "<app-id>");
```

> You have to import class *com.onebip.onedk.OneDk*

*<app-id>* must be replaced with the app id associated to your app when registered in the dashboard.

You can give the app id inline, i.e.

```java
OneDk.getInstance().init(this, "dfad2ac0-f98c-49a2-bcbd-d658c2d733bc");
```

or (suggested) you can store it in a separate resource file, i.e.

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources xmlns:tools="https://schemas.android.com/tools" tools:ignore="TypographyDashes">

    <string name="onedk_app_id">dfad2ac0-f98c-49a2-bcbd-d658c2d733bc</string>

</resources>
```
and then init this way:

```java
OneDk.getInstance().init(this, R.string.onedk_app_id);
```

> Since 1DK ids may contain dashes, don't forget to add 
> `xmlns:tools="https://schemas.android.com/tools" tools:ignore="TypographyDashes"`
> in the root tag of your resource file.

