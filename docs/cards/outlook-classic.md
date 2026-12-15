# 클래식 Outlook에서 하는 법

**앱** 클래식 Outlook, Copilot 앱 · **이런 업무에** 인터넷에서 본 단추가 내 Outlook에 없을 때

## 상황
회사에서 쓰는 클래식 Outlook에는 인터넷이나 교육 화면에서 본 단추가 없을 수 있습니다. 같은 일을 Copilot 앱 프롬프트로 할 수 있습니다.

!!! warning "화면이 다를 수 있습니다"
    교육 화면의 Outlook과 회사에서 쓰는 Outlook은 버전이 달라 단추 이름과 메뉴 위치가 다를 수 있습니다. 단추가 안 보이면 Copilot 앱에서 프롬프트로 같은 일을 합니다.

| 하려는 일 | 클래식 Outlook |
|---|---|
| 긴 메일 요약 | 된다. 메일 위쪽의 요약 단추 |
| 답장 초안, 어조 점검 | 된다. 메일을 쓸 때 Copilot 단추 |
| 메일 번역, 회의 잡기, 회의 준비, 첨부 요약 | 아래 방법으로 |

## 메일 번역
**Copilot 앱에서** 아래 프롬프트를 넣는다

``` text
[보낸 사람]이 보낸 [제목] 메일을 한국어로 번역해 줘. 숫자, 날짜, 품번은 원문 그대로 두고, 나에게 요청한 것은 따로 정리해 줘.
```

## 메일에서 회의 잡기
**Outlook에서** 메일을 고르고 「홈」 탭의 「모임」. 메일을 열어 둔 상태면 「모임으로 회신」. 받는 사람이 참석자로 들어간다. 안건은 아래 프롬프트로 Copilot 앱에서 받아 붙여 넣는다

``` text
[보낸 사람]이 보낸 [제목] 메일을 읽고 회의 초대를 준비해 줘. 회의 제목, 안건 세 줄, 이번 회의에서 정해야 할 것. 메일에 없는 내용은 쓰지 마.
```

## 회의 준비
**Outlook에서** 단추가 없다

[다가오는 회의 준비하기](meeting-prep.md)의 프롬프트를 씁니다.

## 첨부 파일 요약
**Outlook에서** 단추가 없다

``` text
(첨부 파일을 올리고) 이 파일의 핵심을 다섯 줄로 요약하고, 내가 확인해야 할 숫자와 날짜는 표로 따로 정리해 줘.
```

!!! info "암호화된 메일"
    암호화된 메일은 「모임」으로 회신할 수 없고, 요약도 되지 않습니다.

---
참고: [Feature comparison between new Outlook and classic Outlook](https://support.microsoft.com/en-us/outlook/getstarted/feature-comparison-between-new-outlook-and-classic-outlook) · [Outlook 번역](https://support.microsoft.com/ko-kr/Outlook/translator-in-outlook-for-windows) · [메일에 모임으로 회신](https://support.microsoft.com/ko-kr/outlook/respond-to-an-email-message-with-a-meeting-request-in-outlook) (Microsoft 지원)

마지막 확인: 2026-12-15. 회사 안내(새 Outlook, 웹 Outlook 사용 불가) 반영. 클래식 Outlook 버전 2611 기준
