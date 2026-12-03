---
title: "해외 컨퍼런스 영상 리뷰"
category: "논문/컨퍼런스"
date: "2026-12-04"
tags:
  - Knights Frontier 3기
  - DEFCON Conference
thumbnail: "/assets/img/thumbnail/nyang.png"
---

## 미션 목표

DEFCONConference, blackhat 등 해외 유명한 컨퍼런스의 영상을 보고 리뷰를 작성한다.
리뷰는 자신만의 스타일을 살려 작성한다.

## 선정 영상

DEF CON은 1993년 처음 개최된 해킹 컨퍼런스로, 미국 라스베이거스에서 개최됩니다. 이번에 선정한 영상은 2024년에 개최된 DEF CON 32에서 진행된 발표입니다.

- 발표 제목 : Evading Modern Defenses When Phishing with Pixels (번역 : 픽셀을 이용한 피싱 공격 시 최신 방어책 회피하기)
- 발표자 : Melvin Langvik
- 컨퍼런스 : DEF CON 32
- 영상 링크 : [DEF CON 32 - 픽셀을 이용한 피싱 공격 시 최신 방어책 회피하기 - Melvin Langvik](https://www.youtube.com/watch?v=l89qpmb2CAQ)
- 선정 이유 : 1년 전 동아리 세미나에서 QR Code와 관련된 피싱인 큐싱에 대한 발표를 들었었습니다. 당시 보안 입문자였던 제게 QR Code로 피싱이라니! 새롭고 재밌다. 라는 인식을 심어줬어서 큐싱과 관련된 영상인 이 컨퍼런스 영상을 선정하게 되었습니다.

## 발표 내용

### QR Code

QR Code(Quick Response Code)란, 일정량의 데이터(일련의 숫자나 URL 등)를 담고 있는 바코드입니다. 보통 기기를 이용해 QR Code를 스캔하여 사이트로 이동하거나 데이터를 얻습니다.

QR Code의 핵심 요소로 다음과 같은 것들이 있습니다.

![QR Code의 핵심 요소](/assets/img/thumbnail/conference-review/image%2820261203-211502%29.png)

*QR Code의 핵심 요소*

- Finder Patterns(보라색) : QR Code의 위치와 방향을 식별하기 위한 패턴
- Alignment Markers(초록색) : QR Code의 왜곡을 보정하여 정확하게 읽을 수 있도록 해주는 패턴
- Data Modules(하늘색) : 실제 데이터를 표현하는 흑백 모듈

+ QR Code에는 오류 정정 기능이 있어서 일부 데이터가 손상되더라도 원래 데이터를 복구할 수 있다고 합니다. 또한 QR Code 버전에 따라 크기와 포함할 수 있는 데이터의 양이 다릅니다.

### 공격자가 QR Code를 사용하는 이유

![공격자가 QR Code를 사용하는 이유](/assets/img/thumbnail/conference-review/image1.png)

*공격자가 QR Code를 사용하는 이유*

QR Code를 이용한 피싱 공격을 Quishing(QR Code + Phishing, 큐싱)이라고 합니다.

해당 영상에서 공격자가 QR Code를 사용하는 이유는 다음과 같습니다.

- 생성 및 공유가 쉬움
- 일상에서 자주 사용되므로 사용자에게 신뢰감을 줄 수 있음
- 일부 이메일 필터 및 샌드박스 솔루션의 탐지를 피할 수 있음
- 업무용 PC에서 모바일 기기로 접근 환경을 전환할 수 있음

기업의 업무용 PC는 강력하게 보호되고 있지만, 직원이 사용하는 모바일 기기는 개인 소유이거나 업무용 PC와 동일한 방어 기능을 갖추고 있지 않을 수도 있습니다.

따라서 직원이 업무용 PC에서 이메일을 확인한 뒤 개인 모바일 기기로 QR Code를 스캔한다면 SOC에서 업무용 PC와 동일한 수준의 Telemetry를 얻지 못할 수 있습니다.

*SOC(Security Operations Center) : 보안 위협을 모니터링하고 탐지 및 대응하는 보안 관제 조직*

*Telemetry : 기기나 시스템에서 수집하는 활동 및 상태 등의 데이터*

*Sandbox Solution(샌드박스 솔루션) : 의심스러운 파일이나 프로그램 등을 실제 운영 환경과 격리된 환경에서 실행하여 동작을 분석하고 악성 여부를 판단하는 보안 솔루션*

결론적으로, QR Code는 사용자가 봤을 때 정상적인 정보 전달 수단처럼 보이기 쉬울 뿐 아니라, 일부 보안 솔루션의 탐지를 피하거나 사용자가 접근하는 기기를 바꿀 수 있다는 점에서 피싱 공격에 유리합니다.

### 탐지 엔지니어링 (QR Code 탐지 방식)

이메일에 포함된 QR Code를 탐지하는 방식에 대한 소개입니다.

#### Liam Jones의 탐지 방식

[https://stripeolt.com/knowledge-hub/expert-intel/qr-code-phishing-detection/](https://stripeolt.com/knowledge-hub/expert-intel/qr-code-phishing-detection/)

영상에서 발표자는 QR Code 탐지 방식의 예시로 Liam Jones가 작성한 블로그 게시글을 소개하였습니다. Liam Jones는 이메일에서 이미지 첨부 파일을 추출하는 탐지 규칙을 만들고 추출한 이미지를 분석하여 QR Code를 찾는 과정을 자동화하였습니다.

Liam Jones가 소개하는 QR Code 탐지 과정은 다음과 같습니다.

1. 이메일에서 이미지 첨부 파일 추출
2. 추출한 모든 이미지에 대해 QR Code 파싱 시도
3. QR Code가 존재한다면 내부에 담긴 데이터 확인

즉, 이메일에 포함된 첨부 파일(이미지)들을 하나씩 검사하여 QR Code를 찾는 방식입니다.

※ 단, png, jpeg, svg 외에도 다양한 이미지 확장자가 존재하므로 Liam Jones의 탐지 규칙에서 고려하는 이미지 확장자가 제한적이라고 합니다.

#### Microsoft Sentinel

또한 발표자는 내부 동작 방식을 알 수 없는 블랙박스 솔루션의 예시로 Microsoft Sentinel을 소개하였습니다.

발표에서 소개한 Microsoft 보안 솔루션의 기능은 다음과 같습니다.

- 조직에서 송수신되는 이메일 모니터링
- QR Code에 포함된 URL 확인
- 추출한 URL의 출처가 QR Code임을 표시
- 해당 URL에 자동으로 접근하여 악성 여부 판단 시도

즉, QR Code에서 URL을 추출하고 분석하는 기능이 이미 보안 솔루션에 탑재되어 있다는 것을 알 수 있습니다.

※ 발표에서는 Microsoft Sentinel이라는 명칭을 사용하였으나, Microsoft Sentinel에 대해 검색해보니 Microsoft 공식 자료에서는 QR Code 피싱 탐지 및 URL 분석 기능을 Microsoft Defender for Office 365의 기능으로 설명하고 있습니다.

### CSS 기반 QR Code

앞에서 발표자가 소개했던 Liam Jones의 방식은 이메일에 이미지가 존재하는 것을 기본 전제로 합니다.

이미지가 없을 때 QR Code를 표현하는 방법 중에 ASCII Art가 있다고 합니다. 말 그대로 ASCII Art는 ASCII 문자를 이용해 QR Code의 형태를 표현하는 방식입니다.

해당 발표에선 ASCII Art가 이미 널리 알려진 방식이므로 다른 방법을 찾아보았고, CSS를 이용해 QR Code를 표현한 CodePen 예제를 발견하였다고 합니다.

![CSS 기반 QR Code 예제](/assets/img/thumbnail/conference-review/image2.png)

*CSS 기반 QR Code 예제*

위 사진은 CSS의 box-shadow 속성을 이용해 QR Code의 흑백 모듈을 시각적으로 표현한 것입니다.

*box-shadow : HTML 요소에 그림자 효과를 적용할 수 있는 CSS 속성*

발표자는 해당 예제를 참고하여 Python으로 CSS 기반 QR Code를 생성하였습니다.

이렇게 표현한 QR Code는 실제 이미지 파일이 존재하지 않음에도 화면엔 QR Code 형태로 나타나며, 기기로 QR Code를 스캔하는 것 또한 가능했다고 합니다.

앞서 소개한 Liam Jones의 탐지 방식과 같이 이미지 데이터를 대상으로 하는 기본적인 탐지 방식에서는 분석할 이미지가 없으므로 QR Code가 탐지되지 않을 수 있는 것입니다.

![이메일 클라이언트에 표시된 CSS 기반 QR Code](/assets/img/thumbnail/conference-review/image3png.png)

*이메일 클라이언트에 표시된 CSS 기반 QR Code*

하지만 이메일 클라이언트에 따라 해당 CSS가 정상적으로 렌더링되지 않는 문제가 있었다고 합니다.

발표에서 보여준 이메일 클라이언트별 렌더링 결과는 다음과 같습니다.

| 이메일 클라이언트 | 렌더링 여부 |
| --- | --- |
| Thunderbird | O |
| Apple Mail | O |
| Outlook 웹 버전 | O |
| Outlook 데스크톱 버전 | X |

Outlook 데스크톱 클라이언트는 사용할 수 있는 HTML 태그와 CSS가 제한적이어서 해당 CSS 기반 QR Code가 정상적으로 표시되지 않았습니다.

![Outlook 데스크톱 클라이언트에 렌더링 되지 않은 CSS 기반 QR Code](/assets/img/thumbnail/conference-review/image4.png)

*Outlook 데스크톱 클라이언트에 렌더링 되지 않은 CSS 기반 QR Code*

발표자는 대규모 조직을 대상으로 작업했던 경험상 Outlook 데스크톱 클라이언트를 사용하는 경우가 많았기 때문에 QR Code를 표시하기 위해 다른 방식을 찾아보았다고 합니다.

### HTML Table 기반 QR Code

이메일 클라이언트에 따라 렌더링 되지 않는 문제를 해결하기 위해 발표자는 Outlook 데스크톱 버전 클라이언트에서도 지원하는 HTML Table을 이용하였습니다

*HTML Table : HTML에서 행과 열로 이루어진 표를 표현하기 위해 사용하는 요소*

![HTML Table이란](/assets/img/thumbnail/conference-review/image5.png)

*HTML Table이란*

HTML Table의 각 셀을 하나의 픽셀처럼 이용하여 QR Code의 형태를 표현한 것입니다.

CSS 기반 QR Code와 마찬가지로 실제 이미지 파일이 존재하지 않지만, 화면에는 QR Code의 형태로 나타납니다.

![HTML Table 기반 QR Code가 Outlook 데스크톱 클라이언트에서도 정상 표시](/assets/img/thumbnail/conference-review/image6.png)

*HTML Table 기반 QR Code가 Outlook 데스크톱 클라이언트에서도 정상 표시*

그리고 CSS 기반 QR Code와 달리 발표 당시 테스트한 Outlook 데스크톱 클라이언트에서도 정상적으로 표시되었다고 합니다.

### 탐지 테스트

발표자는 실제로 HTML Table로 표현한 QR Code가 이미지 기반 QR Code를 탐지하는 보안 솔루션에 걸리는지 테스트 해봤다고 합니다.

먼저 두 개의 계정을 설정하고 Microsoft Sentinel을 설정한 다음, 수신되는 이메일을 모니터링하는 환경을 구성하고, 그 후 일반적인 이미지 기반 QR Code와 HTML Table 기반 QR Code의 탐지 결과를 비교하였습니다.

#### 이미지 기반 QR Code

![이미지 기반 QR Code 탐지 테스트](/assets/img/thumbnail/conference-review/image7.png)

*이미지 기반 QR Code 탐지 테스트*

base64로 인코딩된 QR Code 이미지가 포함된 이메일을 전송하였습니다. 결과는 보안 솔루션에서 해당 QR Code를 탐지하였으며, 내부에 담긴 URL도 확인 가능했다고 합니다.

#### HTML Table 기반 QR Code

![HTML Table 기반 QR Code 탐지 테스트](/assets/img/thumbnail/conference-review/image8.png)

*HTML Table 기반 QR Code 탐지 테스트*

HTML Table 기반 QR Code가 포함된 이메일을 전송하였을 땐 보안 솔루션에서 해당 Table을 이미지나 QR Code로 탐지하지 못하였으며, 내부에 담긴 URL도 추출되지 않았다고 합니다.

이미지 기반 QR Code와 HTML Table 기반 QR Code에 대한 탐지 테스트 결과를 표로 정리하면 다음과 같습니다.

| 구분 | 이미지 기반 QR Code | HTML Table 기반 QR Code |
| --- | --- | --- |
| 이미지 데이터 존재 여부 | O | X |
| 모바일 기기로 스캔 가능 여부 | O | O |
| QR Code 탐지 여부 | O | X |
| 내부 URL 추출 여부 | O | X |

화면상에서 사용자가 판단하기에 이미지 기반 QR Code이든 HTML Table 기반 QR Code이든 전부 같아보이지만, 두 방식은 실제 데이터를 구성하는 방식이 다르고, 이에 따라 QR Code 탐지 결과도 달라짐을 알 수 있습니다.

※ 이 결과는 2024년 발표 당시 실험 환경에서 확인한 결과이므로, 지금 같은 환경에서 진행했을 때 같은 결과가 나올지는 모르겠습니다…

### 이메일 내용 난독화

발표자는 HTML Table로 QR Code를 표현할 수 있다면 이메일의 내용 자체도 HTML Table로 표현할 수 있지 않을까 생각하였다고 합니다.

![이메일 내용 난독화 관련 핵심 아이디어](/assets/img/thumbnail/conference-review/image9.png)

*이메일 내용 난독화 관련 핵심 아이디어*

AI를 이용해 이메일의 문맥을 파악하는 보안 솔루션들이 있다고 합니다. 이런 보안 솔루션은 이메일의 위험도에 따라 이메일을 사용자에게 전달하거나 샌드박스에서 분석하는 등의 작업을 수행한다고 합니다.

발표자는 이메일에 포함된 특정 키워드를 난독화하면 AI가 이메일의 문맥을 파악하기 어려워할 거라고 생각해 **이메일 내 일부 텍스트를 HTML Table로 표현하는 방식**을 제시했습니다. HTML Table로 표현된 텍스트는 사용자에게 일반적인 텍스트처럼 보이지만, 실제로는 문자열이 아니기 때문에 해당 텍스트를 일반적인 텍스트처럼 선택할 수 없다고 합니다. (실제 AI 기반 보안 솔루션을 대상으로 난독화된 이메일의 탐지 여부를 테스트한 결과는 딱히 언급하지 않았음.)

### **Crucible**

앞에서 발표자가 설명한 기능들을 구현한 Crucible이라는 도구를 소개하였습니다.

Crucible의 주요 기능은 다음과 같습니다.

- CSS 기반 QR Code 생성
- HTML Table 기반 QR Code 생성
- 이메일 내 특정 키워드 난독화
- EML 형식으로 결과물 생성

*EML : 이메일 메시지를 저장하는 파일 형식*

발표자는 해당 도구로 이메일 내용을 난독화하는 시연을 진행하였으나 오류가 발생해(ㅠ.ㅠ) 미리 준비한 결과를 보여주었습니다.

![Crucible을 이용한 이메일 내 특정 키워드 난독화 과정](/assets/img/thumbnail/conference-review/image10.png)

*Crucible을 이용한 이메일 내 특정 키워드 난독화 과정*

Crucible을 이용하여 이메일 내 특정 키워드를 난독화하는 과정입니다. 실행 결과를 보면 4종류의 키워드를 대상으로 총 9개의 텍스트가 HTML Table을 이용한 표현으로 대체되었습니다.

![HTML Table로 표현된 QR Code 및 텍스트 (빨간색 테두리로 표시된 영역)](/assets/img/thumbnail/conference-review/image11.png)

*HTML Table로 표현된 QR Code 및 텍스트 (빨간색 테두리로 표시된 영역)*

오른쪽 이미지에서 빨간색 테두리로 표시된 부분은 HTML Table로 표현된 영역입니다. 왼쪽 이미지처럼 사용자에게는 일반적인 텍스트와 QR Code로 보이지만, 실제로는 HTML Table로 구성되어 있습니다!!

## 느낀 점

QR Code를 이미지가 아닌 CSS나 HTML Table로 표현한다는 아이디어가 흥미로웠습니다. 생각해 보면 QR Code의 형태만 화면에 제대로 표현된다면 굳이 이미지 파일일 필요는 없을 거 같았습니다. 이런 생각을 어떻게 하는지 신기합니다.

사용자에게 동일한 QR Code로 보이더라도 데이터를 표현하는 방식에 따라 보안 솔루션의 탐지 결과가 달라지는 것을 확인할 수 있었습니다.

보안 솔루션이 무엇을 탐지할 수 있는지 알아보는 것도 중요하지만, 어떤 데이터를 대상으로 분석하는지 알아보는 것도 중요할 것 같습니다.

## 참고 자료

- [DEF CON 32 - 픽셀을 이용한 피싱 공격 시 최신 방어책 회피하기 - Melvin Langvik](https://www.youtube.com/watch?v=l89qpmb2CAQ)
- [Detecting QR Code Phishing Attacks • Stripe OLT](https://stripeolt.com/knowledge-hub/expert-intel/qr-code-phishing-detection/)
- [Microsoft - What is Microsoft Sentinel SIEM?](https://learn.microsoft.com/en-us/azure/sentinel/overview)
- [Microsoft - How Microsoft Defender for Office 365 innovated to address QR code phishing attacks](https://www.microsoft.com/en-us/security/blog/2024/11/04/how-microsoft-defender-for-office-365-innovated-to-address-qr-code-phishing-attacks/)
