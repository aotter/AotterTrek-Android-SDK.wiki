## TKAdN Native Video Ads Integration Code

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

     <com.aotter.net.trek.ads.view.NativeVideoView
         android:id="@+id/ad_videoview"
         android:layout_width="wrap_content"
         android:layout_height="wrap_content"
         />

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

     <Button
         android:id="@+id/ad_button"
         android:layout_width="wrap_content"
         android:layout_height="wrap_content"
         android:layout_gravity="right"
         />
 </LinearLayout>
```

```java
@BindView(R.id.ad_content_layout)
LinearLayout mNative_ad_container;

@BindView(R.id.ad_publisher)
TextView mNative_ad_publisher;

@BindView(R.id.ad_videoview)
NativeVideoView mVideoView;

@BindView(R.id.ad_title)
TextView mNative_ad_title;

@BindView(R.id.ad_summary)
TextView mNative_ad_body;

@BindView(R.id.ad_button)
Button mNative_ad_button;

private TKAdN tkAdN;

// "post_third" is custom payload place name
//  place name will show on Trek Consloe , please define it.
tkAdN = new TKAdN(this, "post_third", "NATIVE_VIDEO");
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
       String adActionText = nativeAd.getActionText();
       String adSponser = nativeAd.getAdSponsor();
       String adVertiserName = nativeAd.getAdvertiserName();
       String adimg_icon_url = nativeAd.getAdImg_icon(); //82x82
       String adimg_icon_hd_url = nativeAd.getAdImg_icon_hd(); //300x300
       String adimg_main_url = nativeAd.getAdImg_main(); //1200x627

       mNative_ad_publisher.setText(adSponser);
       mNative_ad_title.setText(adTitle);
       mNative_ad_body.setText(adText);
       mNative_ad_button.setText(adActionText);
       
       tkAdN.registerVideoViewForInteraction(activity, mNative_ad_container, mVideoView, nativeAd);
}
```
Must call resume() in lifecycle;
```java
@Override
protected void onResume() {
  super.onResume();
  tkAdN.resume();
}
```
