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

        func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {

            // SDK 초기화
            AdPieSDK.sharedInstance().initWithMediaId("YOUR_MEDIA_ID")
        
            return true
        }

        ...
    }
```
## Step 3 : 레이아웃 관련 설정
### 1. 광고요소 선택
* 네이티브 광고의 요소 (**`① 아이콘`** **`② 제목`** **`③ 메인`** **`④ 설명`**) 중 사용할 요소를 미리 결정한다.
* 단, `① 아이콘` `② 제목` `③ 메인` `④ 설명` 중 최소 하나는 필수적으로 들어가야 하며, 선택한 요소에 따라 광고 물량에 차이가 발생한다.
* [WiderPlanet](http://www.widerplanet.com)을 통한 네이티브 광고는 현재 `③ 메인` 만 지원하고 있다.
![네이티브 샘플](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/ios_sdk_native_sample.png)

* 대시보드를 통해 슬롯을 생성하는 과정에서 슬롯유형에 네이티브(Native)를 선택하고, 네이티브 유형을 체크를 한다.
* 네이티브 유형은 앞서 선택한 필수 요소 (`① 아이콘` `② 제목` `③ 메인` `④ 설명`)에 해당된다.

![네이티브 유형](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/ios_sdk_native_type.png)
* 체크한 유형은 XIB 파일에 필수로 들어가야 광고를 성공적으로 받아볼 수 있다.

### 2. xib 파일에 광고의 요소 배치
* 아래의 예시는 광고의 요소(아이콘, 제목, 설명, 메인)이 놓여질 형태를 나타낸 것으로, 광고를 보여줄 xib 파일을 작성한다.
![네이티브 광고의 xib 파일](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/ios_sdk_native_xib_1.png)
* 네이티브 광고 템플릿 파일인 [AdPieNativeAdView.xib](https://github.com/gomfactory/AdPie-iOS-SDK/blob/master/AdPieSwiftSample/AdPieSwiftSample/AdPieNativeAdView.xib)를 참고하여 원하는 형태로 레이아웃을 구성한다.

## Step 4 : 광고 요청과 표출
* [사이트](http://my.adpies.com)에서 발급받은 Slot ID를 입력한다.
* 광고 호출에 대한 콜백이 필요하기에 델리게이트를 등록하며, 자세한 사항은 하단을 참고한다.

**ViewContorller.swift**
```swift
    - (void)viewDidLoad {
        ...

        // Slot ID 입력
        nativeAd = APNativeAd(slotId: "YOUR_SLOT_ID_HERE")
        // 델리게이트 등록
        nativeAd.delegate = self
        
        // 광고 요청
        nativeAd.load()
    }

    // MARK: - APNative delegates

    func nativeDidLoad(_ nativeAd: APNativeAd!) {
        // 광고 수신 성공
        
        // 네이티브 광고뷰 생성 및 추가
        let nativeAdView = Bundle.main.loadNibNamed("AdPieNativeAdView", owner: nil, options: nil)?[0] as! APNativeAdView
        view.addSubview(nativeAdView)
        
        // 제약 생성 및 적용
        var viewDictionary = [String: AnyObject]()
        viewDictionary["nativeAdView"] = nativeAdView
            
        view.addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "H:|[nativeAdView]|", options: [], metrics: nil, views: viewDictionary))
        
        view.addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "V:|[nativeAdView]|", options: [], metrics: nil, views: viewDictionary))
        
        // 광고뷰에 데이터 표출
        if nativeAdView.fillAd(nativeAd.getData()) {
            // 광고 클릭 이벤트 수신을 위해 등록
            nativeAd.registerView(forInteraction: nativeAdView)
        } else {
            nativeAdView.removeFromSuperview()
        }
    }
```

## 광고 이벤트
* 광고 호출에 대한 콜백을 받을 수 있다.
* ViewController.swift 에서 APNativeDelegate 프로토콜을 선언해야 한다.
* 네이티브광고 객체에 델리게이트를 등록한다.
* 델리게이트의 모든 메소드는 optional 로 사용하지 않는 메소드가 있다면 할당하지 않아도 된다.
* 광고를 성공적으로 수신한다면, 앞서 생성한 xib 파일을 통해 광고뷰(APNativeAdView)를 생성한다.
* nativeAdView.fillAd 메소드를 호출하여 광고뷰에 광고 데이터를 채운다.

**ViewContorller.swift**
```swift
    import UIKit
    import AdPieSDK

    class ViewController: UIViewController, APNativeDelegate {

        // MARK: - APNative delegates

        func nativeDidLoad(_ nativeAd: APNativeAd!) {
            // 광고 요청 완료 후 이벤트 발생
        
            // 네이티브 광고뷰 생성 및 추가
            let nativeAdView = Bundle.main.loadNibNamed("AdPieNativeAdView", owner: nil, options: nil)?[0] as! APNativeAdView
            view.addSubview(nativeAdView)
       
            // 제약 생성 및 적용 
            var viewDictionary = [String: AnyObject]()
            viewDictionary["nativeAdView"] = nativeAdView
            
            view.addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "H:|[nativeAdView]|", options: [], metrics: nil, views: viewDictionary))
        
            view.addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "V:|[nativeAdView]|", options: [], metrics: nil, views: viewDictionary))
        
            // 광고뷰에 데이터 표출
            if nativeAdView.fillAd(nativeAd.getData()) {
                // 광고 클릭 이벤트 수신을 위해 등록
                nativeAd.registerView(forInteraction: nativeAdView)
            } else {
                nativeAdView.removeFromSuperview()
            }
        }
    
        func nativeDidFail(toLoad nativeAd: APNativeAd!, withError error: Error!) {
            // 광고 요청 실패 후 이벤트 발생
            // error code : error._code
            // error message : error.localizedDescription
        }
    
        func nativeWillLeaveApplication(_ nativeAd: APNativeAd!) {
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
## 결과 (샘플)
![네이티브 샘플](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/ios_sdk_native_sample2.png)

## 샘플 코드
* [샘플 프로젝트](https://github.com/gomfactory/AdPie-iOS-SDK/tree/master/AdPieSwiftSample) 를 통해 샘플 코드를 확인할 수 있다.