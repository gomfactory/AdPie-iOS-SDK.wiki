## SDK 초기화
* 앱 구동시 최초 SDK 를 초기화하여야 광고 요청이 가능하다.
* [사이트](http://my.adpies.com)에서 발급받은 Media ID를 입력한다.

### Objective-C
**AppDelegate.m**
```objective-c
#import "AppDelegate.h"
#import <AdPieSDK/AdPieSDK.h>

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:
(NSDictionary *)launchOptions {

    // SDK 초기화
    [[AdPieSDK sharedInstance] initWithMediaId:@"YOUR_MEDIA_ID_HERE"];
    
    return YES;
}

...

@end
```