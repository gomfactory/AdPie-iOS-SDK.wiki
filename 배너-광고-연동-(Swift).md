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
## Step 3 : 광고뷰 생성
* 띠배너 생성시 가로의 크기는 320 이상, 세로의 크기는 50으로 생성한다. (가로는 디바이스 전체 너비를 추천한다.)
* 띠배너의 경우 320 사이즈의 이미지로 가운데에 채워지고 나머지는 배경색으로 채워진다.

### 1. 코드를 통한 생성
**ViewContorller.swift**
```swift
    import UIKit
    import AdPieSDK

    class ViewController: UIViewController, APAdViewDelegate {

        var adView: APAdView!
    
        override func viewDidLoad() {

            ...

            // 가로 길이를 디바이스 전체 영역, 세로는 50으로 고정
            let bannerSize = CGSizeMake(self.view.bounds.width, 50)
        
            // 하단에 위치할 경우
            let originX = (self.view.bounds.size.width - bannerSize.width) / 2
            let originY = self.view.bounds.size.height - bannerSize.height
        
            self.adView = APAdView(frame: CGRect(x: originX, y: originY, width: bannerSize.width, height: bannerSize.height))

            self.view.addSubview(self.adView)
        }
    }
```

### 2. 인터페이스 빌더를 통한 생성

1) `AdPieSDK`를 `ViewController.swift` 파일에 import 한다.

**ViewContorller.swift**
```swift
    import UIKit
    import AdPieSDK

    class ViewController: UIViewController, APAdViewDelegate {

        @IBOutlet weak var adView: APAdView!

    }
```
2) storyboard 파일에서 UIView를 생성하고, Custom Class을 `APAdView`로 변경한다.
![Storyboard 1](https://camo.githubusercontent.com/113ccc2af20fa5c1f6ce894c27162714b6af0a24/687474703a2f2f7973756e6e792e697074696d652e6f72672f61647069652f73637265656e73686f74382e706e67)
3) 광고 뷰의 사이즈 및 정렬을 지정한다. (Constraints 설정)
* Ad View Width = Superview.Width
* Ad View Height = 50,
* Ad View Center X = Superview.Center X
* Ad View Bottom = Bottom Layout Top
![Stroyboard 2](https://camo.githubusercontent.com/7915085e6bd167994181ad512266b8388d4dfb00/687474703a2f2f7973756e6e792e697074696d652e6f72672f61647069652f73637265656e73686f74392e706e67)
4) 광고 뷰를 코드에 참조한다.
![Stroyboard 3](https://camo.githubusercontent.com/7e95335839782602108a43fc34ef469fe0e285e2/687474703a2f2f7973756e6e792e697074696d652e6f72672f61647069652f73637265656e73686f7431302e706e67)
5) 아래의 이미지는 광고 뷰의 생성이 화면을 나타낸다.
![Stroyboard 4](https://camo.githubusercontent.com/8c588ca4313660eb9d1c7a18f1d045404ecf7236/687474703a2f2f7973756e6e792e697074696d652e6f72672f61647069652f73637265656e73686f7431312e706e67)


## Step 4 : 광고 요청과 표출
* [사이트](http://my.adpies.com)에서 발급받은 Slot ID를 입력한다.

**ViewContorller.swift**
```swift
    override func viewDidLoad() {

        ...
        
        // Slot ID 입력 (Banner)
        self.adView.slotId = "YOUR_SLOT_ID"
        
        // 광고 요청
        self.adView.load()
    }
```

## Step 5 : 회전 관련 적용
* 회전을 지원하면서 광고 뷰를 코드로 생성하는 경우 회전시 별도로 처리를 해주어야 한다. (Step 3_1)
* 인터페이스 빌더를 통해 AutoLayout이 적용된 경우에는 넘어간다. 

**ViewController.swift**
```swift
    override func viewDidLayoutSubviews() {
        super.viewDidLayoutSubviews()

        // 회전을 지원하는 경우 광고 뷰의 회전 처리를 위해 필수적으로 구현을 해주어야 한다.
        
        // 가로 길이를 디바이스 전체 영역, 세로는 50으로 고정
        let bannerSize = CGSizeMake(self.view.bounds.width, 50)
        
        // 하단에 위치할 경우
        let originX = (self.view.bounds.size.width - bannerSize.width) / 2
        let originY = self.view.bounds.size.height - bannerSize.height

        // 광고뷰 위치 및 크기 재설정
        self.adView.frame = CGRectMake(originX, originY, bannerSize.width, bannerSize.height)
    }
```

## 광고 이벤트 (옵션)
* 광고 호출에 대한 콜백을 받을 수 있다.
* ViewController.swift 에서 APAdViewDelegate 프로토콜을 선언해야 한다.
* `setDelegate:` 메소드를 통해 델리게이트를 등록한다.
* 델리게이트의 모든 메소드는 optional 로 사용하지 않는다면 할당하지 않아도 된다.

**ViewContorller.swift**
```swift
    import UIKit
    import AdPieSDK

    class ViewController: UIViewController, APAdViewDelegate {
        override func viewDidLoad() {
        
            ....

            // 델리게이트 등록
            self.adView.delegate = self
        }

        // MARK: - APAdView delegates
    
        func adViewDidLoadAd(view: APAdView!) {
            // 광고 표출 성공 후 이벤트 발생
        }
    
        func adViewDidFailToLoadAd(view: APAdView!, withError error: NSError!) {
            // 광고 요청 또는 표출 실패 후 이벤트 발생
            // error code : error.code
            // error message : error.localizedDescription
        }
    
        func adViewWillLeaveApplication(view: APAdView!) {
            // 광고 클릭 후 이벤트 발생
        }
    }
````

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