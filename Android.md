<a name="top" />
##Index

- [Requirements](#step0)
- [Register your app in the dashboard](#step1)
- [Download 1DK .AAR library](#step2)
- [Import library into your Android Studio project](#step3)
- [Add module dependency to your app](#step4)
- [Init the 1DK](#step5)
- [Showing banners](#step6)
- [Showing interstitials](#step7)
- [Showing videos](#step8)
- [Purchasable Items](#step9)
- [Securing purchases](#step10)
- [Example app](#step11)

<a name="step0" />
##Requirements

- Android API Level 15+
- Android Build Tools 22+
- Android Studio 1.3+

[Back to top](#top)

<a name="step1" />
##Register your app in the dashboard

Register your app in the [http://1dk-dashboard.onebip.com/](http://1dk-dashboard.onebip.com/ "1DK Dashboard"), add advertising units and purchasable items. See [[Dashboard]].

[Back to top](#top)

<a name="step2" />
##Download 1DK .AAR library

The latest version of the 1DK .AAR library can be downloaded from:

https://github.com/onebip-1dk/1dk/blob/master/android/release/1dk.aar?raw=true

[Back to top](#top)

<a name="step3" />
##Import library into your Android Studio project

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
##Add module dependency to your app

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

or (strongly suggested) you can store it in a separate resource file, i.e.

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

> Since 1DK ids may contain dashes, don't forget to add this
>  
> `xmlns:tools="https://schemas.android.com/tools" tools:ignore="TypographyDashes"`
> 
> to the root tag of your resource file.

[Back to top](#top)

<a name="step6" />
##Showing banners

Start creating in the dashboard a new *advertising unit* for your app, with associated type *banner*.

<img src="https://github.com/onebip-1dk/1dk/wiki/images/Android/04.png" width="600px" />

Go back to the advertising unit list and copy the id that has been assigned to your new unit.

<img src="https://github.com/onebip-1dk/1dk/wiki/images/Android/05.png" width="600px" />

Copy that id to clipboard. You will need to paste it in your app.

You can use it literally, or you can store the id in a XML resource file, as we already suggested to do for the app id:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources xmlns:tools="https://schemas.android.com/tools" tools:ignore="TypographyDashes">

    <string name="onedk_app_id">dfad2ac0-f98c-49a2-bcbd-d658c2d733bc</string>
    <string name="onedk_banner_id">286ceb25-5fec-42a2-a3e3-96a45554f93c</string>

</resources>
```

In order to show the banner, add the following View inside your XML layout:

```xml
<com.onebip.onedk.Banner
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:bannerId="@string/onedk_banner_id"/>
```

You can configure *layout_width* and *layout_height* as you prefer: the banner will be auto-scaled accordingly.

> In order to use the *app:bannerId* attribute in your XML layout, add this attribute to its root tag:
> 
> `xmlns:app="http://schemas.android.com/apk/res-auto"`

That's it. Your banner will be loaded and shown automatically.

<img src="https://github.com/onebip-1dk/1dk/wiki/images/Android/06.png" width="300px" />

> Once created in the dashboard, a new advertising unit could require few minutes before actually starting to show banners within an Android app.

[Back to top](#top)

<a name="step7" />
##Showing interstitials

Start creating in the dashboard a new *advertising unit* for your app, with associated type *interstitial*.

<img src="https://github.com/onebip-1dk/1dk/wiki/images/Android/07.png" width="600px" />

Go back to the advertising unit list and copy the id that has been assigned to your new unit.

<img src="https://github.com/onebip-1dk/1dk/wiki/images/Android/08.png" width="600px" />

Copy that id to clipboard. You will need to paste it in your app.

In order to show the interstitial, run following statement in Java code:

```java
OneDk.getInstance().showInterstitial(this, "<interstitial-id>");
```

Interstitial id could be literal or a resource.

Literal:

```java
OneDk.getInstance().showInterstitial(this, "524b0e94-9026-4870-a6f3-aefb7a736d1a");
```

Resource:

```java
OneDk.getInstance().showInterstitial(this, R.string.onedk_interstitial_id);
```

That's it. Interstitial will be loaded and shown to the user.

<img src="https://github.com/onebip-1dk/1dk/wiki/images/Android/09.png" width="300px" />

> Once created in the dashboard, a new advertising unit could require few minutes before actually starting to show banners within an Android app.

[Back to top](#top)

<a name="step8" />
##Showing videos

Start creating in the dashboard a new *advertising unit* for your app, with associated type *video*.

<img src="https://github.com/onebip-1dk/1dk/wiki/images/Android/09.png" width="600px" />

Go back to the advertising unit list and copy the id that has been assigned to your new unit.

<img src="https://github.com/onebip-1dk/1dk/wiki/images/Android/10.png" width="600px" />

Copy that id to clipboard. You will need to paste it in your app.

In order to show the interstitial, run following statement in Java code:

```java
OneDk.getInstance().showVideo(this, "<video-id>");
```

Video id could be literal or a resource.

Literal:

```java
OneDk.getInstance().showVideo(this, "f04b2a44-b747-4788-b762-c9fd9e110847");
```

Resource:

```java
OneDk.getInstance().showVideo(this, R.string.onedk_video_id);
```

That's it. The video ad will be loaded and shown to the user.

> Once created in the dashboard, a new advertising unit could require few minutes before actually starting to show videos within an Android app.

You can also preload a video (i.e. when app starts) for being played later. *Use prepareVideo()* instead of *shownVideo()*:

```java
OneDk.getInstance().prepareVideo(this, "<video-id>", new OneDk.VideoCallback() {
  @Override
  public void onVideoReady(OneDk.Video video) {
    // you can play immediately with video.start()
    // or save the video reference for being played later
  }
  @Override
  public void onVideoError() {
    // error while loading video ad
  }
});
```

[Back to top](#top)

<a name="step9" />
##Purchasable Items

Purchasable items need to be configured in the dashboard. Create a list of items, give them a name, a description and a price. See [[Dashboard]] for further informations.

<img src="https://github.com/onebip-1dk/1dk/wiki/images/Android/12.png" width="600px" />

You can load configured purchasable items for your app with following code:

```java
OneDk.getInstance().loadPurchasableItems(new OneDk.PurchasableItemsCallback() {
    @Override
    public void onCompleted(final List<PurchasableItem> purchasableItems) {
		// items available!
    }

    @Override
    public void onError() {
		// error while loading...
    }
});
```

Each *PurchasableItem* (complete name *com.onebip.onedk.PurchasableItem*) contains following information:

- ID
- Name
- Description

You can use retrieved list to build a paywall and propose given offers to the user.

<img src="https://github.com/onebip-1dk/1dk/wiki/images/Android/13.png" width="300px" />

When an offer is selected, you can start the purchase this way:

```java
OneDk.getInstance().startPurchase(this, item, REQUEST_CODE_PURCHASE);
```

The control is then passed to 1DK, which takes care of the payment.

<img src="https://github.com/onebip-1dk/1dk/wiki/images/Android/14.png" width="300px" />

Once completed, you can check the result:

```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    if (requestCode == REQUEST_CODE_PURCHASE) {
        if (resultCode == RESULT_OK) {
            // Purchase completed
        } else {
            // Purchase failed or cancelled by the user
        }
    }
}
```

If you prefer, you can avoid loading the full list of items and load only a specific one by calling its id:

```java
OneDk.getInstance().loadPurchasableItem("<purchasable-item-id>", new OneDk.PurchasableItemCallback() {
    @Override
    public void onCompleted(PurchasableItem purchasableItem) {
		// item available!
    }

    @Override
    public void onError() {
		// error while loading...
    }
});
```

[Back to top](#top)

<a name="step10" />
##Securing purchases

In order to implement a server-to-server secure check for each purchase, you can start the purchase with a couple of parameters more:

```java
OneDk.getInstance().startPurchase(this, item, transactionId, notifyUrl, REQUEST_CODE_PURCHASE);
```

- *transactionId* is a unique id (managed by your app back-end) to keep track of the transaction started by the statement.
- *notifyUrl* is an URL on your app back-end that will be invoked once the trasaction has been successfully completed. Check this document "Notification Parameters" paragraph: http://corporate.onebip.com/docs/Onebip_API.pdf

[Back to top](#top)

<a name="step11" />
##Example app

An example app (with source code) demonstrating all features described above is available here:

https://github.com/onebip-1dk/1dk-android-example

[Back to top](#top)

