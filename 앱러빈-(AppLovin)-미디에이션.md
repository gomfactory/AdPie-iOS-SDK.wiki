## AppLovin Mediation
* 앱러빈의 미디에이션 중 하나의 애드 네트워크(Ad Network)로 구성할 수 있다.

## 미디에이션 추가 준비
* AdPie SDK 버전 1.4.5 이상 

## Step 1 : Custom Event 클래스 추가
* 샘플 앱 [다운로드](https://github.com/gomfactory/AdPie-iOS-SDK/archive/master.zip)
* 샘플 (ObjC, Swift) 디렉토리 > Mediations 디렉토리 > AppLovinAdapterAdPie 디렉토리가 존재하는지 확인한다. 
* 개발중인 Xcode 프로젝트를 열고, "AppLovinAdapterAdPie" 디렉토리를 Xcode 프로젝트로 드래그하여 추가한다.

![image](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/xcode_applovin_1.png)

## Step 2 : 미디에이션 등록(Custom Event)
* 아래의 절차대로 진행을 해야 하며, 자세한 사항은 [Custom SDK Network Integration Guide](https://dash.applovin.com/documentation/mediation/android/mediation-setup/custom-sdk) 를 확인한다.
* 1) [앱러빈](https://www.applovin.com) 사이트에서 로그인을 한다.
* 2) 사이드바에서 [MAX > Mediation > Manage > Networks](https://dash.applovin.com/o/mediation/networks/) 를 선택한다.
* 3) 페이지 하단에 있는 **Click here to add a Custom Network**를 클릭한다.
* 4) Network Type은 **SDK**를 선택하고 Custom Network 이름을 입력한다.
* 5) iOS Adapter Class Name에 `AppLovinAdPieAdapter`를 입력한다.
  - AppLovinAdPieAdapter: 배너(Banner), 전면(Interstitial), 보상(Reward), 네이티브(Native) 광고용 클래스

![image](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/applovin_dashboard_2.png)
* 6) 저장 (Save)를 클릭한다.
* 7) [MAX > Mediation > Manage > Ad Units](https://dash.applovin.com/o/mediation/ad_units/) 에서 AdPie를 추가할 Ad Unit을 선택한다.
* 8) **App ID (optional)** 에 AdPie에서 발급받은 `Media ID` 를 **Placement ID** 에 `Slot ID`를 입력한다.
![image](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/applovin_dashboard_4.png)
* 9) 저장 (Save)를 클릭한다.