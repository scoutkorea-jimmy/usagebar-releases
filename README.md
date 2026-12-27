# Quotly · 쿼틀리

**Mac 메뉴바에서 Codex와 Claude의 남은 한도, 초기화 시각, Mac의 상태를 확인하세요.**

[최신 버전 다운로드](https://github.com/scoutkorea-jimmy/usagebar-releases/releases/latest) · [설치와 연결](#설치와-연결) · [English](#english) · [업데이트 내역](https://github.com/scoutkorea-jimmy/usagebar-releases/releases)

Apple Silicon Mac · macOS 13 이상 · 한국어 및 영어

## V1.029.000 · 작업별 한도 사용량과 사용 패턴

**현황 → 작업 측정 → 시작**에서 작업 이름을 입력하세요. 종료하면 **기록 → 요약 → 작업**에 경과 시간과 한도별 소모량이 남습니다. 일시정지한 구간은 제외합니다. 같은 계정을 다른 기기에서도 사용했다면 그 사용량이 포함될 수 있습니다.

| 궁금한 점 | 확인하는 방법 |
| --- | --- |
| 언제 가장 많이 썼나요? | **기록 → 히트맵**에서 최근 7일을 3시간 단위로 살펴보세요. 칸을 누르면 해당 시간대로 이동합니다. |
| 그 시간에 어떤 한도가 줄었나요? | **비교**에서 Codex 주간, Claude 주간과 5시간 한도를 같은 시간축으로 확인하세요. 한도별 백분율은 따로 계산합니다. |
| 특정 구간만 보고 싶어요. | **추이**에서 드래그로 확대하고 두 손가락으로 좌우로 이동하세요. ⌘Z로 이전 범위에 돌아가고 더블클릭으로 전체를 봅니다. |
| 오늘 얼마나 더 쓸 수 있나요? | **예측**에서 최근 사용 강도, 초기화까지의 권장 페이스와 예상 소진 시각을 확인하세요. |
| 중간에 기록이 끊겼나요? | 하단 갱신 상태를 누르거나 **요약 → 신뢰도**에서 누락 구간을 확인하세요. 초기화 전후의 미관측분은 최소 사용량에 포함하지 않습니다. |

**더 보기 → AI 비용**에서 월별 청구액과 예산을 입력할 수 있습니다. 선택한 로컬 CLI 기록과 입력한 토큰 단가로 계산한 추정치는 청구 합계에서 제외합니다.

**설정 → 메뉴바**에서 시간당 소모율, 작업 시간, 클릭 조합과 스크롤 조작을 켤 수 있습니다. **설정 → 윈도우**에서는 작은 창 단축키 ⌃⌥⌘M을 설정할 수 있습니다.

![Quotly 현황과 누적 사용률 차트의 라이트·다크 예시](media/quotly-macos.png)

*위 이미지는 V1.028.000의 화면 예시입니다. 새 분석 화면 일부는 한국어로 표시됩니다.*

## 설치와 연결

1. [GitHub Releases](https://github.com/scoutkorea-jimmy/usagebar-releases/releases/latest)에서 **Quotly-V1.029.000.zip**을 다운로드합니다. GitHub가 자동으로 제공하는 `Source code` 파일에는 앱이 들어 있지 않습니다.
2. 압축을 풀고 **Quotly.app**을 **응용 프로그램** 폴더로 옮긴 뒤 실행합니다.
3. 화면 상단 메뉴바에서 Quotly를 누르고 **설정 → 계정**에서 사용할 서비스를 연결합니다.
4. **현황**에서 **잔여량** 또는 **사용량**을 선택합니다. 이미 설치했다면 **더 보기 → 업데이트**에서 새 버전을 확인할 수 있습니다.

> 이 버전은 로컬 임시 서명(ad hoc)을 사용합니다. Apple Developer ID 서명과 공증이 적용되지 않아 Mac의 보안 정책에 따라 실행이 제한될 수 있습니다. Intel Mac은 지원하지 않습니다.

**Claude**는 앱 안의 Claude 로그인 창에서 연결합니다. Claude 앱이나 CLI를 따로 설치할 필요가 없습니다.

**ChatGPT Codex**를 연결할 때 Quotly는 이 Mac에서 OpenAI 서명이 확인된 Codex 실행 파일을 찾습니다. 도구를 찾지 못하면 연결 화면의 설치 안내를 따르세요. 표시되는 값은 Codex 구독 한도입니다. 일반 ChatGPT 대화의 남은 메시지 수는 제공하지 않습니다.

## 내 작업에 맞게 설정하기

### 메뉴바 공간에 맞춰 표시하기

**더 보기 → 메뉴바 표시**에서 선택하세요.

| 표시 방식 | 추천 상황 |
| --- | --- |
| **AI 한도** | 서비스별 한도와 초기화까지 남은 시간을 확인할 때 |
| **간결하게** | 메뉴바 공간이 좁아 서비스명과 수치만 짧게 보고 싶을 때 |
| **시스템 포함** | AI 한도와 CPU, RAM, 네트워크, 디스크 중 선택한 항목을 함께 볼 때 |

**설정 → 메뉴바**에서 항목별 표시 여부와 글자 크기를 조정할 수 있습니다. 디스크 숫자가 사용량인지 잔여량인지는 메뉴바에 마우스를 올리거나 설정에서 확인하세요.

### 한도와 차트 읽기

- **잔여량 20%와 사용량 80%는 같은 상태입니다.** 웹과 대조할 때는 계정, 한도 종류, 초기화 시각과 마지막 갱신 시각을 함께 확인하세요.
- **Codex**는 한도가 초기화된 뒤 같은 시간이 지났을 때의 누적 사용률을 비교합니다. 지난주 기록이 없는 구간은 비워 둡니다.
- **Claude**의 5시간 한도와 주간 한도는 서로 다른 시각에 초기화됩니다. 초기화 전후의 선은 이어지지 않습니다.
- **기록**에서 추이, 소진 예상, 주간 요약을 확인할 수 있습니다. 소진 예상은 최근 사용 속도에 따른 추정치입니다. CSV에는 선택한 기록을 UTC 기준으로 저장합니다.

### Mac 상태와 저장 공간

**더 보기 → 모니터링 윈도우**를 열면 작업 중에도 별도 창에서 상태를 볼 수 있습니다. 네트워크 속도는 Mbps, 디스크 읽기·쓰기는 MB/s로 표시합니다. 메모리 사용량은 추정치이며 열 상태 경고는 macOS의 시스템 상태를 따릅니다.

저장 장치 이름 왼쪽의 **세 줄 손잡이**를 원하는 행으로 끌거나 **위·아래 화살표**를 눌러 한 칸씩 옮기세요. 현황, 모니터링 상세, 독립 창에 같은 순서가 적용됩니다. 장치 행을 오른쪽 클릭하고 **이름순으로 정렬**을 선택하면 기본 순서로 돌아갑니다.

### 화면 구성과 알림

**더 보기 → 화면 구성**에서 자주 쓰는 항목의 순서와 표시 방법을 저장하세요. **설정 → 갱신**에서는 서비스별 사용량 추적과 자동 갱신 간격을 조정할 수 있습니다.

**설정 → 알림**에서 한도 알림과 예약 요약을 설정하세요. 예약 요약은 앱이 실행 중일 때 작동합니다. **더 보기**에서 예약 요약, Codex 소식, 쿠폰 이력을 확인할 수 있습니다. 쿠폰 사용 요청은 사용자가 확인한 뒤에만 전송합니다.

수치가 갱신되지 않으면 **더 보기 → 연결 진단**에서 계정 연결을 확인하세요. **더 보기 → 서비스 상태**에서는 [OpenAI](https://status.openai.com/)와 [Claude](https://status.claude.com/)의 공식 장애 정보를 확인할 수 있습니다. 서비스 전체 상태와 내 계정의 조회 결과는 다를 수 있습니다.

## 데이터와 지원

기본적으로 **유휴 변화 기록**과 **시스템 자원 표본 저장**이 켜져 있습니다. 유휴 중 사용량이 증가하면 관련 앱·CLI 실행 여부를 이 Mac에 기록합니다. 키 입력 내용은 기록하지 않습니다. 시스템 표본은 약 30일간 보관합니다. **설정 → 알림**과 **설정 → 갱신**에서 각각 끌 수 있습니다. 새 스마트 알림은 직접 켜야 합니다.

사용 기록과 저장 장치 표시 순서는 이 Mac에 저장됩니다. Claude 로그인 세션은 WebKit이 유지하고 Codex 인증은 Codex가 관리합니다. **더 보기 → 오류 보고**에서 내용을 먼저 확인한 뒤 직접 전송할 수 있습니다. 문의할 때 비밀번호, 토큰, 계정 식별 정보는 보내지 마세요.

[문의 메일](mailto:scoutkorea@kakao.com) · [Quotly 바로가기](https://jimmypark.net/quotly) · [개발 후원](https://www.paypal.com/ncp/payment/55YEQS4N76GH6)

후원 여부와 관계없이 모든 기능을 사용할 수 있습니다.

## English

**Check your Codex and Claude quotas, reset times and Mac activity from the menu bar.** Quotly supports Apple Silicon Macs running macOS 13 or later, in Korean and English.

### V1.029.000 · Usage analytics and task tracking

Start a task in Overview. Pause it to exclude a break, then stop to save the result. Other activity on the same account can affect the totals. In History, select a three-hour cell on the seven-day heatmap to compare Codex and Claude. Drag to zoom, swipe to pan and press ⌘Z to return to the previous range. Forecasts use observed usage and reset times. Some new labels are in Korean.

Idle-change logging and local system sampling are enabled by default. Idle events can include which supported apps and CLI tools were running. Quotly does not record keystroke contents. System samples stay on this Mac for about 30 days. Turn these features off in Settings under Alerts and Refresh. Smart alerts and menu bar shortcuts are opt-in. The cost ledger separates manually entered bills from estimates based on selected CLI logs.

### Get started

1. [Download Quotly-V1.029.000.zip](https://github.com/scoutkorea-jimmy/usagebar-releases/releases/latest), unzip it and move **Quotly.app** to **Applications**. GitHub’s source archives do not contain the app.
2. Open Quotly from the menu bar and go to **Settings → Accounts**. Sign in to Claude in the app. Codex requires a supported local executable signed by OpenAI. The quota applies to Codex usage under your subscription. General ChatGPT message counts are unavailable.
3. Choose **More → Menu bar items** and select **AI limits**, **Compact** or **With system**. Go to **More → Updates** to check for a newer release.

> This build is ad hoc signed. It has no Apple Developer ID signature or notarization. Your Mac’s security policy may prevent it from opening. Intel Macs are unsupported.

### Everyday use

- **Overview** lets you switch between quota left and usage. When checking values against the web, compare the same account, quota, reset time and last refresh.
- **History** shows trends, forecasts and weekly summaries. Forecasts depend on recent activity. Exported CSV timestamps use UTC.
- In **More → Monitoring window**, monitor CPU, memory, network traffic and disk activity. Drag the handle beside a volume or use the up and down arrows. The order is shared across views and saved on this Mac. Right-click a row and choose **Sort by name** to reset it.
- Configure alerts and scheduled summaries in Settings. Keep Quotly running for scheduled summaries. More also provides service status, connection diagnostics and error reporting.

Usage history stays on this Mac. WebKit maintains your Claude session and Codex manages its own authentication. Review reports before sending them. Please leave out passwords, tokens and account identifiers.

[Contact support](mailto:scoutkorea@kakao.com) · [Optional donation](https://www.paypal.com/ncp/payment/55YEQS4N76GH6)

## 배포 및 라이선스 · Distribution and licenses

이 저장소는 앱 배포 파일, 문서와 업데이트 피드를 제공합니다. Quotly 앱 소스는 비공개입니다. 외부 구성요소의 라이선스는 해당 구성요소에만 적용됩니다.

This repository distributes binaries, documentation and the update feed. The app source is private. Third-party licenses apply to their respective components.

[외부 구성요소 고지 · Third-party notices](THIRD_PARTY_NOTICES.txt) · [동봉 글꼴 라이선스 · Bundled font license](Licenses/EliceDigitalBaeum_License.pdf)
