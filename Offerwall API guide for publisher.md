# Offerwall API guide for publisher

### Getting Started

- 본 가이드는 TIP-BOX **오퍼월** 캠페인과 매체사 API 연동에 대한 내용입니다
- TIP-BOX의 오퍼월 리워드 캠페인을 연동하여 사용자에게 캠페인을 노출하고, 참여 실적에 따라 리워드를 지급할 수 있습니다
- DA(디스플레이) 광고 연동은 [DA API guide for publisher](DA%20API%20guide%20for%20publisher.md) 를 참고해주세요

### 연동 흐름도

```mermaid
sequenceDiagram
    actor 유저
    participant 매체사
    participant TIP-BOX
    participant 광고주

    매체사->>TIP-BOX: 1. 캠페인 리스트 조회 요청
    TIP-BOX-->>매체사: 캠페인 리스트 응답

    opt 노출 집계가 필요한 경우 (선택)
        매체사->>TIP-BOX: 2. 캠페인 노출 (노출 추적 API)
        TIP-BOX-->>매체사: impressionId 응답
    end

    매체사->>TIP-BOX: 3. 캠페인 참여 요청
    TIP-BOX-->>매체사: 랜딩 URL + clickId 응답

    유저->>광고주: 4. 랜딩 URL로 이동

    opt CPI 캠페인
        매체사->>TIP-BOX: 5. 설치 완료 통보 (CPI 완료 API)
        TIP-BOX->>광고주: 광고주 통보 → 인바운드 포스트백
    end

    TIP-BOX->>매체사: 6. 매체사 콜백 (실적 전송)

    매체사->>유저: 7. 리워드 지급

    opt 멀티 액션 캠페인
        Note over 매체사, TIP-BOX: 리워드가 있는 액션이 지급될 때마다 6~7 반복 (같은 clickId)
    end
```

### Prerequisites

- TIP-BOX 매체 어드민에서 **오퍼월 타입** 채널을 등록하고, 승인(ACTIVE) 후 발급되는 channelKey를 API 인증에 사용합니다
  (채널 타입이 오퍼월이 아닌 channelKey로 호출하면 `CHANNEL_TYPE_MISMATCH` 오류가 반환됩니다)
- 채널 등록 시 실적 수신을 위한 콜백 URL을 함께 설정합니다

---
# 1.캠페인 리스트 조회 API

- 5분 주기로 업데이트 받는 것을 추천드립니다
- method : GET
- production API url : https://ad.tip-box.kr/api/v1/reward/offerwall/campaigns
- test API url : http://dev.qtbit.co.kr:8037/api/v1/reward/offerwall/campaigns

- parameter : channelKey (필수), p (선택), category (선택), campaignKind (선택)


| 항목         | 설명      | 필수 | 비고                                                                         |
|------------|---------|----|----------------------------------------------------------------------------|
| channelKey | 매체사 채널 식별키 | O  | 매체 어드민에서 채널 승인 시 발급                                                       |
| p        | 플랫폼     |    | 기본 값은 전체이며, 구분하여 받을 경우 Android : 1, iOS : 2로 요청                            |
| category | 카테고리    |    | 기본 값은 전체이며, 구분하여 받을 경우 보험 : 01, 금융 : 02, 자동차보험 : 03, 카드 : 04, 기타 : 99로 요청 |
| campaignKind | 캠페인 구분 |    | 기본 값은 전체이며, 구분하여 받을 경우 일반 캠페인 : NORMAL, 멀티 액션 캠페인 : MULTI로 요청 (대소문자 구분). 그 외 값은 HTTP 200 + 응답 본문 `status` 400 으로 거부됩니다 |

> `category` 파라미터는 현재 값 체계를 정비 중입니다. 별도 안내 전까지는 전송하지 않는 것을 권장합니다 (전송 시 빈 리스트가 반환될 수 있습니다).

- 요청 예시 : https://ad.tip-box.kr/api/v1/reward/offerwall/campaigns?channelKey={channelKey}



