## Step 1 : 준비
* [프로젝트 설정](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%84%A4%EC%A0%95)을 통해 광고 연동을 위한 준비를 합니다.


## Step 2 : SDK 초기화
* 앱 구동시 최초 SDK 를 초기화하여야 광고 요청이 가능합니다.
* [사이트](http://my.adpies.com)에서 발급받은 Media ID를 입력합니다.

**AppDelegate.swift**
```swift
import UIKit
import AdPieSDK

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {

        // SDK 초기화
        AdPieSDK.sharedInstance().initWithMediaId("YOUR_MEDIA_ID")
        
        return true
    }

    ...
}
```
## Step 3 : 광고 요청
* ViewController에 광고 요청을 위한 객체를 생성한다.
* [사이트](http://my.adpies.com)에서 발급받은 Slot ID를 입력한다.
* 광고 요청과 표출로 메소드가 각각 나누어져 있기에, 요청을 미리하고 표출을 필요할 때 한다.(Preload)

**ViewController.swift**
```swift
import UIKit
import AdPieSDK

class ViewController: UIViewController, APRewardedAdDelegate {

    var rewardedAd: APRewardedAd!
    
    override func viewDidLoad() {
            
        ...
        
        // 광고 객체 생성 (Slot ID 입력)
        rewardedAd = APRewardedAd(slotId: "YOUR_SLOT_ID")
        // 델리게이트 등록
        rewardedAd.delegate = self
        // 광고 요청
        rewardedAd.load()
    }
}
```

## Step 4 : 광고 표출 (광고 이벤트 수신)
* 광고 호출에 대한 콜백을 받을 수 있습니다.
* ViewController.swift 에서 APRewardedAdDelegate 프로토콜을 선언해야 합니다.
* 전면광고 객체에 델리게이트를 등록한다.
* 델리게이트의 메소드 중 성공, 실패에 대한 부분은 required 로 할당이 필요하며, 그 외 optional 부분은 사용하지 않는다면 할당하지 않아도 됩니다.
* 광고를 요청하기 위해서는 `load()`를 호출하고, 표출하기 위해서는 `present(fromRootViewController:)`를 호출합니다.

**ViewContorller.swift**
```swift
import UIKit
import AdPieSDK

class ViewController: UIViewController, APInterstitialDelegate {

    var rewardedAd: APRewardedAd!
    
    override func viewDidLoad() {

        ...

        // 델리게이트 등록
        rewardedAd.delegate = self
        // 광고 요청
        rewardedAd.load()
    }

    // MARK: - APRewardedAd delegates

    func rewardedAdDidLoad(_ rewardedAd: APRewardedAd!) {
        // 광고 로딩 완료 후 이벤트 발생
        
        // 광고 요청 후 즉시 노출하고자 할 경우 아래의 코드를 추가한다.
        if rewardedAd.isReady() {
            // 광고 표출
            rewardedAd.present(fromRootViewController: self)
        }
    }
    
    func rewardedAdDidFail(toLoad rewardedAd: APRewardedAd!, withError error: Error!) {
        // 광고 요청 또는 표출 실패 후 이벤트 발생
        // error code : error._code
        // error message : error.localizedDescription
    }
    
    func rewardedAdWillPresentScreen(_ rewardedAd: APRewardedAd!) {
        // 광고 표출 이벤트 발생
    }
    
    func rewardedAdWillDismissScreen(_ rewardedAd: APRewardedAd!) {
        // 광고가 표출한 뒤 종료하기 전에 이벤트 발생
    }
    
    func rewardedAdDidDismissScreen(_ rewardedAd: APRewardedAd!) {
        // 광고가 표출한 뒤 종료한 후 이벤트 발생
    }
    
    func rewardedAdDidEarnReward(_ rewardedAd: APRewardedAd!) {
        // 리워드광고 보상 이벤트 발생
    }
    
    func rewardedAdWillLeaveApplication(_ rewardedAd: APRewardedAd!) {
        // 광고 클릭 후 이벤트 발생
    } 
}
```

## Step 5 : SSV (Server-side verification) 설정
* SSV 설정은 선택사항으로 필요한 경우에만 설정하여 사용할 수 있습니다.
* SSV 설정은 보상 이벤트가 발생될 때 개발사에서 등록한 Callback URL을 Server to Server 방식으로 호출을 하기 위한 설정입니다.
* SSV 설정에 대한 호출 조건은 아래와 같습니다.
  * 대시보드를 통해 Callback URL (SSV URL)이 등록되어 있어야 합니다.
  * 비디오 시청 완료 후 보상 이벤트가 발생해야 합니다.
  * 필요한 경우, 광고 요청 전에 SDK를 통해 USER ID 및 CUSTOM DATA 정보를 설정합니다.
* 클라이언트에서 설정한 USER ID 와 CUSTOM DATA 정보가 있다면 Callback URL (SSV URL)에 포함되어 호출하도록 적용되어 있습니다.
  * (예시) https://callback_url?param=value&**userid=valule&customdata=value**
  * 해당 설정은 반드시 광고 요청 전에 호출해야 정상적으로 데이터가 Callback URL (SSV URL)에 포함됩니다.
* SDK v1.3.7 이상에서 동작하며 이전 버전에서는 동작하지 않습니다.

```swift
  rewardedAd.setUserIdForSSV(userId: "<USER_ID>")
  rewardedAd.setCustomDataForSSV(customData: "<CUSTOM_DATA>")
```

## 에러코드
* [에러코드](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/%EC%97%90%EB%9F%AC%EC%BD%94%EB%93%9C) 를 통해 광고 실패에 대한 이유를 알 수 있습니다.

## 타겟팅 적용
* [타겟팅](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/%ED%83%80%EA%B2%9F%ED%8C%85) 적용으로 보다 높은 수익을 얻을 수 있습니다.

## 샘플 코드
* 샘플 프로젝트 [download](https://github.com/gomfactory/AdPie-iOS-SDK/archive/master.zip) 를 통해 샘플 코드를 확인할 수 있습니다.