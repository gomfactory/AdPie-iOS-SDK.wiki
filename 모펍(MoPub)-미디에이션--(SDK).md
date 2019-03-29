## MoPub Mediation
* 모펍(MoPub)의 미디에이션 중 하나의 애드 네트워크(Ad Network)로 구성할 수 있다.
* 지원하는 광고 포맷으로는 배너, 전면배너, 네이티브(이미지)가 있다.

## Step 1 : 준비
* 연동하려는 앱이 MoPub 계정에 등록되어 있으며, MoPub SDK와 연동되어 있어야 한다.
* 연동하려는 앱이 AdPie 계정에 등록되어 있어야 하며, [프로젝트 설정](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%84%A4%EC%A0%95)을 통해 AdPie 광고 연동을 위한 준비를 한다.

## Step 2 : Custom Event 클래스 추가
* 프로젝트 설정에서 다운로드한 [`AdPie-iOS-SDK-master.zip`](https://github.com/gomfactory/AdPie-iOS-SDK/archive/master.zip) 파일내에서 `MediationAdapter/MoPubAdapter` 의 class 파일(.h 와 .m)을 프로젝트에 복사를 진행한다.
- AdPieAdapterConfiguration
- `AdPieBannerCustomEvent` : 모펍 미디에이션을 위한 띠배너용 CustomEvent 클래스
- AdPieConfig
- `AdPieInterstitialCustomEvent` : 모펍 미디에이션을 위한 전면배너용 CustomEvent 클래스
- AdPieNativeAdAdapter
- AdPieNativeAdRenderer
- `AdPieNativeCustomEvent` : 모펍 미디에이션을 위한 네이티브용 CustomEvent 클래스
![Import Adapter Guide](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/ios_sdk_mopub_customevent_adapter.png)

## Step 3 : 광고 요청 관련 코드 적용 (네이티브 광고만 해당)

* 네이티브 광고 랜더링을 위해서 `AdPieNativeAdRenderer` 를 통해 생성된 MPNativeAdRendererConfiguration 객체를 배열에 추가해야 광고가 정상 노출된다.
```objective-c
- (void) loadAd {
    // MoPub Renderer Settings
    MPStaticNativeAdRendererSettings *settings = [[MPStaticNativeAdRendererSettings alloc] init];
    settings.renderingViewClass = [YourNativeAdView class];
    MPNativeAdRendererConfiguration *config = [MPStaticNativeAdRenderer 
    rendererConfigurationWithRendererSettings:settings];

    // AdPie Renderer Settings
    MPStaticNativeAdRendererSettings *adpieRendererSettings = [[MPStaticNativeAdRendererSettings alloc] init];
    adpieRendererSettings.renderingViewClass = [YourNativeAdView class];
    MPNativeAdRendererConfiguration *adpieRendererConfig = [AdPieNativeAdRenderer 
    rendererConfigurationWithRendererSettings:settings];

    NSArray* configurations = @[config, adpieRendererConfig];

    MPNativeAdRequest *adRequest = [MPNativeAdRequest requestWithAdUnitIdentifier:@"YOUR_AD_UNIT_ID" 
    rendererConfigurations:configurations];
}
```

## Step 4 : 미디에이션 등록(Custom Event)
* 아래의 절차대로 진행을 해야 하며, 자세한 사항은 [Networks (Custom SDK Network)](https://developers.mopub.com/publishers/ui/networks/) 를 확인한다.
* 1) [모펍](https://app.mopub.com) 사이트 통해 로그인을 한다.
* 2) **Networks** 탭을 클릭한다.
* 3) **New Network** 버튼을 클릭하여 팝업창을 띄운다.
* 4) **Choose a network** 탭에서 맨 하단까지 스크롤하여 Custom networks > **Custom SDK network** 을 선택하여 이동한다.
* 6) **Network settings** 탭에서 정보를 작성 후 **App & ad Unit** 탭까지 이동한다.
* 7) 앱 리스트 중 적용할 앱의 광고 지면에 **Custom Event Class** 와 **Custom Event Class Data** 를 입력한다.

> Custom Event Class 정보에는 `AdPieBannerCustomEvent` 또는 `AdPieInterstitialCustomEvent` 또는 `AdPieNativeCustomEvent` 를 입력한다.

> Parameter 정보에는 AdPie에서 발급받은 **Slot ID** 정보를 JSON 형식으로 {"mediaId":"INSERT_YOUR_MEDIA_ID", "slotId":"INSERT_YOUR_SLOT_ID"} 으로 입력한다.

![Custom Event](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/ios_sdk_mopub_customevent.png)

* 8) **Save & Close** 버튼을 클릭한다.