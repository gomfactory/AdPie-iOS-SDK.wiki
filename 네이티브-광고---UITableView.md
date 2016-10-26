## Step 1 : 준비
* [프로젝트 설정](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%84%A4%EC%A0%95)을 통해 광고 연동을 위한 준비를 한다.

## Step 2 : SDK 초기화
* 앱 구동시 최초 SDK 를 초기화하여야 광고 요청이 가능하다.
* [사이트](http://my.adpies.com)에서 발급받은 Media ID를 입력한다.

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
![네이티브 광고의 xib 파일](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/ios_sdk_native_xib_2.png)
* 네이티브 광고 템플릿 파일인 [AdPieTableViewCell.xib](https://github.com/gomfactory/AdPie-iOS-SDK/blob/master/AdPieSample/AdPieSample/AdPieTableViewCell.xib)를 참고하여 원하는 형태로 레이아웃을 구성한다.

## Step 4 : 광고 요청과 표출
* [사이트](http://my.adpies.com)에서 발급받은 Slot ID를 입력한다.
* 광고 호출에 대한 콜백이 필요하기에 델리게이트를 등록하며, 자세한 사항은 하단을 참고한다.

**ViewController.h**
```objective-c
#import <AdPieSDK/AdPieSDK.h>
#import "AdPieTableViewCell.h"
#import <UIKit/UIKit.h>

@interface NativeAdTableViewController : UITableViewController <UITableViewDataSource, APNativeDelegate>

@property(strong, nonatomic) APNativeAd *nativeAd;

@property(strong, nonatomic) NSMutableArray *itemsArray;
@property(strong, nonatomic) NSMutableDictionary *adViewDictionary;
@property(nonatomic) int adRowIndex;

@end

```

**ViewContorller.m**
```objective-c
    - (void)viewDidLoad {
        ...

        // 광고가 존재하는 테이블뷰 셀을 저장하기 위해 생성
        self.adViewDictionary = [[NSMutableDictionary alloc] init];

        // 광고의 테이블 인덱스
        self.adRowIndex = 10;
    
        // 광고를 위한 xib 파일 등록
        [self.tableView registerNib:[UINib nibWithNibName:@"AdPieTableViewCell" bundle:nil] forCellReuseIdentifier:@"AdPieTableViewCell"];
    
        // Slot ID 입력
        self.nativeAd = [[APNativeAd alloc] initWithSlotId:@"YOUR_SLOT_ID_HERE"];
        // 델리게이트 등록
        self.nativeAd.delegate = self;
    
        // 광고 요청
        [self.nativeAd load];

    }

    #pragma mark APNativeAd delegates
    - (void)nativeDidLoadAd:(APNativeAd *)nativeAd {
        // 광고 수신 성공

        if(nativeAd.getNativeAdData){
            if([[self.itemsArray objectAtIndex:self.adRowIndex] isKindOfClass:[APNativeAdData class]] == YES){
                [self.itemsArray replaceObjectAtIndex:self.adRowIndex withObject:nativeAd.getNativeAdData];
            }else{
                [self.itemsArray insertObject:nativeAd.getNativeAdData atIndex:self.adRowIndex];
            }
        }
    
        [self.tableView reloadData];
    }

    #pragma mark - Table view data source
    - (NSInteger)numberOfSectionsInTableView:(UITableView *)tableView {
        return 1;
    }

    - (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section {
        return [self.itemsArray count];
    }

    - (CGFloat)tableView:(UITableView *)tableView heightForRowAtIndexPath:(NSIndexPath *)indexPath {
    
        if([[self.itemsArray objectAtIndex:indexPath.row] isKindOfClass:[APNativeAdData class]] == YES){
        
            BOOL isValidLayout = NO;
        
            NSString *cellIdentifier = @"AdPieTableViewCell";
        
            if(self.adViewDictionary){
                id cell = [self.adViewDictionary objectForKey:[NSString stringWithFormat:@"%@_%d", cellIdentifier, (int)indexPath.row]];
            
                if(cell && [cell isKindOfClass:[AdPieTableViewCell class]]){
                    if(((AdPieTableViewCell *)cell).nativeAdView){
                        isValidLayout = ((AdPieTableViewCell *)cell).nativeAdView.isValidLayout;
                    }
                }
            }
        
            if(isValidLayout){
                if ([[[UIDevice currentDevice] systemVersion] floatValue] >= 8.0) {
                    // ios 8+
                    return UITableViewAutomaticDimension;
                }else{
                    // 광고 형태와 사이즈에 따라 수정
                    return 300;
                }
            }else{
                return 0;
            }
        }else{
            if ([[[UIDevice currentDevice] systemVersion] floatValue] >= 8.0) {
                    // ios 8+
                    return UITableViewAutomaticDimension;
            }else{
                    return self.tableView.rowHeight;
            }
        }
    }

    - (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    
        if([[self.itemsArray objectAtIndex:indexPath.row] isKindOfClass:[APNativeAdData class]] == YES){
            NSString *cellIdentifier = @"AdPieTableViewCell";
            AdPieTableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:cellIdentifier forIndexPath:indexPath];
        
            [self.adViewDictionary setObject:cell forKey:[NSString stringWithFormat:@"%@_%d", cellIdentifier, (int)indexPath.row]];
        
            APNativeAdData *nativeAdData = [self.itemsArray objectAtIndex:indexPath.row];
        
            // 광고뷰에 데이터 표출
            if ([cell.nativeAdView fillAd:nativeAdData]) {
            // 광고 클릭 이벤트 수신을 위해 등록
                [self.nativeAd registerViewForInteraction:cell.nativeAdView];
            }
        
            return cell;
        }else{
            NSString *cellIdentifier = @"SimpleTableViewCell";
            UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:cellIdentifier forIndexPath:indexPath];
        
            return cell;
        }
    }

```

## 광고 이벤트
* 광고 호출에 대한 콜백을 받을 수 있다.
* ViewController.h 에서 APNativeDelegate 프로토콜을 선언해야 한다.
* `setDelegate:` 메소드를 통해 델리게이트를 등록한다.
* 델리게이트의 모든 메소드는 optional 로 사용하지 않는 메소드가 있다면 할당하지 않아도 된다.
* 광고를 성공적으로 수신한다면, 앞서 생성한 xib 파일을 통해 광고뷰(APNativeAdView)를 생성한다.
* [nativeAdView fillAd:] 메소드를 호출하여 광고뷰에 광고 데이터를 채운다.

**ViewContorller.h**
```objective-c
    #import <UIKit/UIKit.h>
    #import <AdPieSDK/AdPieSDK.h>

    @interface ViewController : UIViewController <APNativeDelegate>

    @end
```

**ViewController.m**
````objective-c
#pragma mark APNativeAd delegates

- (void)nativeDidLoadAd:(APNativeAd *)nativeAd {
    // 광고 요청 완료 후 이벤트 발생

}

- (void)nativeDidFailToLoadAd:(APNativeAd *)nativeAd
                          withError:(NSError *)error {

    // 광고 요청 실패 후 이벤트 발생
    // error code : [error code]
    // error message : [error localizedDescription]
}

- (void)nativeWillLeaveApplication:(APNativeAd *)nativeAd {
    // 광고 클릭 후 이벤트 발생
}
````

## 에러코드
* [에러코드](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/%EC%97%90%EB%9F%AC%EC%BD%94%EB%93%9C) 를 통해 광고 실패에 대한 이유를 알 수 있다.

## 타겟팅 적용 (옵션)
* 타겟팅 적용으로 보다 높은 수익을 얻을 수 있다.
* 형태 : 성별, 위치, 출생일
```objective-c
    {
        // 성별 (남성 : AP_GENDER_MALE, 여성 : AP_GENDER_FEMALE, 알수없음 : AP_GENDER_UNKNOWN)
        [APTargetingData sharedInstance].gender = AP_GENDER_FEMALE;
        // 출생일 (YYYYMMDD)
        [APTargetingData sharedInstance].yearOfBirthday = 19700101;
        // 위치 (위도)
        [APTargetingData sharedInstance].latitude = self.currentLocation.coordinate.latitude;
        // 위치 (경도)
        [APTargetingData sharedInstance].longitude = self.currentLocation.coordinate.longitude;
    }

```

## 결과 (샘플)
![네이티브 샘플](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/ios_sdk_native_sample3.png)

## 샘플 코드
* [샘플 프로젝트](https://github.com/gomfactory/AdPie-iOS-SDK/tree/master/AdPieSample) 를 통해 샘플 코드를 확인할 수 있다.