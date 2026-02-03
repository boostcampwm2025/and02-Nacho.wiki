# AndLife - 나에게로의 초대

## 프로젝트 주제: 특별한 순간 기록 및 공유 앱
- 초대, 참여, 기록, 감사까지를 하나의 흐름으로 연결하는 서비스

---

## 프로젝트 배경 및 목적
### 배경
- 모임이나 이벤트 이후의 사진, 영상, 메시지는 여러 곳에 흩어져 관리되기 어렵다.
- 참여 경험은 남지만, 하나의 이야기로 정리된 기록은 쉽게 남지 않는다.
- 이에 이벤트 전 과정을 하나의 흐름으로 담을 수 있는 구조를 만들고자 본 서비스를 기획한다.

### 목적
**초대, 참여, 기록, 감사까지를 하나의 흐름으로 연결하는 서비스**

- 본 서비스의 목표는 이벤트 단위로 초대, 참여, 기록, 감사의 과정을 통합 관리하는 데 있다.
- 사용자는 하나의 공간에서 모임을 생성하고 추억을 공유할 수 있다.
- 이를 통해 일회성 모임이 아닌, 기록으로 남는 경험을 제공하고자 한다.

## 타겟 유저 정의 및 테스트 계획
### 핵심 타겟 유저
타겟 유저 | 핵심 니즈 | 전략적 접근법
-- | -- | --
아카이빙을 원하는 사용자 | 특별한 추억 소장 | 이벤트 정보 저장, 참가자들이 남긴 방명록 소장 |
파티/모임 주최자 | 지인들에게 행사 정보 공유, 초대 카드 전달 | SNS 공유 기능, 초대 카드 커스텀 에디터 제공 |
진심을 전하고 싶은 사용자 | 단순 텍스트보다 목소리나 영상으로 마음을 전달 | 음성, 사진, 영상 업로드 기능 제공
디자인 툴이 어려운 사용자 | 감사 카드를 꾸미고 싶지만 전문 툴을 다루기 어려움 | 모바일 환경에서 사용 가능한 감사 카드 커스텀 에디터 제공

### 테스트 계획
- 테스터 모집
    - 부스트캠프 커뮤니티 (동료 캠퍼 대상)
    - 지인 및 SNS를 통한 오픈 테스터 모집
- 테스트 진행
    - 1~2월에 다가오는 신년회, 설날, 가족행사 등에 직접 사용해 볼 수 있도록 MVP(핵심 기능) 개발 후 테스터에게 APK 전달
- 테스트 항목
    - 커스텀 에디터 : 사용자가 원하는 대로 이미지, 텍스트 배치가 자유로운지 (사용성 평가)
    - 미디어 업로드 : 음성 및 영상 방명록이 끊김 없이 업로드되고 재생되는지
    - 초대 및 공유 : 딥링크를 통해 앱 미설치자/설치자에게 적절한 대응이 되는지
    - 아카이빙 : 사용자가 작성한 데이터가 문제없이 보존 되는지

---

## 서비스 흐름
### 유저 플로우
<p align="left">
  <img src="https://github.com/user-attachments/assets/b998a472-a4d9-46d5-804a-95785d8ed318" width="860" />
</p>

### 기능 명세
<img width="838" height="920" alt="image" src="https://github.com/user-attachments/assets/f6044e3f-7174-467f-8227-08eabde892dc" />

### 각 기능의 목적과 도입 이유
- **다가오는 초대**
    - 다가오는(오늘~30일) 초대받은 이벤트의 리스트 정보를 홈에서 빠르게 확인
    - 초대장 탭에서도 확인할 수 있지만, 홈 탭에서 기간이 얼마 남지 않은 초대를 빠르게 확인할 수 있게 하여 편의성 제공
- **홈 화면**
    - 내가 속한 초대들에서 올라오는 방명록 게시물들을 리스트로 확인 가능
    - 초대 상세에 들어가지 않고 화면에서 내가 속한 초대의 방명록 리스트들을 확인할 수 있음
- **초대 생성**
    - 중요한 순간을 초대하고 같이 즐기기 위해 초대장을 생성
    - 초대 상세 정보, 사진 등 여러 정보를 입력하여, 초대받은 사람들에게 정보를 제공하고 방명록 작성 기능을 제공하여 순간을 공유하고 아카이빙 할 수 있음
- **딥링크를 이용한 초대장 기능**
    - 초대 생성자는 공유 버튼을 통해, 초대할 수 있는 링크를 외부 앱으로 간편하게 공유할 수 있음.
    - 초대받는 유저는 딥링크를 눌러 간편하게 초대받을 수 있음.
- **방명록 - 사진, 영상, 오디오 업로드**
    - 순간을 공유하기 위해 방명록에 사진, 영상, 오디오의 미디어 파일을 업로드할 수 있음
    - 해당 미디어 파일들을 초대에 속한 다른 유저들이 확인 가능하며 소중한 순간을 같이 즐기며 아카이빙