| 항목                   | 형태            | 설명                                     | 비고                                                                                                          |
|----------------------|---------------|----------------------------------------|-------------------------------------------------------------------------------------------------------------|
| result               | int           | 응답 결과 값                                | 200인 경우에만 정상, '결과 코드' 참고                                                                                    |
| cnt                  | int           | 캠페인 수                                  |                                                                                                             |
| camp                 | array         | 캠페인 리스트                                |                                                                                                             |
| camp.adGroupId       | long          | 캠페인 식별값                                |                                                                                                             |
| camp.os              | string        | 모바일 OS                                 | ANDROID, IOS. p를 지정하지 않으면 동일 캠페인의 OS별 광고가 하나로 합쳐져 `ANDROID,IOS` 형태로 내려올 수 있습니다              |
| camp.name            | string(255)   | 캠페인명                                   |                                                                                                             |
| camp.bm              | int           | 캠페인 유형                                 | 1: CPA/MISSION, 2: CPE, 3: CPI, 4: CPS, 0: 기타(CPC, CPV, CPM)                                                |
| camp.type            | string(7)     | 캠페인 문자열 유형                                | MISSION, CPA, CPE, CPI, CPS, CPC, CPV, CPM                                                                  |
| camp.sub_type        | int     | 캠페인 하위 유형(bm 값이 1인 경우)                 | 0: 기본, 1: 플레이스 저장하기, 2: 퀴즈 맞추기, 3: 스토어상품 찜하기, 4: 스토어 알람받기, 5: 유튜브, 6: SNS                                   |
| camp.campaignKind    | string        | 캠페인 구분                                 | NORMAL: 일반 캠페인, MULTI: 멀티 액션 캠페인 (섹션 6 참고). 모든 캠페인에 포함됩니다. 다른 필드와 달리 camelCase 키입니다              |
| camp.answer_type     | int           | 정답 제출 방식                               | *아래 표 참고<br/>예시: 101 저장하기(스크린샷) 102 저장하기(텍스트), 201 퀴즈맞추기(텍스트 쇼핑), 202 퀴즈맞추기(텍스트 장소), ... 601 SNS(인스타그램 팔로우) |
| camp.package         | string(100)   | 패키지네임 또는 url scheme                    | android: package name, iOS: custom url(CPI 또는 CPE인 경우 제공)                                                   |
| camp.price           | int           | 캠페인 단가 (매체 단가)                        | 매체 채널에 설정된 요율이 적용된 값. MULTI 캠페인은 항상 0이며, 액션별 금액은 `camp.actions[].price` 를 사용해주세요              |
| camp.user_price      | int           | 유저 포인트                                  | 유저에게 실제 지급되는 포인트. 채널 설정 비율이 반영되어 매체 단가(price)보다 작을 수 있습니다. MULTI 캠페인은 항상 0 |
| camp.price_dollar    | double        | 캠페인 단가 (USD)                           | 현재 미제공 (항상 0)                                                                                              |
| camp.actions         | array         | 멀티 액션 캠페인의 액션 목록                       | `campaignKind` 가 MULTI 인 캠페인에만 포함되며 1개 이상입니다. NORMAL 캠페인에는 키가 없습니다. 원소의 키는 모두 camelCase 입니다      |
| camp.actions[].eventType | string    | 액션 이름                                  | 액션 식별값. 광고주 포스트백의 `eventType` 값이며, 콜백의 `eventName` 매크로 값과 같습니다                                    |
| camp.actions[].displayName | string  | 액션 표시명                                | 사용자 노출용 이름. 별도 표시명이 없으면 `eventType` 과 같은 값입니다                                                         |
| camp.actions[].price | int           | 액션 단가 (매체 단가)                      | 매체 채널에 설정된 요율이 적용된 값. 리워드 없이 참여 기록만 남는 액션은 0                                                       |
| camp.actions[].user_price | int      | 액션 유저 포인트                             | 유저에게 실제 지급되는 포인트. 채널 설정 비율이 반영되어 매체 단가(price)보다 작을 수 있습니다. 리워드 없이 참여 기록만 남는 액션은 0 |
| camp.actions[].sortOrder | int       | 액션 순서                                  | 값이 없으면 null. 표시 순서는 배열 순서를 따라주세요 (순서값 오름차순, 같으면 등록 순으로 정렬되어 내려옵니다)                              |
| camp.actions[].prerequisiteRequired | boolean | 선행 액션 필요 여부                  | true: 바로 앞 순서의 액션을 먼저 완료해야 이 액션의 리워드가 지급됩니다                                                         |
| camp.rewarddesc      | string(50)    | 캠페인 적립 조건 안내 (불필요한 태그 제거)              | ex) 앱 설치 후 회원가입 완료                                                                                          |
| camp.raw_rewarddesc  | string(50)    | 캠페인 적립 조건 안내                           | ex) 앱 설치 후 회원가입 완료                                                                                          |
| camp.joindesc        | string(65535) | 캠페인 참여 방법 안내 (불필요한 태그 제거)              |                                                                                                             |
| camp.raw_joindesc    | string(65535) | 캠페인 참여 방법 안내                           |                                                                                                             |
| camp.totalquantity   | int           | 해당 캠페인의 총 예산 (원)                       | 참여 가능 수량이 아닌 예산 금액입니다. 미설정 시 null                                                                         |
| camp.quantity        | int           | 해당 캠페인의 일 예산 (원)                       | 참여 가능 수량이 아닌 예산 금액입니다. 미설정 시 null. 일별 참여 가능 수량은 `daily_cap` 을 사용해주세요                                 |
| camp.daily_cap       | int           | 오늘 해당 매체가 참여 가능한 남은 수량                  | 0: 일일 한도 미설정 (일일 한도가 소진된 캠페인은 리스트에서 제외됩니다)                                                         |
| camp.enddate         | string(8)     | 캠페인 종료일                                | 1) 값이 있는 경우: YYYYMMDD 2) 값이 없는 경우: 별도 종료일 없음                                                                |
| camp.day_event_limit | int           | 일일 사용자당 참여 가능 횟수                       | `ad_event_limit` 가 1일 때만 적용. 0: 무제한, N: 하루 N번 참여 가능 (직전 참여 후 24시간÷N 이내 재참여 불가, 자정에 초기화) |
| camp.ad_event_limit  | int           | 중복 참여 허용 여부                            | 0: 중복 참여 불가 (사용자당 1회), 1: 중복 참여 허용 (`day_event_limit` 규칙 적용)                                             |
| camp.targetcarrier   | string(1)     | 통신사 타겟팅                                | 공백: 타겟 없음, 1: KT, 2: LGU+, 3: SKT                                                                           |
| camp.targetgender    | int           | 성별 타겟팅                                 | 0: 타겟 없음, 1: 남자, 2: 여자                                                                                      |
| camp.targetagemin    | int           | 최소 연령 타겟팅                              | 0: 타겟 없음                                                                                                    |
| camp.targetagemax    | int           | 최대 연령 타겟팅                              | 0: 타겟 없음                                                                                                    |
| camp.targetpkg       | string(100)   | 앱 패키지네임 타겟팅. AOS 캠페인일 경우에만 내려옵니다       |                                                                                                             |
| camp.detargetpkg     | string(100)   | 앱 패키지네임 디타겟팅. AOS 캠페인일 경우에만 내려옵니다      |                                                                                                             |
| camp.iconurl         | string(255)   | 캠페인의 아이콘 이미지 url                       |                                                                                                             |
| camp.ctv             | array         | 아이콘 이미지를 제외한 가로형, 세로형 소재 정보를 포함하고 있습니다 | 세부 항목 참고                                                                                                    |


