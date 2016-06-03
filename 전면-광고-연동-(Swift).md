## Step 1 : 준비
* [프로젝트 설정](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%84%A4%EC%A0%95)을 통해 광고 연동을 위한 준비를 한다.


## Step 2 : SDK 초기화
* 앱 구동시 최초 SDK 를 초기화하여야 광고 요청이 가능하다.
* [사이트](http://my.adpies.com)에서 발급받은 Media ID를 입력한다.

**AppDelegate.swift**
```swift
    import UIKit
    import AdPieSDK

    @UIApplicationMain
    class AppDelegate: UIResponder, UIApplicationDelegate {

        var window: UIWindow?

        func application(application: UIApplication, didFinishLaunchingWithOptions 
launchOptions: [NSObject: AnyObject]?) -> Bool {

            // SDK 초기화
            AdPieSDK.sharedInstance().initWithMediaId("YOUR_MEDIA_ID")
        
            return true
        }

        ...
    }
```
## Step 3 : 광고 요청과 표출
* ViewController에 광고 요청을 위한 객체를 생성한다.
* [사이트](http://my.adpies.com)에서 발급받은 Slot ID를 입력한다.
* 광고 요청과 표출로 메소드가 각각 나누어져 있기에, 요청을 미리하고 표출을 필요할 때 한다.(Preload)
* 광고를 요청하기 위해서는 `load`를 호출하고, 표출하기 위해서는 `presentFromRootViewController:`를 호출한다.

**ViewController.swift**
```swift
    import UIKit
    import AdPieSDK

    class ViewController: UIViewController, APInterstitialDelegate {

        var interstitial: APInterstitial!
    
        override func viewDidLoad() {
            
            ...
        
            // Slot ID 입력
            self.interstitial = APInterstitial(slotId: "YOUR_SLOT_ID")
            // 델리게이트 등록
            self.interstitial.delegate = self
            // 광고 요청
            self.interstitial.load()
        }

        // MARK: - APInterstitial delegates
    
        func interstitialDidLoadAd(interstitial: APInterstitial!) {
            // 광고 로딩 완료 후 이벤트 발생
        
            // 광고 요청 후 즉시 노출하고자 할 경우 아래의 코드를 추가한다.
            if (self.interstitial.isReady()) {
                // 광고 표출
                self.interstitial.presentFromRootViewController(self)
            }
        }
    }
```

## 광고 이벤트 (옵션)
* 광고 호출에 대한 콜백을 받을 수 있다.
* ViewController.swift 에서 APInterstitialDelegate 프로토콜을 선언해야 한다.
* `setDelegate:` 메소드를 통해 델리게이트를 등록한다.
* 델리게이트의 모든 메소드는 optional 로 사용하지 않는다면 할당하지 않아도 된다.

**ViewContorller.swift**
```swift
    import UIKit
    import AdPieSDK

    class ViewController: UIViewController, APInterstitialDelegate {

        var interstitial: APInterstitial!
    
        override func viewDidLoad() {

            ...

            // 델리게이트 등록
            self.interstitial.delegate = self
        }

        // MARK: - APInterstitial delegates
    
        func interstitialDidLoadAd(interstitial: APInterstitial!) {
            // 광고 로딩 완료 후 이벤트 발생
        
            // 광고 요청 후 즉시 노출하고자 할 경우 아래의 코드를 추가한다.
            if (self.interstitial.isReady()) {
                // 광고 표출
                self.interstitial.presentFromRootViewController(self)
            }
        }
    
        func interstitialDidFailToLoadAd(interstitial: APInterstitial!, withError error: NSError!) {
            // 광고 요청 또는 표출 실패 후 이벤트 발생
            // error code : error.code
            // error message : error.localizedDescription
        }
    
        func interstitialWillPresentScreen(interstitial: APInterstitial!) {
            // 광고 표출 후 이벤트 발생
        }
    
    
        func interstitialWillDismissScreen(interstitial: APInterstitial!) {
            // 광고가 표출한 뒤 종료하기 전에 이벤트 발생
        }
    
        func interstitialDidDismissScreen(interstitial: APInterstitial!) {
            // 광고가 표출한 뒤 종료한 후 이벤트 발생
        }
    
        func interstitialWillLeaveApplication(interstitial: APInterstitial!) {
            // 광고 클릭 후 이벤트 발생
        }

    }
```

## 에러코드
* [에러코드](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/%EC%97%90%EB%9F%AC%EC%BD%94%EB%93%9C) 를 통해 광고 실패에 대한 이유를 알 수 있다.

## 타겟팅 적용 (옵션)
* 타겟팅 적용으로 보다 높은 수익을 얻을 수 있다.
* 형태 : 성별, 위치, 출생일
```swift
    {
        // 성별 (남성 : AP_GENDER_MALE, 여성 : AP_GENDER_FEMALE, 알수없음 : AP_GENDER_UNKNOWN)
        APTargetingData.sharedInstance().gender = AP_GENDER_FEMALE
        // 출생일 (YYYYMMDD)
        APTargetingData.sharedInstance().yearOfBirthday = 19700101
        // 위치 (위도)
        APTargetingData.sharedInstance().latitude = self.currentLocation.coordinate.latitude
        // 위치 (경도)
        APTargetingData.sharedInstance().longitude = self.currentLocation.coordinate.longitude
    }
```

## 샘플 코드
* [샘플 프로젝트](https://github.com/gomfactory/AdPie-iOS-SDK/tree/master/AdPieSwiftSample) 를 통해 샘플 코드를 확인할 수 있다.