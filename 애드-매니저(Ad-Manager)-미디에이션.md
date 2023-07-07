## Google AdManager Mediation
* 구글 애드매니저의 미디에이션 중 하나의 애드 네트워크(Ad Network)로 구성할 수 있다.

## 미디에이션 추가 준비
* AdPie SDK 버전 1.4.5 이상 

## Step 1 : Custom Event 클래스 추가
* 샘플 앱 [다운로드](https://github.com/gomfactory/AdPie-iOS-SDK/archive/master.zip)
* 압축 해제 후, Mediations 디렉토리 > AdMobAdapterAdpie 디렉토리가 존재하는지 확인한다. 
* 개발중인 Xcode 프로젝트를 열고, "AdMobAdapterAdpie" 디렉토리를 Xcode 프로젝트로 드래그하여 추가한다.

![image](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/xcode_admob_1.png)

## Step 2 : 미디에이션 등록
* 아래의 절차대로 진행을 해야 하며, 자세한 사항은 [미디에이션](https://support.google.com/admanager/answer/6272813?hl=ko&sjid=17829723247869263806-AP) 를 확인한다.
* 1) [애드매니저](https://admanager.google.com) 사이트 통해 로그인을 한다.
* 2) 수익 파트너 등록이 되어 있지 않으면 아래와 같이 등록한다.
*     (1) 관리 > 업체을 클릭한다.
      (2) 새 회사를 클릭한다.
      (3) 광고 네트워크를 선택한다.
      (4) 이름에 'AdPie'로 입력한다.
      (5) 광고 네트워크에서 'MoPub'을 선택하고 미디에이션을 활성화한다.
      (6) 저장을 누른다.
![Custom Event](https://github.com/gomfactory/AdPie-Android-SDK/wiki/image/android_sdk_admanager_customevent.png)
* 3) 수익 그룹이 등록되어 있지 않으면 아래와 같이 등록한다.
*     (1) 게재 > 수익 그룹을 클릭한다.
      (2) 새 수익 그룹을 클릭한다.
      (3) 보고를 위해 알아보기 쉬운 고유한 수익 그룹 이름을 입력한다.
      (4) 수익 그룹으로 타겟팅하려는 광고 형식과 인벤토리 유형을 선택한다.
      (5) 저장을 누른다.
* 4) 수익 그룹에서 AdPie를 수익파트너로 추가하기
*     (1) 게재 > 수익 그룹을 클릭한다.
      (2) 수정할 수익 그룹의 이름을 클릭한다.
      (3) 수익 파트너 추가를 클릭한다.
      (4) 수익 파트너 드롭다운에서 앞에서 등록한 'AdPie' 수익 파트너를 선택한다.
      (5) 통합 유형을 '맞춤 이벤트'로 기본 설정 확인한다.
      (6) 타겟팅하려는 플랫폼('iOS' 또는 'Android')을 선택한다.
      (7) 상태 ('운영중' 또는 '비활성화')를 선택한다.
      (8) 기본 CPM을 입력한다.
      (9) 추가 수익 파트너 세부 정보를 입력한다. (자세한 내용은 아래 참고한다.)
      (10) 저장을 누른다.

> Label은 구분하기 쉬운 값을 입력한다.

> Class Name 에는 광고 유형에 맞게 아래의 클래스 이름을 입력한다.
  * AdMobAdPieBannerAd: 배너(Banner) 광고용 클래스
  * AdMobAdPieInterstitialAd: 전면(Interstitial) 광고용 클래스
  * AdMobAdPieRewardedAd: 보상(Reward) 광고용 클래스

> Parameter(선택사항) 정보에는 AdPie에서 발급받은 **Media ID**와 **Slot ID**를 `{"app_id":"Insert_Media_ID", "slot_id":"Insert_Slot_ID"}` 형식으로 입력한다. 
![Custom Event](https://github.com/gomfactory/AdPie-iOS-SDK/wiki/image/admanager_dashboard_1.png)
