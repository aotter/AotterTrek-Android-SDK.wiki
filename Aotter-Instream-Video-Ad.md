## Integration Code

```java
trekAd = new TrekAd(this);
trekAd.loadInstreamVideo();
trekAd.setCloseButtonDelayTime(5000);
//可以設定關閉按鈕出現的延遲秒數,預設為0

trekAd.setInstreamVideoListener(new InstreamVideoListener() {
    @Override
    public void onInstreamVideoLoadSuccess() {
        //影片讀取成功
        .....
    }

    @Override
    public void onInstreamVideoLoadFailure(@NonNull AdError errorCode) {
        //影片讀取錯誤
        .....
    }

    @Override
    public void onInstreamVideoStarted() {
        //影片開始播放
        .....
    }

    @Override
    public void onInstreamVideoPlaybackError() {
        //播放錯誤
        .....
    }

    @Override
    public void onInstreamVideoClosed() {
        //按下關閉按鈕
        .....
    }

    @Override
    public void onInstreamVideoCompleted() {
        //影片播放完畢
        .....
    }
});
```
## After onInstreamVideoLoadSuccess()
```
trekAd.showInstreamVideo();
```