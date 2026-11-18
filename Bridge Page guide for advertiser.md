# Bridge Page guide for advertiser

### Getting Started

- 본 가이드는 귀사의 미션(브릿지) 페이지를 TIP-BOX 매체사들에게 노출시키기 위한 가이드입니다
- TIP-BOX 페이지 안에 귀사의 브릿지 페이지가 **iframe** 으로 삽입되고, 귀사 페이지는 **postMessage** 로 TIP-BOX 페이지에 이벤트를 전달합니다
- TIP-BOX 페이지는 전달받은 이벤트를 각 매체사가 요구하는 방식(앱 내 이동, 앱 리워드 통보 등)으로 변환해 처리합니다
- 덕분에 귀사는 매체사별 규격을 몰라도 **아래 두 가지 메시지만** 보내면 됩니다

```
┌ 매체 앱 ───────────────────────────────────────────┐
│ ┌ TIP-BOX 페이지 (https://validator.tip-box.kr) ───┐ │
│ │ ┌ iframe: 귀사 브릿지 페이지 ──────────────────┐ │ │
│ │ │  [미션 참여하러 가기]  ──postMessage──▶ 1. 미션 참여 이동 │
│ │ │  (미션 완료)          ──postMessage──▶ 2. 미션 참여 완료 │
│ │ └─────────────────────────────────────────────┘ │ │
│ └──────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────┘
```

### Prerequisites

> 브릿지 페이지 연동은 **API 연동 광고주** 계정 단위로 적용됩니다. TIP-BOX 담당자가 귀사 계정에 '브릿지 페이지 사용'을 설정하면, 귀사의 모든 캠페인 랜딩 페이지가 TIP-BOX 페이지 안에 iframe 으로 표시됩니다
>
> 진행 순서
> 1. 귀사 브릿지 페이지에 아래 1·2번 코드를 적용합니다
> 2. TIP-BOX 담당자에게 적용 완료를 알리고 '브릿지 페이지 사용' 설정을 요청합니다
>
> 코드 적용 전에 설정이 켜지면 '미션 참여하러 가기' 버튼을 눌러도 이동하지 않으므로, 반드시 코드 적용 후 설정을 요청해주세요

> 귀사 브릿지 페이지는 TIP-BOX 페이지 안에 iframe 으로 표시될 수 있어야 합니다
> - `X-Frame-Options: DENY` 또는 `SAMEORIGIN` 헤더를 보내지 않아야 합니다
> - `Content-Security-Policy` 의 `frame-ancestors` 를 사용한다면 `https://validator.tip-box.kr` 를 허용해야 합니다
> - 브릿지 페이지는 `https` 로 제공되어야 합니다

---
# 1.미션 참여 이동

- 일반적으로 브릿지 페이지에서 '미션 참여하러 가기' 버튼을 클릭하면 해당 미션 참여 페이지로 이동합니다
- 그 대신 아래 코드를 추가하여 **TIP-BOX 페이지에 이동을 요청**해야 합니다

```html
<script>
// 미션 페이지로 이동하기 코드

try {
    // iframe 내부인지 확인
    const isIframe = window !== window.parent;

    if (isIframe) {
        // 전달할 데이터
        const message = {
            functionName: "api_landing_url",
            args: ["https://test.com/landing_page.html?test=true"]        // 랜딩 URL로 넣어주시면 됩니다
        };
        // 부모 페이지(TIP-BOX)로 postMessage 전송
        window.parent.postMessage(message, "https://validator.tip-box.kr");
        console.log("메시지가 부모 페이지로 전송되었습니다:", message);
    } else {
        console.log("이 페이지는 iframe 내부에 포함되어 있지 않습니다.");
    }
} catch (e) {
    console.error("iframe 여부 확인 또는 postMessage 전송 중 오류 발생:", e);
}
</script>
```

- 사용자가 '미션 참여하러 가기' 버튼을 누를 경우 위 코드가 실행되어야 합니다
- message 내용 중 args 에 랜딩 URL 을 넣어주시면 됩니다 (`https://` 로 시작하는 전체 URL)
- 위 코드는 반드시 **버튼 클릭 이벤트 핸들러 안에서 바로** 실행해주세요
  - `setTimeout`·비동기 응답 이후에 실행하면 브라우저가 사용자 클릭으로 인정하지 않아 이동이 차단될 수 있습니다
- iframe 내부일 때는 메시지 전송 후 **귀사 페이지에서 직접 이동(`location.href`, `window.open`)하지 마세요**
  - TIP-BOX 페이지와 귀사 페이지가 동시에 이동시켜 중복 이동이 발생합니다
  - iframe 이 아닐 때(`isIframe === false`)는 기존처럼 직접 이동하시면 됩니다
