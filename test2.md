

# 본 문서에 관하여 
* 원스토어에서 제공하는 결제 모듈(안드로이드 SDK)과 Server API 연동을 위한 전반의 내용을 간략히 연동 개발사의 관점에서 작성하였다.
* 본 문서에서 가이드하는 연동 상의 Business Flow는 원스토어에서 권장하는 방식이며 개발사의 시스템 특성에 따라 적절히 변경 적용 개발이 가능하다.
* 각 기능별 세부 내용은 원스토어 개발자 센터의 공식 가이드를 통하여 확인이 가능하다. 


# 용어정의
* IAP(In-App Purchase, 인앱결제): 부분유료화 인앱 상품 결제
* 개발사(Merchant): 원스토어에서 제공하는 결제 모듈을 연동하여  결제서비스를 제공하는 업체
* 인앱상품(Product ID, 이하 PID) : 개발사에서 배포하는 앱 내부에서 판매하는 개별 상품, 해당 상품은 원스토어에서 제공하는 상품 ID에 1:1로 대응됨
* IAP SDK(이하 SDK): 안드로이드 단말의 결제 서비스 연동을 위한 library로 .jar 파일 형태로 제공
* IapPlugin: IAP SDK와 동일
* 결제 Transaction : 개별 결제건에 대한 세부 내용과 진행 흐름 전반을 의미
* TXID : 결제 완료시 SDK에서 응답(response)값으로 전달되는 값으로, 원스토어에서 발행하는 결제건에 고유로 부여되는 ID (Payment Transaction ID)
* TID : TXID와 별개로 개별 결제건에 대해서 개발사가 직접 부여할 수 있는 고유ID
* 전자영수증 : 결제 완료시 SDK에서 TXID와 함께 응답값으로 전달되는 값으로, 결제 세부 내용에 대한 전자서명값 


# 원스토어 IAP의 주요 특성
* 인앱상품의 유형에 따라 결제시 중복 구매 불가 및 구매 가능 시간이 관리됨 
>* 결제가 정상 완료된 상품에 대한 ‘사용완료’ 혹은 ‘소비’의 개념은 없음
>* 개발사의 앱 서버(Billing)에서 판매된 상품의 사용 가능 여부의 이력 관리 필요
* 결제에 대한 완료여부를 단말(SDK의 응답)을 통해서만 알 수 있음
>* 결제 완료 후 SDK의 응답값 중 저장이 필요한 값은 개발사에서 저장 관리 필요
>* 향후 개별 결제건에 대한 Server to Server Notification 제공 예정


# 사전 준비 상항 및 개발 진행 흐름
* 개발자센터 개발사 계정 생성
* 앱 및 상품 정보 설정 및 생성
* 테스트 환경에서 SDK 연동 개발
* 앱 검증요청 및 상품 판매상태 전환
>* Live 모드(SDK의 Release모드)상에서는 원스토어의 상품 결제 검증이 완료된 상태에서만 정상 결제가 가능함


# 권장 개발 흐름
* SDK를 실제 단말App에 연동하여 결제 기능 개발
* SDK에서 제공하는 각종 Command API 를 호출하여 정상 응답 확인
* ONEstore에서 제공하는 Server to Server API를 호출하여 정상 응답 확인

# IAP SDK : 결제 기능 연동 (Android 파트)
* 안드로이드 단말상 연동을 위한 초기 환경 설정 및 전반의 내용은 아래의 링크를 참조
>* [IAP Developer Guide](https://github.com/ONE-store/inapp-sdk/wiki/IAP-Developer-Guide) 
* 결제 처리 Flow
>* 아래 그림상 IapPlugin이 SDK에 해당되며, 단말에 설치되는 App이 YourApp 에 해당됨
>* 그림상 결제 요청과 응답시의 Parameter는 필수 인자만 표시함
>* SDK로 부터 정상 응답을 받은 경우 일부값(3번 항목, 최소 권고사항)을 아래와 같이 App의 Server로 전송하여 처리필요 

|Parameter|Type|필수|설명| 
|:-----:|:-----:|:-----:|-----|
|appId |string|O|- 개발자센터에서 생성&발행되는 app의 id값<br />- 10자리 고정값 (‘OA’로 시작)<br />ex) OA00001234|

```
{
   "api_version" : "(api version)", 
   "identifier" : "(request id)", 
   "method" : "purchase", 
   "result" : {
"code" : "(result code)",
"message" : "(result message)",
"txid" : "(id)",
"receipt" : "(encode receipt using Base64)", 
"count" : "(count of product)",
"product" : [ { "(product information)" } ]
   }
}
```