camp -> ctv 세부 항목

| 항목   | 형태          | 설명                            |
|------|-------------|-------------------------------|
| type | int         | 1:가로형 소재, 1200*600, 2:1 ratio |
|      |             | 2:세로형 소재, 720*780             |
|      |             | 3:세로형 소재, 640*960             |
|      |             | 4:가로형 소재, 640*100             |
| url  | string(255) | 소재 url                        |

camp -> answer_type 세부 항목

| answer_type | 하위 유형        | 설명                      |
|-------------|---------------|-------------------------|
| 101         | 저장하기          | 스크린샷                    |
| 102         | 저장하기          | 텍스트                     |
| 201         | 퀴즈맞추기         | 텍스트(쇼핑)                 |
| 202         | 퀴즈맞추기         | 텍스트(장소)                 |
| 203         | 퀴즈맞추기         | 텍스트(블로그, 홈페이지, 기타)      |
| 301         | 상품찜           | 스크린샷(네이버쇼핑)             |
| 302         | 상품찜           | 스크린샷(카카오쇼핑)             |
| 303         | 상품찜           | 스크린샷(카카오선물하기)           |
| 304         | 상품찜           | 스크린샷(무신사)               |
| 305         | 상품찜           | 스크린샷(에이블리)              |
| 401         | 알림받기          | 스크린샷                    |
| 402         | 알림받기          | 텍스트                     |
| 501         | 유튜브           | 스크린샷(시청)                |
| 502         | 유튜브           | 스크린샷(구독)                |
| 503         | 유튜브           | 스크린샷(쇼츠좋아요)             |
| 504         | 유튜브           | 스크린샷(영상좋아요)             |
| 505         | 유튜브           | 스크린샷(영상좋아요+채널구독)        |
| 601         | SNS           | 스크린샷(인스타그램 팔로우)         |
| 602         | SNS           | 스크린샷(인스타그램 게시물 좋아요)     |
| 603         | SNS           | 스크린샷(카카오 채널 추가)         |


