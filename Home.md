# 나에게로의 초대
해당 위키는 Andlife 팀에서 마주한 기술적 도전과 해결 과정을 기록한 문서 저장소입니다.
<br>
<br>

## Core Contributors

Andlife 팀은 단순히 기능을 만드는 것에 그치지 않고, **성능 최적화**와 **코드의 재사용성**, 그리고 **안정적인 배포 환경**을 구축하는 데 집중했습니다.    
각 팀원의 이름을 클릭하면 해당 담당자의 기여 상세 페이지로 이동합니다.

| 프로필 | 팀원 및 역할 | 핵심 역량 및 기술적 기여 (Impact) | 관련 기술 문서 |
| :---: | :--- | :--- | :--- |
| <img src="https://avatars.githubusercontent.com/u/92030316?v=4" width=100> | **김동경**<br>[@dongykung](https://github.com/dongykung) |• **Build**: Build Convention 작성<br> • **커스텀 에디터:** ViewSystem 기반 Text Editor 설계 및 구현<br>• **Bitmap 다운샘플링:** Bitmap 다운샘플링 및 스케일링<br>• **인증, 인가:** API JWT Token 도입 | [인코딩과 코덱](https://github.com/boostcampwm2025/and02-Nacho/wiki/%ED%95%99%EC%8A%B5-%E2%80%90-Media-%E2%80%90-%EC%9D%B8%EC%BD%94%EB%94%A9%EA%B3%BC-%EC%BD%94%EB%8D%B1)<br>[Bitmap 이미지 로드](https://github.com/boostcampwm2025/and02-Nacho/wiki/%ED%95%99%EC%8A%B5-%E2%80%90-Media-%E2%80%90-Bitmap-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%A1%9C%EB%93%9C)<br>[TextEditor](https://www.notion.so/Rich-Text-Editor-2e7507e6a51280518704ebf64a36956e?source=copy_link)<br>[Login](https://www.notion.so/VS-Android-2f5dc15c337c80c68ef3e504b51a1e53?source=copy_link) |
| <img src="https://avatars.githubusercontent.com/u/89926090?v=4" width=100> | **서정우**<br>[@seojw0124](https://github.com/seojw0124) | • **재생 최적화:** 비디오 자동 재생 성능 개선 및 대기 시간 단축<br>• **대용량 업로드:** Chunk 단위 미디어 업로드로 전송 안정성 확보<br>• **컴포넌트 설계:** 직관적인 시간 선택을 위한 커스텀 TimePicker 구현 | [미디어 업로드](https://fabulous-gum-e0f.notion.site/2e04cc359eb680c7b4efcc28bc6c7429?source=copy_link)<br>[TimePicker](https://fabulous-gum-e0f.notion.site/2d94cc359eb68013b1f0f82915c7c159?source=copy_link) |
| <img src="https://avatars.githubusercontent.com/u/216482602?v=4" width=100> | **윤미오**<br>[@ant5555](https://github.com/ant5555) | • **사용자 유입:** 딥링크 시스템 구축을 통한 앱 전환율 최적화<br>• **데이터 영속성:** Room(로컬 DB)을 활용한 오프라인 데이터 처리<br>• **백그라운드:** 안정적인 미디어 다운로드 서비스 구축 | [딥링크](https://famous-breadfruit-a8e.notion.site/2e105c55380a8063a3b1f6410e6a9106?source=copy_link)<br>[미디어 다운로드](https://famous-breadfruit-a8e.notion.site/2fa05c55380a8028bd75dd7226cc4621?source=copy_link) |
| <img src="https://avatars.githubusercontent.com/u/95002650?v=4" width=100> | **최동현**<br>[@CDHyun](https://github.com/CDHyun) | • **CI/CD:** CI/CD 파이프라인 자동화로 배포 사이클 단축<br>• **영상 재생 성능 개선:** 영상 재생 시 메모리 누수 분석 및 최적화<br>| [CI/CD](https://twisty-carbon-09a.notion.site/CI-CD-2d6e6806b6f4800b88f8fe69153885b8?pvs=73)<br>[영상 재생 성능 개선] |
| <img src="https://avatars.githubusercontent.com/u/84127399?v=4" width=100> | **홍지민**<br>[@jm3789](https://github.com/jm3789) | • **비동기 처리:** 백그라운드 기반 대용량 방명록/미디어 업로드 구현<br>• **컴포넌트 설계:** DatePicker 등 복합 제어 커스텀 위젯 개발 | [DatePicker](https://shorthaired-mailman-881.notion.site/2d7c50288afe80108b77dd281f81329f?source=copy_link)<br>[방명록 업로드](https://shorthaired-mailman-881.notion.site/2fac50288afe8011bb54dcd7796f50ba?source=copy_link) |

<br>


## Category
우측 사이드바의 카테고리를 통해 더 자세한 기술 의사결정 과정을 확인하실 수 있습니다.
* **[팀 규칙]**: 우리 팀의 협업 방식
* **[학습]**: 기술 도입 전 깊게 파고든 이론적 배경
* **[구현]**: 복잡한 비즈니스 로직을 풀어낸 설계 구조
* **[트러블 슈팅]**: 장애 발생부터 원인 분석, 해결까지의 기록
* **[기술 비교]**: 적합한 스택을 찾기 위한 기술적 검토
<br>

## 기술적 도전
### 1️⃣ 미디어 업로드 안정성 및 효율 개선
- 문제: 100MB 이상의 대용량 파일 로드 시 메모리 부족(OOM) 위험 및 네트워크 불안정 시 처음부터 재전송해야 하는 비효율 발생
- 해결:
  - Chunk 분할 전송: 파일을 10MB 단위의 청크로 분할하여 메모리 점유율 최소화
  - 부분 재전송 전략: 전송 실패 시 실패한 청크만 재시도하도록 설계하여 네트워크 복구력 강화
  - 병렬 전송: Coroutine async를 활용한 청크 병렬 전송으로 전체 업로드 시간 단축

### 2️⃣ 스크롤 시 영상 자동재생 성능 개선

**요구사항**

- 스크롤 시 가장 중앙에 있는 아이템 자동 재생 (Instagram, Facebook 스타일)
- 좌우 + 세로 스크롤 복합 구조에서 영상 자동 재생

**문제**

- 매번 ExoPlayer 생성/해제로 인한 메모리 불안정 (스크롤 왕복 3회 기준 → 할당 67, 해제 57, 잔존 10개)
- GC 부하로 인한 스크롤 버벅임 및 기기 발열, OOM 위험
- 영상 교체 시 PlayerView 재생성으로 스크롤 버벅임.
- 초기 로딩 시 네트워크 대기 시간으로 영상 재생 지연

**원인**

- ExoPlayer 인스턴스의 잦은 생성/소멸로 GC 오버헤드 발생 (톱니바퀴 패턴)
- AndroidView factory에서 매번 PlayerView 생성 → View Inflation 및 Surface 재연결 발생
- 캐시 없이 매번 네트워크에서 영상 다운로드

**해결**

- 오브젝트 풀 패턴으로 ExoPlayer 재사용 (RAM 기반 동적 풀 크기: 2~4개)
- PlayerView도 ExoPlayer와 1:1 묶어 함께 풀링 → View Inflation 제거
- 방명록 첫 페이지 영상 1MB 프리캐싱 도입
- 생명주기 연동으로 백그라운드 재생 제어

**성과**

- Java Heap 할당량 약 90% 감소 (인스턴스 67→5개, GC 57→0회)
- 영상 첫 재생 시간 80% 이상 감소 (2.1초 → 0.4초)
- 스크롤 버벅임 크게 감소, OOM 발생 케이스 감소

### View System 기반 RichTextEditor 구현
- 문제: 이미지 삽입, 텍스트 스타일링, 자유로운 드래그 선택이 가능한 에디터 요구사항 발생
- 기술적 제약:
  - Compose: AnnotatedString의 인라인 이미지 미지원 및 커서 제어의 복잡성
  - 제조사 IME 이슈: 삼성/구글 키보드별 한글 조합 시 스타일 덮어쓰기 현상 발생
- 해결: Interoperability(상호운용성) 활용
  - Compose 내에서 AndroidView를 통해 기존 View System의 EditText + Spannable 활용
  - BaseInputConnection 커스텀을 통해 제조사별 IME 동작 차이 극복 및 입력 제어 정밀화
  - 향후 개선: 보다 정밀한 스타일링 제어를 위해 WebView 기반 에디터 도입 검토 중
<br>