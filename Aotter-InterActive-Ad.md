## TKAdN InterActive Ads Integration Code

```xml
<LinearLayout
     android:id="@+id/ad_content_layout"
     android:layout_width="wrap_content"
     android:layout_height="wrap_content"
     android:orientation="vertical">

     <TextView
         android:id="@+id/ad_publisher"
         android:layout_width="wrap_content"
         android:layout_height="wrap_content"
         android:textColor="@color/red"
         android:textStyle="bold"/>

     <com.aotter.net.trek.ads.view.TrekMediaView
         android:id="@+id/ad_mediaview"
         android:layout_width="wrap_content"
         android:layout_height="wrap_content"
         android:visibility="gone" />

     <TextView
         android:id="@+id/ad_title"
         android:layout_width="wrap_content"
         android:layout_height="wrap_content"
         />

     <TextView
         android:id="@+id/ad_summary"
         android:layout_width="wrap_content"
         android:layout_height="wrap_content"
         />
 </LinearLayout>
```

```java
@BindView(R.id.ad_content_layout)
LinearLayout mNative_ad_container;

@BindView(R.id.ad_publisher)
TextView mNative_ad_publisher;

@BindView(R.id.ad_mediaview)
TrekMediaView mTrekMediaView;

@BindView(R.id.ad_title)
TextView mNative_ad_title;

@BindView(R.id.ad_summary)
TextView mNative_ad_body;

private TKAdN tkAdN;

// "post_third" is custom payload place name
//  place name will show on Trek Consloe , please define it.
tkAdN = new TKAdN(this, "post_third", "NATIVE_INTERACTIVE");
tkAdN.setAdListener(new AdListener() {

       @Override
       public void onAdLoaded(NativeAd nativeAd) {
                ...
            }
       
       @Override
       public void onAdFail() {
                ...
            }
});
```
```java
@Override
public void onAdLoaded(NativeAd nativeAd) {

       String adTitle = nativeAd.getAdTitle();
       String adText = nativeAd.getAdText();
       String adSponser = nativeAd.getAdSponsor();
       String adVertiserName = nativeAd.getAdvertiserName();
       
       mNative_ad_publisher.setText(adSponser);
       mNative_ad_title.setText(adTitle);
       mNative_ad_body.setText(adText);
       
       tkAdN.registerViewForInteraction(activity, mTrekMediaView, nativeAd);
}
```
### Must call in lifecycle
```java
@Override
protected void onResume() {
  super.onResume();
  tkAdN.resume();
  mTrekMediaView.onResume();
}

@Override
protected void onPause() {
  super.onPause();
  mTrekMediaView.onPause();
}
```
### Dialog Background Option
default dialog background is translucent, can setMediaBackgroundBlack to full black
```java
tkAdN.setMediaBackgroundBlack(true); //if not set will be translucent
```
