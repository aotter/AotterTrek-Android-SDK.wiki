## TKAdN Native Ads Integration Code

```java
@Bind(R.id.native_ad_container)
LinearLayout mNative_ad_container;

@Bind(R.id.native_ad_title)
TextView mNative_ad_title;

@Bind(R.id.native_ad_body)
TextView mNative_ad_body;

private TKAdN tkAdN;

// "post_third" is custom payload place name
//  place name will show on Trek Consloe , please define it.
tkAdN = new TKAdN(this, "post_third", "NATIVE");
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

       mNative_ad_title.setText(adTitle);
       mNative_ad_body.setText(adText);

       tkAdN.registerViewForInteraction(activity, mNative_ad_container, nativeAd);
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
