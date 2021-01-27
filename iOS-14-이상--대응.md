```diff
- 애플에서 2021년 초에 도입을 연기되어 아직 강제화하지는 않았습니다. 애플 일정에 따라 제재될 수 있으니 미리 구현해두시는 것을 권장드립니다.
```

## IDFA (Identifier for Advertisers)
* iOS 13 이전에는 '광고 추적 제한 (Limit Ad Tracking)'을 활성화하기 전에는 IDFA (Identifier for Advertisers) 값을 가져올 수 있다.
* iOS 14 부터는 사용자 권한 요청을 통해 사용을 허용한 경우에만 IDFA 값을 가져올 수 있다.
* 광고 수익이 줄어드는 것을 방지하려면 iOS 14가 출시되기 전에 다음과 같이 변경해야 한다.

## ATT (AppTrackingTransparency) 사용
* 필요사항 : XCode 12.0+
* iOS 14 이상에서 IDFA 와 같은 식별자에 대한 액세스 및 사용에 대한 권한을 요청하려면 ATT (AppTrackingTransparency) 알림을 사용해야 한다.
* 자세한 내용은 아래의 단계에 따라 진행해야 한다.

### Step 1:Info.plist 파일 적용 (권한 사용에 대한 설명 문구)
* `Info.plist` 파일에 `NSUserTrackingUsageDescription` 키와 권한 사용에 대한 동의를 구하는 메시지를 추가한다.
<img src="https://raw.githubusercontent.com/wiki/gomfactory/AdPie-iOS-SDK/image/ios_sdk_att_setting.png" alt="ATT 설명 문구 설정" width="700px" />

(Example - English)
```xml
<key>NSUserTrackingUsageDescription</key>
<string>This identifier will be used to deliver personalized ads to you.</string>
```

(Example - 한글)
```xml
<key>NSUserTrackingUsageDescription</key>
<string>개인 맞춤 광고를 게재하는 데 사용됩니다.</string>
```

### Step 2:코드 수정 (권한 요청)
* 기존에 애드파이 SDK 초기화 하기 전에 ATT 알림을 통한 권한을 요청한다.
* 권한 요청 관련 메소드로 [requestTrackingAuthorizationWithCompletionHandler:](https://developer.apple.com/documentation/apptrackingtransparency/attrackingmanager/3547037-requesttrackingauthorization) 호출을 사용한다.
* 앞서 설명한 Info.plist 파일에 설명 문구를 추가하지 않으면 Crash가 발생하니 유의해야 한다.

**AppDelegate.m**
```objective-c
#import "AppDelegate.h"
#import <AdPieSDK/AdPieSDK.h>
#import <AppTrackingTransparency/AppTrackingTransparency.h>

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:
(NSDictionary *)launchOptions {

    // ATT 알림을 통한 권한 요청
    [ATTrackingManager requestTrackingAuthorizationWithCompletionHandler:^(ATTrackingManagerAuthorizationStatus status) {
        // SDK 초기화
        [[AdPieSDK sharedInstance] initWithMediaId:@"YOUR_MEDIA_ID_HERE"];
    }];
    
    return YES;
}

...

@end
```

### 적용화면

<table>
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/wiki/gomfactory/AdPie-iOS-SDK/image/ios_sdk_att_kor.png" alt="ATT 알림 샘플 (한글)" width="300px" />
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/wiki/gomfactory/AdPie-iOS-SDK/image/ios_sdk_att_eng.png" alt="ATT 알림 샘플 (English)" width="300px" />
    </td>
   <tr>
</table>