#### 응답 예시
```json
{
    "result": 200,
    "cnt": 3,
    "camp": [
        {
          "adGroupId": 415405,
          "os": "ANDROID",
          "name": "A 강남역 맛집 우대포 강남역점 육회 명소 퀴즈맞추기",
          "bm": 1,
          "type": "MISSION",
          "answer_type": 201,
          "sub_type": 2,
          "price": 20,
          "user_price": 16,
          "price_dollar": 0,
          "rewarddesc": "퀴즈 정답 입력하기",
          "joindesc": "[참여방법]\r\n1. 미션 페이지 클릭하기\r\n2. 강남역 맛집 우대포 강남역점 육회 <- 복사하기, \r\n3. 붙여넣기 후 해당 플레이스 클릭 -> 주변 -> 명소 클릭\r\n4. {명소} 1번째 장소는? 단어를 입력 하면 완료!\r\n\r\n\r\n[주의사항] \r\n이미 참여한 이력이 있다면 리워드가 지급되지 않을 수 있습니다. \r\nWIFI가 아닌 환경에서는 데이터 이용료가 발생할 수 있습니다.",
          "raw_rewarddesc": "퀴즈 정답 입력하기",
          "raw_joindesc": "<p>[참여방법]</p><p>1. 미션 페이지 클릭하기<br>2. 강남역 맛집 우대포 강남역점 육회 &lt;- 복사하기,<br>3. 붙여넣기 후 해당 플레이스 클릭 -&gt; 주변 -&gt; 명소 클릭<br>4. {명소} 1번째 장소는? 단어를 입력 하면 완료!</p><p>[주의사항]</p><p>이미 참여한 이력이 있다면 리워드가 지급되지 않을 수 있습니다.<br>WIFI가 아닌 환경에서는 데이터 이용료가 발생할 수 있습니다.</p>",
          "totalquantity": 14000,
          "quantity": 2000,
          "daily_cap": 150,
          "enddate": "20240724",
          "targetcarrier": "",
          "targetgender": 0,
          "targetagemin": 0,
          "targetagemax": 0,
          "targetpkg": "",
          "detargetpkg": "",
          "ad_event_limit": 0,
          "day_event_limit": 1,
          "iconurl": "https://webapp.superap.io/res/quiz_icon.png",
          "ctv": [
            {
              "type": 1,
              "url": "https://webapp.superap.io/res/quiz_1200-600_1.png"
            },
            {
              "type": 2,
              "url": "https://webapp.superap.io/res/quiz_720-780_1.png"
            }
          ],
          "campaignKind": "NORMAL"
        },
        {
            "adGroupId": 405080,
            "os": "ANDROID,IOS",
            "name": "목포 맛집 목포관광오리탕 오리탕 저장하기",
            "bm": 1,
            "type": "MISSION",
            "answer_type": 101,
            "sub_type": 1,
            "price": 19,
            "user_price": 15,
            "price_dollar": 0,
            "rewarddesc": "플레이스 저장하기",
            "joindesc": "[참여방법]\r\n1. 미션 페이지 클릭 -> 플레이스 더보기 클릭 후\r\n2. 홈 메뉴에서 플레이스 저장 하고 저장된 화면 캡쳐하기 \r\n3. 돌아와서 캡쳐화면 업로드 하면 완료! \r\n\r\n\r\n\r\n\r\n[주의사항]\r\n이미 참여한 이력이 있다면 리워드가 지급되지 않을 수 있습니다.\r\nWIFI가 아닌 환경에서는 데이터 이용료가 발생할 수 있습니다.",
            "raw_rewarddesc": "플레이스 저장하기",
            "raw_joindesc": "<p>[참여방법]</p><p>1. 미션 페이지 클릭 -&gt; 플레이스 더보기 클릭 후<br>2. 홈 메뉴에서 플레이스 저장 하고 저장된 화면 캡쳐하기<br>3. 돌아와서 캡쳐화면 업로드 하면 완료!</p><p>[주의사항]</p><p>이미 참여한 이력이 있다면 리워드가 지급되지 않을 수 있습니다.<br>WIFI가 아닌 환경에서는 데이터 이용료가 발생할 수 있습니다.</p>",
            "totalquantity": 6000,
            "quantity": 200,
            "daily_cap": 0,
            "enddate": "20240728",
            "targetcarrier": "",
            "targetgender": 0,
            "targetagemin": 0,
            "targetagemax": 0,
            "targetpkg": "",
            "detargetpkg": "",
            "ad_event_limit": 1,
            "day_event_limit": 1,
            "iconurl": "https://webapp.superap.io/res/place_icon.png",
            "ctv": [
              {
                "type": 1,
                "url": "https://webapp.superap.io/res/place_1200-600_2.png"
              },
              {
                "type": 2,
                "url": "https://webapp.superap.io/res/place_720-780_2.png"
              }
            ],
            "campaignKind": "NORMAL"
        },
        {
            "adGroupId": 420117,
            "os": "ANDROID",
            "name": "B 쇼핑앱 설치 후 회원가입",
            "bm": 1,
            "type": "CPA",
            "answer_type": null,
            "sub_type": null,
            "price": 0,
            "user_price": 0,
            "price_dollar": 0,
            "rewarddesc": "앱 설치 후 회원가입 완료",
            "joindesc": "[참여방법]\r\n1. 앱 설치하기\r\n2. 회원가입 완료하기",
            "raw_rewarddesc": "앱 설치 후 회원가입 완료",
            "raw_joindesc": "<p>[참여방법]</p><p>1. 앱 설치하기<br>2. 회원가입 완료하기</p>",
            "totalquantity": 300000,
            "quantity": 30000,
            "daily_cap": 0,
            "enddate": "20240831",
            "targetcarrier": "",
            "targetgender": 0,
            "targetagemin": 0,
            "targetagemax": 0,
            "targetpkg": "",
            "detargetpkg": "",
            "ad_event_limit": 0,
            "day_event_limit": 1,
            "iconurl": "https://example.com/res/shop_icon.png",
            "ctv": [],
            "campaignKind": "MULTI",
            "actions": [
              {
                "eventType": "install",
                "displayName": "앱 설치",
                "price": 100,
                "user_price": 80,
                "sortOrder": 1,
                "prerequisiteRequired": false
              },
              {
                "eventType": "signup",
                "displayName": "회원가입",
                "price": 300,
                "user_price": 240,
                "sortOrder": 2,
                "prerequisiteRequired": true
              },
              {
                "eventType": "detail_view",
                "displayName": "상품 상세 보기",
                "price": 0,
                "user_price": 0,
                "sortOrder": 3,
                "prerequisiteRequired": false
              }
            ]
        }
    ]
}
```

---
# 2.캠페인 노출 추적 API

- 오퍼월 캠페인이 사용자에게 노출되는 시점에 호출하여 노출을 집계합니다.
- 노출 집계가 필요한 경우에만 선택적으로 호출하며, 참여/적립의 필수 선행 조건은 아닙니다.
- 서버는 노출 요청을 중복 제거하지 않습니다. 호출할 때마다 노출 1건으로 집계되므로 실제 노출 1회당 1번만 호출해주세요.

### 요청
- method : GET
- production API url : https://reward.tip-box.kr/api/impression
- test API url : https://dev-pb.qtbit.co.kr/api/impression