- **모아보기**
    - 방명록 전체 리스트들의 내용을 Grid 형태로 한눈에 확인 가능하며 해당 그리드 아이템 클릭 시 인스타 처럼 스토리를 넘기는 형식으로 컨텐츠 소비 가능
- **초대카드 / 감사카드**
    - 초대, 참여, 기록, 감사까지를 하나의 흐름으로 연결하는 기능으로 초대할 때 유저에게 보여질 초대 카드와 행사 마무리 후 감사의 인사를 전달하는 감사카드를 전달할 수 있는 기능을 제공

---

## 기술적 완성도의 기준
### UI/UX
- 일관성: 어디를 눌러도 같은 규칙으로 동작하도록 함
- 명확한 네비게이션: 사용자가 현재 위치를 쉽게 파악하고 원하는 기능에 빠르게 접근 가능하도록 함
- 상태 표현: 로딩 및 영상 업로드에 대한 표시
- Configuration Change 에 대한 대응

### 미디어 업로드
- 이미지 압축 통해 불필요한 용량 낭비 최소화
- 대용량 파일도 안정적으로 업로드, 네트워크가 불안정할 때에도 손실확률 최소화
- 업로드 실패 시 재시도/복구 가능 여부를 판단
- 앱 백그라운드 전환 시에도 업로드가 중단되지 않도록 처리

### 영상 재생
- 싱크 지연 방지: 리스트 스크롤 등으로 인한 버벅임 최소화
- 화면 이동, 백그라운드 전환 시 재생 상태 제어

---

## 화면 디자인
### 홈/설정
<table>
  <tr>
    <td valign="top" style="width: 1%;">
      <img src="https://github.com/user-attachments/assets/c11a0202-b0bd-4973-a83e-9fefc5310551" width="140" />
    </td>
    <td valign="top" style="width: 1%;">
      <img src="https://github.com/user-attachments/assets/fec48b2e-b729-4383-aacb-f95bd2e160ce" width="140" />
    </td>
  </tr>
</table>

### 초대장 리스트 / 상세 / 방명록 / 모아보기 / 스토리
<table>
  <tr>
    <td valign="top" width="140">
      <img src="https://github.com/user-attachments/assets/3048ae6e-cdd9-4211-9ea7-a59660b85432" width="140" />
    </td>
    <td valign="top" width="140">
      <img src="https://github.com/user-attachments/assets/f94d5937-caa6-4d28-b760-bfb0f9e437bf" width="140" />
    </td>
    <td valign="top" width="140">
      <img src="https://github.com/user-attachments/assets/1d4d0b78-508d-41a8-8d34-77175c58eb31" width="140" />
    </td>
    <td valign="top" width="140">
      <img src="https://github.com/user-attachments/assets/fa264123-4d0b-47b2-a80b-3e2b38de488c" width="140" />
    </td>
    <td valign="top" width="140">
      <img src="https://github.com/user-attachments/assets/bf9548cb-aa76-4858-bf81-01c09e0f681d" width="140" />
    </td>
  </tr>
</table>

### 나의 초대 리스트 / 상세 / 방명록 / 모아보기
<table>
  <tr>
    <td valign="top" width="140">
      <img src="https://github.com/user-attachments/assets/efe17589-e868-4975-a3f7-95ee1c5b651d" width="140" />
    </td>
    <td valign="top" width="140">
      <img src="https://github.com/user-attachments/assets/266b6ee5-ac67-4941-ae04-d324f0af0ba7" width="140" />
    </td>
    <td valign="top" width="140">
      <img src="https://github.com/user-attachments/assets/0c7ab6cb-eb18-4e02-b0c2-f210c701631f" width="140" />
    </td>
    <td valign="top" width="140">
      <img src="https://github.com/user-attachments/assets/0ba31f5a-4b85-4a71-8d7f-c1b497ebd52d" width="140" />
    </td>
  </tr>
</table>

### 나의 초대 생성 및 수정 / 미리보기
<table>
  <tr>
    <td valign="top" width="140">
      <img src="https://github.com/user-attachments/assets/8124b547-d8b9-48a9-9a4f-5a8c879b908d" width="140" />
    </td>
    <td valign="top" width="140">
      <img src="https://github.com/user-attachments/assets/2306c111-5634-464b-b04c-2112aaf91535" width="140" />
    </td>
    <td valign="top" width="140">
      <img src="https://github.com/user-attachments/assets/b112f0bf-9414-41fe-be6c-3fb28a1629d8" width="140" />
    </td>
    <td valign="top" width="140">
      <img src="https://github.com/user-attachments/assets/8ed894fe-ceae-4bfc-9d7e-d5e68f68127e" width="140" />
    </td>
  </tr>
  <tr>
    <td colspan="4" valign="top">
      <img src="https://github.com/user-attachments/assets/41c9b5d1-d93c-4ab4-ace2-ab73b967ed99" width="100%" />
    </td>
  </tr>