- 앱스토어·플레이스토어·앱 딥링크 등은 iframe 안에서 열 수 없으므로 반드시 이 메시지로 이동을 요청해야 합니다

# 2.미션 참여 완료

- 사용자가 미션을 완료하고 정상적으로 실적이 발생했을 때 아래의 코드를 실행합니다

```html
<script>
try {
    // iframe 내부인지 확인
    const isIframe = window !== window.parent;

    if (isIframe) {
        // 전달할 데이터
        const message = {
            functionName: "api_callback",
            args: ["success"]        // 정답 여부 전달. success, fail
        };
        // 부모 페이지(TIP-BOX)로 postMessage 전송
        window.parent.postMessage(message, "https://validator.tip-box.kr");
        console.log("메시지가 부모 페이지로 전송되었습니다:", message);
    } else {
        console.log("이 페이지는 iframe 내부에 포함되어 있지 않습니다.");
    }
} catch (e) {
    console.error("iframe 여부 확인 또는 postMessage 전송 중 오류 발생:", e);
}
</script>
```

- `success` 를 전달하면 TIP-BOX 페이지가 매체 앱에 미션 완료를 즉시 알립니다. `fail` 은 별도 처리하지 않습니다
- 이 메시지는 **매체 앱 화면에 완료를 알리기 위한 용도**입니다. 리워드 지급의 근거가 되는 실적은 기존과 동일하게 [Reward Campaign API guide](Reward%20Campaign%20API%20guide%20for%20advertiser.md) 의 **포스트백**으로 전송해주셔야 합니다

---
# 3.메시지 규격

| functionName | args | 실행 시점 | TIP-BOX 페이지 동작 |
|---|---|---|---|
| `api_landing_url` | `[랜딩 URL]` | '미션 참여하러 가기' 클릭 시 | 매체 규격에 맞춰 랜딩 URL 로 이동 |
| `api_callback` | `["success"]` 또는 `["fail"]` | 미션 완료(실적 발생) 시 | `success` 일 때 매체 앱에 완료 통보 |

- postMessage 의 두 번째 인자(targetOrigin)는 반드시 **`https://validator.tip-box.kr`** 로 지정해주세요
- 위 두 functionName 외의 메시지는 지원하지 않습니다

# 4.ADBC 브릿지 페이지를 이미 연동한 경우

- ADBC 브릿지 가이드(`https://sns.adbc.io`)로 이미 연동하셨다면 메시지 형식은 동일하며, **targetOrigin 만 다릅니다**
- targetOrigin 이 부모 페이지의 주소와 다르면 브라우저가 **오류 없이 메시지를 버리기 때문에** ADBC 용 코드 그대로는 TIP-BOX 에서 동작하지 않습니다
- 두 곳 모두 대응하려면 허용 주소마다 한 번씩 전송하면 됩니다 (주소가 맞지 않는 쪽은 브라우저가 무시합니다)

```html
<script>
const PARENT_ORIGINS = ["https://validator.tip-box.kr", "https://sns.adbc.io"];

function sendToParent(functionName, args) {
    if (window === window.parent) return false;   // iframe 이 아니면 전송하지 않음
    PARENT_ORIGINS.forEach(function (origin) {
        window.parent.postMessage({ functionName: functionName, args: args }, origin);
    });
    return true;
}

// 미션 참여하러 가기 버튼
document.getElementById("join-button").addEventListener("click", function () {
    const landingUrl = "https://test.com/landing_page.html?test=true";
    if (!sendToParent("api_landing_url", [landingUrl])) {
        location.href = landingUrl;   // iframe 이 아닐 때만 직접 이동
    }
});

// 미션 완료 시
sendToParent("api_callback", ["success"]);
</script>
```

# 5.자주 묻는 문제

| 증상 | 원인 | 조치 |
|---|---|---|
| 콘솔에 "메시지가 부모 페이지로 전송되었습니다" 가 찍히는데 아무 일도 일어나지 않음 | targetOrigin 이 `https://validator.tip-box.kr` 가 아님 | targetOrigin 확인 (4번 참고) |
| TIP-BOX 페이지 안에 귀사 페이지가 빈 화면으로 표시됨 | `X-Frame-Options` / `frame-ancestors` 로 iframe 표시가 차단됨 | Prerequisites 의 헤더 설정 확인 |
| 버튼을 눌러도 이동하지 않음 | 클릭 핸들러 밖(비동기 이후)에서 메시지를 보냄 | 클릭 핸들러 안에서 바로 전송 |
| 이동이 두 번 일어남 | 메시지 전송 후 귀사 페이지에서도 직접 이동 | iframe 내부일 때는 직접 이동 제거 |


## Authors

* **CHOI BAWOO** - *Integration technical support* - bw@adbc.co.kr