> **매크로 매핑 기반 파라미터 전달**
>
> GET 방식은 참여 요청 API와 동일하게 매체 어드민의 **채널 관리 > 매크로 설정**에서 구성한 매크로 매핑에 따라 파라미터가 처리됩니다.
> 매체사는 자사 시스템의 파라미터명으로 값을 전달하면, TIP-BOX가 매크로 매핑 설정에 따라 내부 필드로 자동 변환합니다.

#### 필수 파라미터

아래는 내부적으로 매핑되어야 하는 필수 필드 목록입니다. GET의 실제 Query Parameter명은 매크로 매핑 설정에 따라 달라질 수 있습니다.

| 항목                   | 형태     | 필수 | 설명                                              |
|----------------------|--------|----|-------------------------------------------------|
| channelKey           | string | O  | 매체사 채널 식별키 (매크로 매핑 대상이 아닌 고정 파라미터입니다)          |
| userId               | string | O  | 참여 유저 식별값 (최대 255자)                             |
| adId (또는 adGroupId) | long   | O  | 광고(그룹) 식별값. 둘 중 하나는 반드시 존재해야 합니다               |
| osType               | string | O  | 모바일 OS (ANDROID, IOS). adGroupId와 함께 광고 조회에 사용됩니다  |

#### 선택 파라미터

| 항목            | 형태     | 설명                     |
|---------------|--------|------------------------|
| ip            | string | 참여 단말기 IP              |
| osVersion     | string | OS 버전                  |
| deviceModel   | string | 단말기 모델                 |
| deviceBrand   | string | 단말기 제조사                |
| deviceNetwork | string | 네트워크 타입 (WIFI, MOBILE) |
| deviceCarrier | string | 통신사 (SKT, KT, LGU+)    |
| deviceAdid    | string | 광고 식별자 (ADID/IDFA)     |
| userAgent     | string | User-Agent             |

### 응답
| 항목                 | 형태     | 설명                       |
|--------------------|--------|--------------------------|
| status             | int    | HTTP 상태 코드               |
| code               | string | 응답 코드 (OK)               |
| message            | string | 응답 메시지                   |
| data.impressionId  | string | 노출 식별값 (MongoDB ObjectId) |

#### 응답 예시
```json
{
    "status": 200,
    "code": "OK",
    "message": "ok",
    "data": {
        "impressionId": "507f1f77bcf86cd799439011"
    }
}
```

> **에러 응답**
>
> 에러가 발생해도 HTTP 상태 코드는 200으로 응답하며, 응답 본문의 `status`·`code` 로 결과를 구분합니다.
> - 400 : 잘못된 요청 (`VALIDATION_FAILED` 필수 파라미터 누락, `CHANNEL_TYPE_MISMATCH` 채널 타입과 광고 형식 불일치)
> - 405 : 매체 또는 광고를 찾을 수 없음 (`MEDIA_NOT_FOUND`, `AD_NOT_FOUND` — adGroupId·osType 조합에 해당하는 광고 없음 포함)
> - 406 : 승인 대기·비활성·거절된 채널 (`CHANNEL_PENDING`, `CHANNEL_INACTIVE`, `CHANNEL_REJECTED`)
> - 502 : 종료되었거나 진행 중이 아닌 캠페인 (`AD_ENDED`)

---
# 3.캠페인 참여 요청 API


- 광고에 참여하기 위해서는 캠페인 참여 요청 API를 호출해 참여 가능 여부를 확인해야 합니다.
- 참여 유저의 데이터 정보를 많이 전달 할 수록 더 많은 캠페인에 참여할 수 있습니다.

### 요청
- method : GET
- production API url : https://reward.tip-box.kr/api/participate
- test API url : https://dev-pb.qtbit.co.kr/api/participate

> **매크로 매핑 기반 파라미터 전달**
>
> 참여 요청 API는 콜백과 동일하게 매체 어드민의 **채널 관리 > 매크로 설정**에서 구성한 매크로 매핑에 따라 파라미터가 처리됩니다.
> 매체사는 자사 시스템의 파라미터명으로 값을 전달하면, TIP-BOX가 매크로 매핑 설정에 따라 내부 필드로 자동 변환합니다.
>
> 예를 들어, 매크로 매핑에서 `"userId": "uid"` 로 설정한 경우:
> ```
> /api/participate?channelKey=xxx&uid=user123&adGroupId=415405&...
> ```
> `uid` 파라미터가 내부적으로 `userId`로 매핑됩니다.

#### 필수 파라미터

아래는 내부적으로 매핑되어야 하는 필수 필드 목록입니다. 실제 Query Parameter명은 매크로 매핑 설정에 따라 달라질 수 있습니다.

| 항목         | 형태     | 필수 | 설명                                                   |
|------------|--------|----|------------------------------------------------------|
| channelKey | string | O  | 매체사 채널 식별키 (매체 어드민에서 발급). 매크로 매핑 대상이 아닌 고정 파라미터입니다   |
| userId     | string | O  | 참여 유저 식별값                                            |
| adGroupId  | long   | O  | 광고 식별값 |
| osType     | string | O  | 모바일 OS (ANDROID, IOS). adGroupId와 함께 광고 조회에 사용되며, 누락 시 광고를 찾을 수 없습니다 |
| callbackParam | string | O | 매체사 정의 파라미터. 포스트백(콜백)을 통해 다시 전달받을 수 있는 값입니다. 매크로 매핑이 설정된 채널은 값이 비어 있으면 요청이 거부됩니다 |
| ip         | string | O  | 참여 단말기 IP                                            |
| deviceAdid | string | O  | 광고 식별자 (Android: ADID, iOS: IDFA)                    |

