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
* 네이티브 광고의 요소 (**`① 아이콘`** **`② 제목`** **`③ 설명`** **`④ 메인`** `⑤ 액션버튼`) 중 사용할 요소를 미리 결정한다.
* 단, `① 아이콘` `② 제목` `③ 설명` `④ 메인` 중 최소 하나는 필수적으로 들어가야 하며, 선택한 요소에 따라 광고 물량에 차이가 발생한다.
* [WiderPlanet](http://www.widerplanet.com)을 통한 네이티브 광고는 현재 `④ 메인` 만 지원하고 있다.
* `⑤ 액션버튼` 이 없을 때보다 있을 때 CTR이 높게 나오기에 가능한 넣는 것을 추천한다.
* `⑥ 옵트아웃` 은 자동으로 우측 상단에 붙이고 있기에 텍스트 영역과 겹치지 않도록 고려해야 한다. (옵트아웃 이미지 크기 : 20, 상단 및 우측 여백 : 5)
![네이티브 샘플](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/ios_sdk_native_sample.png)

* 대시보드를 통해 슬롯을 생성하는 과정에서 슬롯유형에 네이티브(Native)를 선택하고, 네이티브 유형을 체크를 한다.
* 네이티브 유형은 앞서 선택한 필수 요소 (`① 아이콘` `② 제목` `③ 메인` `④ 설명`)에 해당된다.

![네이티브 유형](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/ios_sdk_native_type.png)
* 체크한 유형은 XIB 파일에 필수로 들어가야 광고를 성공적으로 받아볼 수 있다.

### 2. xib 파일에 광고의 요소 배치
* 아래의 예시는 광고의 요소(아이콘, 제목, 설명, 메인, 액션버튼)이 놓여질 형태를 나타낸 것으로, 광고를 보여줄 xib 파일을 작성한다.
![네이티브 광고의 xib 파일](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/ios_sdk_native_xib_2.png)
* 네이티브 광고 템플릿 파일인 [AdPieTableViewCell.xib](https://github.com/gomfactory/AdPie-iOS-SDK/blob/master/AdPieSwiftSample/AdPieSwiftSample/AdPieTableViewCell.xib)를 참고하여 원하는 형태로 레이아웃을 구성한다.

## Step 4 : 광고 요청
* [사이트](http://my.adpies.com)에서 발급받은 Slot ID를 입력한다.
* 광고 호출에 대한 콜백이 필요하기에 델리게이트를 등록하며, 자세한 사항은 하단을 참고한다.

**ViewContorller.swift**
```swift
import UIKit
import AdPieSDK

class ViewController: UITableViewController, APNativeDelegate {
    
    var nativeAd: APNativeAd!

    var itemsArray: NSMutableArray!
    var adViewDictionary: NSMutableDictionary!
    var adRowIndex: Int!

    - (void)viewDidLoad {
        ...

        // 광고가 존재하는 테이블뷰 셀을 저장하기 위해 생성
        adViewDictionary = NSMutableDictionary()
        
        // 광고의 테이블 인덱스
        adRowIndex = 10
        
        // 광고를 위한 xib 파일 등록
        tableView.register(UINib.init(nibName: "AdPieTableViewCell", bundle: nil), forCellReuseIdentifier: "AdPieTableViewCell")
        
        // 광고 객체 생성 (Slot ID 입력)
        nativeAd = APNativeAd(slotId: "YOUR_SLOT_ID_HERE")
        // 델리게이트 등록
        nativeAd.delegate = self
        
        // 광고 요청
        nativeAd.load()
    }

    ...
}

```

## Step 4 : 광고 표출 (광고 이벤트 수신)
* 광고 호출에 대한 콜백을 받을 수 있다.
* ViewController.swift 에서 APNativeDelegate 프로토콜을 선언해야 한다.
* 네이티브광고 객체에 델리게이트를 등록한다.
* 델리게이트의 메소드 중 성공, 실패에 대한 부분은 required 로 할당이 필요하며, 그 외 optional 부분은 사용하지 않는다면 할당하지 않아도 된다.
* 광고를 성공적으로 수신한다면, 앞서 생성한 xib 파일을 통해 광고뷰(APNativeAdView)를 생성한다.
* `nativeAdView.fillAd` 메소드를 호출하여 광고뷰에 광고 데이터를 채운다.

**ViewContorller.swift**
```swift
import UIKit
import AdPieSDK

class ViewController: UITableViewController, APNativeDelegate {

    // MARK: - Table view data source

    override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        
        if itemsArray.object(at: indexPath.row) is APNativeAdData {

            // 광고 노출

            let cellIdentifier = "AdPieTableViewCell"
            let cell = tableView.dequeueReusableCell(withIdentifier: cellIdentifier, for: indexPath) as! AdPieTableViewCell
            
            adViewDictionary?[String(format: "%@_%d", cellIdentifier,indexPath.row)] = cell
            
            let nativeAdData = itemsArray.object(at: indexPath.row) as? APNativeAdData
            
            // 광고뷰에 데이터 표출
            if cell.nativeAdView.fillAd(nativeAdData) {
                // 광고 클릭 이벤트 수신을 위해 등록
                nativeAd.registerView(forInteraction: cell.nativeAdView)
            }
            
            return cell
            
        } else {
            // 컨텐츠 표출
        }
    }

    // MARK: - APNative delegates

    func nativeDidLoad(_ nativeAd: APNativeAd!) {
        // 광고 요청 완료 후 이벤트 발생 (성공)
        
        if nativeAd.nativeAdData != nil {
            if itemsArray.object(at: adRowIndex) is APNativeAdData {
                itemsArray.replaceObject(at: adRowIndex, with: nativeAd.nativeAdData)
            } else {
                itemsArray.insert(nativeAd.nativeAdData, at: adRowIndex)
            }
        }
        
        tableView.reloadData()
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

## 결과 (샘플)
![네이티브 샘플](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/ios_sdk_native_sample3.png)

## 샘플 코드
* [샘플 프로젝트](https://github.com/gomfactory/AdPie-iOS-SDK/tree/master/AdPieSwiftSample) 를 통해 샘플 코드를 확인할 수 있다.