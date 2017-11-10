## Adding Google Play Services
Follow the instructions on the Android Developer Site for setting up Google Play Services. Recommend always using the latest version of Google Play Services.<br>
http://developer.android.com/google/play-services/setup.html

## Import AotterTrek jar

1. Import file to /app/libs as below <br>
![AS_step1.png](https://lh3.googleusercontent.com/-JRL6Kq5801E/WEpQNwTZjDI/AAAAAAAAAlw/rDo7l_DOFfgnY8HqDXlT_zmYxg78ROzTQCKgB/s0/AS_step1.png)

2. jar file add as Library. <br>
![enter image description here](https://lh3.googleusercontent.com/-VjE_WmBp9js/WEpRB9K0hRI/AAAAAAAAAmE/WwVs-RNCr3cPmvklwWHPvlyqpFpmWUhiwCKgB/s0/AS_step2.png "AS_step2.png")


## Android Manifest
Declare the following permissions:
```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
```

If you use Native Video Ads , Your AndroidManifest.xml will need to be updated 
```xml
<activity android:name="com.aotter.net.trek.ads.video.NativeVideoPlayerActivity"
          android:configChanges="keyboardHidden|orientation|screenSize"/>
```

```java
//If you are shipping an app, extend the Application class if you are not already doing so:

public class MyApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();

        // init AotterTrek
        AotterTrek.init(this, YOUR_CLIENT_ID, YOUR_CLIENT_SECRET);
    }
}
```
## Test ID
CLIENT_ID : DNgNhOwfbUkOqcQFI+uD<br />CLIENT_SECRET : 1k+sYKMLZrclCRmgw/esYNZbjAhArT7Vn42cxfn3f/tgmT0XJZI4mNiNwBYLu9GOet7YtiT6

## UserInfo Optional

```java
//Register user info anywhere
AotterTrek.setPhone("0912456789") //使用者的手機號碼
    .setEmail("XXXXX@gmail.con") //使用者的Email信箱
    .setBirthday("1999/01/01") //使用者的生日，僅接受yyyy/MM/dd格式
    .setFbId("123456789") //使用者的facebook id
    .setGender("FEMALE"); // 傳送任一值 M,MALE,BOY,MEN,MAN代表男性， F,FEMALE,GIRL,WOMEN,WOMAN代表女性。

AotterTrek.clear(); // can clear user info
```