#### 선택 파라미터

| 항목            | 형태      | 설명                              | 비고                                              |
|---------------|---------|----------------------------------|---------------------------------------------------|
| impressionId  | string  | 노출 식별값                         | 섹션 2 노출 추적 API 응답의 `impressionId`. 매크로 매핑 대상이 아니며 파라미터명 `impressionId` 그대로 전달합니다 |
| osVersion     | string  | OS 버전                           |                                                   |
| deviceModel   | string  | 단말기 모델                          |                                                   |
| deviceBrand   | string  | 단말기 제조사                         |                                                   |
| deviceNetwork | string  | 네트워크 타입                         | 3G, 4G, 5G, WIFI                                  |
| deviceCarrier | string  | 통신사                             | SKT, KT, LGU+                                    |
| userAgent     | string  | User-Agent                       |                                                   |
| affiliateId   | string  | 하위 매체 아이디                       |                                                   |
| age           | int     | 유저 연령 정보                        | 연령 타겟팅 캠페인일 경우 필수                                |
| gender        | int     | 유저 성별 정보                        | 0: 모름, 1: 남자, 2: 여자. 성별 타겟팅 캠페인일 경우 필수           |

### 응답
| 항목              | 형태     | 설명              |
|-----------------|--------|-----------------|
| status          | int    | HTTP 상태 코드      |
| code            | string | 응답 코드           |
| message         | string | 응답 메시지          |
| data.landingUrl | string | 캠페인 랜딩 URL      |
| data.clickId    | string | 클릭 식별값          |
| data.needsComplete | boolean | CPI 완료 통보(섹션 4-3) 호출 필요 여부 |

#### 응답 예시
```json
{
    "status": 200,
    "code": "OK",
    "message": "ok",
    "data": {
        "landingUrl": "https://example.com/campaign/landing?click_id=abc123",
        "clickId": "abc123",
        "needsComplete": false
    }
}
```

> 에러가 발생해도 HTTP 상태 코드는 200으로 응답하며, 응답 본문의 `status`·`code` 로 결과를 구분합니다. 이 경우 `data` 는 내려가지 않습니다. 코드 목록은 '결과 코드'를 참고해주세요.

---
# 4.설치형(CPI) 캠페인

- 본 섹션은 CPI(앱 설치) 캠페인에만 해당하는 안내입니다.

### 4-1. 개요
- CPI 캠페인 참여는 섹션 3의 캠페인 참여 요청 API를 동일하게 호출하는 것으로 시작합니다.
- 참여 요청 API 응답으로 앱스토어 랜딩 URL과 clickId가 전달됩니다.
- 참여 요청 API 응답의 `data.needsComplete` 가 `true` 인 경우 설치 완료 후 CPI 완료 API(4-3)를 호출해야 합니다.
- 요청 파라미터는 섹션 3을 참고해주세요.

### 4-2. CPI 전환 인정 흐름

CPI 전환은 매체사가 설치 완료를 통보하는 방식으로 인정됩니다.

1. 매체사가 설치 완료를 확인한 뒤, CPI 완료 API(4-3)를 호출해 완료를 통보합니다.
2. TIP-BOX가 광고주에게 완료를 통보하고, 되돌아오는 인바운드 포스트백으로 전환을 확정합니다.
3. 전환이 확정되면 매체사 서버로 실적 콜백이 전송됩니다 (섹션 5 참고).

### 4-3. 설치형(CPI) 참여 완료 API

- 매체사가 CPI 설치 완료를 TIP-BOX로 통보하는 API입니다.
- **본 API의 200 응답은 "완료 통보 접수됨"을 의미하며, 리워드 적립 완료를 보장하지 않습니다.** 실제 적립은 되돌아오는 인바운드 포스트백 → 매체사 콜백(섹션 5)을 통해 처리됩니다.

#### 요청
- method : GET
- production API url : https://reward.tip-box.kr/api/participate/complete
- test API url : https://dev-pb.qtbit.co.kr/api/participate/complete

| 항목         | 형태     | 필수 | 설명                                                      |
|------------|--------|----|---------------------------------------------------------|
| channelKey | string | O  | 매체사 채널 식별키                                              |
| clickId    | string | O  | 완료 대상 참여 ID. 섹션 3 참여 요청 응답의 `clickId` 값을 그대로 사용합니다     |

#### 응답
| 항목      | 형태     | 설명                    |
|---------|--------|-----------------------|
| status  | int    | HTTP 상태 코드            |
| code    | string | 응답 코드                 |
| message | string | 응답 메시지                |

#### 응답 예시
```json
// 완료 통보 접수 (성공 또는 멱등)
{
    "status": 200,
    "code": "ACCEPTED",
    "message": "완료 통보가 접수되었습니다."
}
```
```json
// 완료 통보 실패
{
    "status": 900,
    "code": "COMPLETE_FAILED",
    "message": "완료 통보에 실패했습니다."
}
```