</table>

### 초대카드 및 감사카드 편집
<table>
  <tr>
    <td valign="top" style="padding: 0 6px;">
      <img src="https://github.com/user-attachments/assets/a3dd2bd1-006d-44e7-9654-6a9d2ba9328d" width="180" />
    </td>
    <td valign="top" style="padding: 0 6px;">
      <img src="https://github.com/user-attachments/assets/b5e7568b-9a37-478f-af2a-4999fc5e6aa8" width="180" />
    </td>
  </tr>
</table>


---

## 개발 일정
### Gannt chart
<p align="left">
  <img src="https://github.com/user-attachments/assets/7c7ce96d-3e97-4de2-b8ed-84c1a44b6b9b" width="860" />
</p>

### 확장 계획
- **미디어**
    - 이미지 업로드 시 사용자 크롭 기능
    - PIP 모드 지원
    - 영상 커서 위치에 따라 작은 화면으로 미리 보기 기능
    - 영상 롱 클릭시 2배속 재생, 더블 탭시 10초 이동 기능
    - 영상 품질(해상도) 설정 기능
- **방명록**
    - 채팅화(슬랙 같은 느낌)
    - 주최자만 보기(비공개) 옵션
    - 사진/동영상 바로 촬영해서 등록 가능, 음성 바로 녹음해서 등록 가능
    - 영상, 이미지들의 비율에 따라 최적화된 비율로 사용자에게 보여주기(인스타는 그냥 크롭되어 올라가지만 우리 앱은 추억이 중요하여 원본의 중요성이 올라간다고 생각)
- **초대장 앱 푸시 알림 전송**
    - 이벤트 시간 안내
    - 주최자 감사카드 생성
    - 클릭 시 해당 초대장으로 이동
- **초대 카드**
    - 초대카드 에디터 웹뷰화
        - Richi Text Editor (Android Navite) → HTML JS Editor
    - 실제 초대장 처럼 이미지 위에 텍스트 박스, 이미지 위에 이미지 등 좌표계 기반 초대카드 기능(디자인 자유도, 이미지로 저장까지)
    - 글머리, 들여쓰기, 폰트, 색상 팔레트 등 고도화
- **초대장 공유**
    - 카카오톡 공유하기 외에 링크 복사 공유 시 웹페이지 랜딩
- **홈 화면**
    - 확인하지 못 한 감사카드를 LazyRow로 보여주는 감사카드 섹션
    - 방명록 리스트 중간중간 “예전에 내가 올렸던 영상들, 잊고 있던 오래된 추억 기록들”같은 섹션들 LazyRow로 추가하여 해당 영상들도 자동재생에 추가
    - 위의 섹션 위치를 자유롭게 할 수 있도록 설계
- **초대장 카테고리 그룹 기능**
- **방명록, 홈 화면 영상/이미지 클릭 시 상세 화면 이동 → 영상의 경우는 이어보기**

---
## 팀 및 개인 성장 목표
### 팀 성장 목표
- 기술 스택
    - 로컬 DB 활용(비회원 지원)
    - 메모리 관리(동영상 업로드)
    - ExoPlayer 커스텀
- 협업
    - 기술 세미나를 통한 새로운 지식 공유와 기술 문서화 격주 진행
        - 팀원 간 동일한 기술 이해도 유지
        - 학습된 기술 정보를 팀 Wiki에 문서화
    - 앱 배포하기
        - 실제 사용자 데이터를 기반으로 한 지표 남기기
    - 코드 리뷰 시스템을 통한 코드 품질 유지 및 팀 내 일관된 컨벤션 확립
        - 팀원 모두가 Approve해야 merge 가능
        - ktlint 적용
    - 서버도 직접 구현을 통해 미디어 관리 능력 향상
### 개인 성장 목표
- 김동경
    - Rich Text Editor 구현: 이미지 삽입 및 글자 취급, undo / redo 가능한 설계
    - 이미지 처리: Bitmap 다운샘플링, 이미지 리사이징
    - 동영상 제어: Exoplayer 영상 제어, Exoplayer 커스텀
- 서정우
    - 영상 자동 재생 최적화
    - 프로파일러 도구 사용해보기
    - 메모리 관리 능력 기르기
- 윤미오
    - 지연된 딥링크 및 일반 딥링크 수집 최적화
    - 미디어 다운로드 백그라운드 및 포그라운드 서비스
    - 앱 퍼포먼스 분석 및 OOM 개선
- 최동현
    - 화면 크기에 따른 반응형 UI 구현
    - 불필요한 Recomposition 줄이는 능력 키우기 - Stability 관리
    - ExoPlayer - 객체, 메모리 관리
- 홍지민
    - 커스텀 컴포넌트 구현 및 리컴포지션 최적화하기
    - 미디어 파일의 메타데이터 통해 duration과 썸네일 가져오기
    - Profiler로 앱 성능 측정