> **에러 응답**
> - 400 : 비-CPI 광고 등 잘못된 요청
> - 405 : 매체/참여를 찾을 수 없음 (유효하지 않은 clickId 포함)

---
# 5.실적 전송 (콜백)

- 캠페인을 정상적으로 참여 완료했을 때, 매체사 서버로 리워드 적립 요청을 보냅니다
  (폐사에서 직접 적립 처리하지 않습니다)
- 멀티 액션 캠페인은 참여 완료 시 1회가 아니라, 같은 `clickId` 로 액션이 지급될 때마다 1회씩 보냅니다 (섹션 6 참고)
- 리워드 적립 요청을 받을 콜백 URL은 매체 어드민의 채널 설정에서 등록합니다
- 콜백은 HTTP GET 또는 POST 방식으로 전송됩니다 (매체사 설정에 따라 결정)

### 콜백 매크로

TIP-BOX는 매체사별로 콜백 URL의 파라미터 구성을 동적으로 설정할 수 있습니다.
매체사의 콜백 URL과 매크로 매핑은 매체 어드민의 **채널 관리 > 매크로 설정**에서 설정하며, 아래의 매크로를 사용할 수 있습니다.

> 매체사의 기존 콜백 스펙에 맞추어 파라미터명과 값을 자유롭게 매핑할 수 있습니다.

![매체 어드민 매크로 설정 화면](asset/admin-macro-setting.png)

#### 사용 가능한 매크로 목록

**식별 정보**

| 매크로명        | 설명                    |
|---------------|-----------------------|
| clickId       | 클릭 트래킹 ID            |
| userId        | 참여 유저 식별값             |
| affiliateId   | 하위 매체 아이디             |
| mediaId       | 매체 계정 ID              |
| deviceAdid    | 광고 식별자 (ADID/IDFA)    |
| callbackParam | 매체사 정의 파라미터           |

**캠페인 정보**

| 매크로명          | 설명                   |
|----------------|----------------------|
| campaignId     | 캠페인 ID               |
| adGroupId      | 광고그룹 ID              |
| adFormat       | 광고 형식 (오퍼월 캠페인은 `offerwall`) |
| adType         | 광고 유형. 소문자로 전달 (`cpi`, `cpe`, `cpa`, `mission`, `cps`, `cpc`, `cpv`, `cpm`) |
| eventName      | 지급된 액션 이름. 멀티 액션 캠페인은 `camp.actions[].eventType` 값 (일반 캠페인은 액션 구분에 사용하지 않으며 내부 이벤트 값이 전달될 수 있습니다) |
| eventId        | 지급 건 식별값. 멀티 액션 캠페인은 액션 지급마다 다른 값 (일반 캠페인은 빈 문자열) |

> `eventName`·`eventId` 는 채널 설정 화면의 매크로 목록에 추가되기 전까지는 TIP-BOX 연동 담당자가 매핑을 대신 설정합니다. 멀티 액션 캠페인을 노출하려면 연동 담당자에게 요청해주세요.

**금액 정보**

| 매크로명          | 설명           |
|----------------|--------------|
| mediaPrice    | 매체 지급액       |
| profit         | 매체 수익        |
| userPrice      | 유저 지급액 (원) |
| userPoint      | 유저 포인트    |

- 멀티 액션 캠페인의 금액 매크로는 해당 콜백에서 지급된 액션의 금액 기준으로 전달됩니다.

**디바이스 정보**

| 매크로명         | 설명                   |
|---------------|----------------------|
| ip            | 참여 단말기 IP             |
| osType        | OS 유형 (ANDROID, IOS)  |
| platform      | OS 유형 (osType 과 동일한 값) |
| osVersion     | OS 버전                |
| deviceModel   | 단말기 모델               |
| deviceBrand   | 단말기 제조사              |
| deviceCarrier | 통신사                  |
| deviceNetwork | 네트워크 타입              |
| userAgent     | User-Agent            |

**유저 정보**

| 매크로명   | 설명     |
|---------|--------|
| age     | 유저 연령  |
| gender  | 유저 성별  |

**기타**

| 매크로명           | 설명                   |
|-----------------|----------------------|
| clickTimestamp   | 클릭 시각 (KST epoch)   |

- 값이 없는 매크로는 빈 문자열로 전달됩니다 (금액 매크로는 `0`).

#### 동적 매크로 매핑 방식

매크로 매핑은 JSON 형태로 설정되며, 두 가지 방식을 지원합니다.

**1) 단순 매핑** : 매크로 값을 그대로 파라미터에 전달

```json
{
  "userId": "uid",
  "clickId": "click_id",
  "profit": "pft"
}
```
- 형식 : `"매크로명": "파라미터명"`
- 위 설정시 콜백 URL에 `uid={userId값}&click_id={clickId값}&pft={profit값}` 형태로 전달됩니다

**2) 열거형 매핑** : 매크로 값을 매체사에서 사용하는 코드값으로 변환하여 전달

```json
{
  "osType": {
    "paramName": "os",
    "values": {
      "IOS": "1",
      "ANDROID": "2"
    }
  }
}
```
- 형식 : `"매크로명": { "paramName": "파라미터명", "values": { "원래값": "변환값" } }`
- 위 설정시 OS가 IOS인 경우 `os=1`, ANDROID인 경우 `os=2`로 전달됩니다

#### 동적 매크로 설정 예시

아래는 매체사 콜백 URL과 매크로 매핑의 전체 예시입니다.

**콜백 URL** : `https://publisher.com/callback`

**매크로 매핑 설정** :
```json
{
  "userId": "uid",
  "clickId": "click_id",
  "campaignId": "cid",
  "mediaPrice": "price",
  "callbackParam": "cb",
  "osType": {
    "paramName": "os",
    "values": {
      "IOS": "1",
      "ANDROID": "2"
    }
  }
}
```

**실제 전송되는 콜백 URL** :
```
https://publisher.com/callback?uid=user123&click_id=663f1a2b3c4d5e6f&cid=12345&price=100&cb=my_param&os=2
```

---
# 6.멀티 액션 캠페인

- 본 섹션은 캠페인 리스트의 `camp.campaignKind` 가 `MULTI` 인 캠페인에만 해당하는 안내입니다.

### 6-1. 개요
- 멀티 액션 캠페인은 한 캠페인 안에 여러 단계의 액션(예: 앱 설치 → 회원가입)이 있고, 액션마다 리워드가 따로 지급되는 캠페인입니다.
- 액션 목록과 액션별 금액은 캠페인 리스트 응답의 `camp.actions` 로 전달됩니다. 캠페인 단위 금액 `camp.price` 는 항상 0입니다.
- 참여 요청은 일반 캠페인과 동일하게 섹션 3의 캠페인 참여 요청 API를 1회 호출합니다. 액션마다 참여 요청을 다시 보내지 않습니다.

### 6-2. 참여·지급 흐름

1. 매체사가 캠페인 참여 요청 API(섹션 3)를 호출해 `clickId` 를 받습니다.
2. 유저가 액션을 완료할 때마다 광고주가 TIP-BOX로 액션별 실적을 통보합니다.
3. TIP-BOX가 지급 조건을 확인한 뒤, 액션이 지급될 때마다 매체사 서버로 콜백을 1회씩 보냅니다 (섹션 5 참고). 따라서 같은 `clickId` 로 콜백이 여러 번 전송됩니다.

지급 규칙
- 같은 액션은 한 참여에서 1회만 지급됩니다.
- 리워드 없이 참여 기록만 남는 액션(`camp.actions[].price` 0)은 지급되지 않으며 콜백도 전송되지 않습니다.
- `prerequisiteRequired` 가 true 인 액션은 바로 앞 순서의 액션이 먼저 완료된 경우에만 지급됩니다.
- 액션별 수량이 소진되면 해당 액션은 지급되지 않습니다.
- 액션 구성은 참여 요청 시점 기준으로 적용됩니다. 참여 이후 캠페인의 액션이 추가·변경되어도 이미 참여한 유저에게는 참여 시점의 액션이 적용됩니다.

### 6-3. 매체사 구현 체크리스트

- 콜백 중복 판정은 `clickId` 단독이 아니라 `clickId` + `eventName`(액션 이름)으로 해주세요. `clickId` 만으로 판정하면 두 번째 액션부터의 콜백이 중복으로 처리됩니다. 지급 건 단위 식별값이 필요하면 `eventId` 를 사용할 수 있습니다.
- 콜백에서 액션을 구분하려면 매크로 매핑에 `eventName`(필요 시 `eventId`)이 포함되어야 합니다. 채널 설정 화면의 매크로 목록에 추가되기 전까지는 TIP-BOX 연동 담당자가 매핑을 대신 설정하므로, 멀티 액션 캠페인을 노출하기 전에 연동 담당자에게 요청해주세요.
- 유저에게 보여줄 액션 이름은 `displayName` 을 사용하고, `eventType` 은 콜백의 `eventName` 과 대조하는 식별값으로 사용해주세요.
- `sortOrder` 는 null 일 수 있으므로 액션 표시 순서는 `actions` 배열 순서를 따라주세요.
- `price` 가 0인 액션은 리워드가 없는 단계이므로, 유저에게 리워드 없음을 구분해 표시하는 것을 권장합니다.

---
## 공통
- 캠페인 리스트 조회 / 참여 요청 API의 `result`(또는 `status`)로 반환되는 코드 목록입니다
- 노출 추적 API·CPI 완료 API는 각 섹션에 명시된 `code`(OK / ACCEPTED / COMPLETE_FAILED 등)와 HTTP 상태 코드를 따릅니다

### result code

| 항목  | 내용           |
|-----|--------------|
| 200 | 성공           |
| 300 | 검토중으로 적립 대기  |
| 400 | 잘못된 요청       |
| 401 | 등록되지 않은 매체   |
| 402 | 유저 정보 오류     |
| 403 | 캠페인 정보 오류    |
| 405 | 참여 이력 오류     |
| 406 | 매체 오류        |
| 407 | 타겟팅 매칭 실패    |
| 500 | 종료된 캠페인      |
| 501 | 중복 참여        |
| 502 | 참여할 수 없는 캠페인 |
| 900 | 시스템 오류       |

## Authors

* **CHOI BAWOO** - *Integration technical support* - bw@adbc.co.kr


