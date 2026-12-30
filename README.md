![Wonjae Choi · Mobile Developer](https://capsule-render.vercel.app/api?type=rounded&theme=tokyonight&height=175&text=Wonjae%20Choi&fontSize=54&fontAlignY=41&desc=Mobile%20Developer&descSize=21&descAlignY=73)

## 🛠️ Technologies & Tools

![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=101820)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)

![Android Studio](https://img.shields.io/badge/Android%20Studio-213547?style=for-the-badge&logo=androidstudio&logoColor=3DDC84)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-242424?style=for-the-badge&logo=figma&logoColor=white)

## 💼 Experience

**한성대학교 컴퓨터공학부** · 졸업 예정  
모바일소프트웨어트랙 · 웹공학트랙

**[LG CNS 학습 기록 ↗](https://github.com/chldnjswo/LG_CNS)**  
교육 과정에서 진행한 실습과 프로젝트를 주제별로 정리합니다.

**경상국립대학교 GNU-SDGs/ESG 공모전** · 🏆 우수상　<sub>2026.08 – 2026.10</sub>  
[SeniorON](https://github.com/SeniorON/SeniorON_AOS) · Android 앱 개발

**미래내일 일경험 사업** · 프로젝트형　<sub>2026.06 – 2026.08</sub>  
[ERSync](https://github.com/Hansung-ERsync/ersync-front-app) · 구급대원용 Flutter 앱 개발

**[UMC 11th ↗](https://github.com/HSU-Makeus-Challenge-11th/Mobile)** · Mobile Challenger　<sub>2026.09 – 현재</sub>  
**[UMC 10th ↗](https://github.com/HSU-Makeus-Challenge-10th/Android)** · Android Challenger　<sub>2026.03 – 2026.08</sub>

## 📱 Projects

### <a href="https://github.com/SeniorON/SeniorON_AOS"><img src="https://avatars.githubusercontent.com/u/296907545?s=96&amp;v=4" width="28" height="28" align="absmiddle" alt="SeniorON"></a>&nbsp; [SeniorON](https://github.com/SeniorON/SeniorON_AOS)　<sub>Android · Jetpack Compose</sub>

부모님과 자녀가 건강 일정과 가족 사진을 공유하는 Android 앱입니다.  
보호자 모드의 **화면 탭과 가족 탭**을 구현하고, **설정 탭**의 프로필과 기기 관리 기능을 개선했습니다.

<details>
<summary>구현 내용</summary>

#### 화면 탭 · 부모님 홈 화면 편집

- **계정 전환** · 하단 선택창에서 부모님 계정을 바꾸면 해당 계정의 기기 상태, 날씨, 홈 화면 구성을 불러옵니다.
- **버튼 편집** · 홈 화면에 버튼을 추가하고, 버튼을 길게 눌러 원하는 위치로 끌어 순서를 바꿀 수 있게 했습니다.
- **미리보기** · 부모님 앱의 홈 화면과 같은 Compose 컴포넌트를 사용해 버튼 배치와 글자 크기를 미리 확인할 수 있도록 했습니다.
- **오프라인 대응** · 등록한 기기가 오프라인이어도 편집과 미리보기를 허용하고, 변경 사항이 늦게 반영될 수 있음을 안내합니다.

#### 가족 탭 · 구성원 관리와 사진 공유

- **초대와 권한** · 가족 공유 코드로 보호자를 초대하고 관계를 입력하는 화면을 만들었습니다. 부모님 계정의 연결과 해제는 주 담당자만 할 수 있습니다.
- **계정별 데이터 분리** · 부모님 계정을 전환한 뒤 이전 요청의 응답이 늦게 도착해도 현재 가족 목록과 사진이 바뀌지 않도록 처리했습니다.
- **사진 공유** · 공유할 가족 그룹을 여러 개 선택할 수 있게 하고, 사진 상세 화면에서 원본 비율을 유지한 채 옆으로 넘겨 볼 수 있도록 했습니다.
- **사진 캐시** · 목록을 페이지 단위로 불러오고 만료된 S3 이미지 주소를 갱신합니다. 새로고침에 실패해도 기존 사진을 유지합니다.
- **신고와 숨김** · 신고 대상에 따라 사진 한 장 또는 게시자의 모든 사진을 숨기고, 이전 조회 결과가 다시 도착해도 노출되지 않도록 했습니다.

#### 설정 탭 · 계정과 연결 기기 관리

- **프로필** · 계정 정보와 프로필 이미지 API를 연동하고, 사진을 직접 등록하거나 기본 이미지로 되돌리는 기능을 구현했습니다.
- **기기 관리** · 연결 기기 조회·새로고침·연결 해제를 구현했습니다. 등록된 기기가 없을 때만 설치 가이드를 열고, 오프라인 기기는 목록에 유지합니다.

</details>

### <a href="https://github.com/Hansung-ERsync/ersync-front-app"><img src="https://avatars.githubusercontent.com/u/301717817?s=96&amp;v=4" width="28" height="28" align="absmiddle" alt="ERSync"></a>&nbsp; [ERSync](https://github.com/Hansung-ERsync/ersync-front-app)　<sub>Flutter · Riverpod</sub>

구급대원이 환자 정보를 전송하고 병원의 수용 여부를 확인하는 Flutter 앱입니다.  
**환자 평가부터 병원 탐색, 이송 복구까지** 구급대원용 화면과 API 연동을 담당했습니다.

<details>
<summary>구현 내용</summary>

#### 환자 평가와 병원 탐색

- **환자 정보 입력** · 서버 응답이나 GPS 위치를 기다리지 않고 입력 화면을 먼저 열었습니다. 이송 요청 직전에 마지막 입력값을 저장하고 같은 내용으로 전송합니다.
- **병원 응답 갱신** · 서버에서 변경 신호(SSE)를 받으면 REST API로 최신 상태를 조회해 응답 대기, 거절, 수락 철회를 구분합니다.
- **긴급 고지** · 현재 목적지로 선택한 병원이 수락을 철회한 경우에만 병원 이름과 함께 긴급 안내를 표시합니다.

#### 이송 복구와 중복 요청 방지

- **이송 화면 복구** · 앱을 다시 열면 진행 중인 이송 목록과 상세 정보, 병원 탐색 결과, 위치 정보를 조합해 이송 화면을 복원합니다.
- **재시도 처리** · 응답이 유실되면 최초 요청 데이터와 멱등성 키를 그대로 사용합니다. 새 목적지를 선택한 경우에는 새 키를 발급합니다.
- **회귀 테스트** · 응답 유실 후 재시도, 이송 화면 복구, 이전 기록이 최신 환자 상태를 덮어쓰지 않는 동작을 검증하는 테스트를 작성했습니다.

#### 인증과 프로필

- **로그인 유지** · 여러 요청에서 동시에 인증 토큰이 만료돼도 한 번만 갱신하고 대기 중인 요청을 재시도합니다.
- **프로필 수정** · 이름과 회신 연락처의 입력 형식을 검사하고, 저장 후 서버가 반환한 정보를 홈 화면에 반영합니다.

</details>

### <a href="https://github.com/hsu-today-bread/todaybread-front"><img src="https://avatars.githubusercontent.com/u/264367529?s=96&amp;v=4" width="28" height="28" align="absmiddle" alt="오늘의 빵"></a>&nbsp; [오늘의 빵](https://github.com/hsu-today-bread/todaybread-front)　<sub>Flutter · Provider</sub>

동네 빵집의 상품을 주문하고 매장에서 픽업하는 Flutter 앱입니다.  
**고객의 주문·결제·리뷰**와 **사장님의 매장·상품 관리** 화면을 개발했습니다.

<details>
<summary>구현 내용</summary>

#### 고객 · 매장 탐색과 주문

- **회원 정보** · 회원가입과 로그인 API를 연동했습니다. 프로필을 수정하면 서버가 반환한 최신 정보를 로컬 저장소에 반영합니다.
- **상품 탐색** · 홈 화면에서 실제 매장에 등록된 상품을 불러오고, 매장 상세 화면과 단골 매장 목록을 구현했습니다.
- **장바구니** · 주문할 상품과 총 결제 금액을 확인한 뒤 결제 수단을 선택하는 화면을 구현했습니다.
- **결제 승인** · 앱 주문 번호와 토스페이먼츠 주문 번호를 구분하고, 재시도에는 동일한 멱등성 키를 사용합니다.
- **리뷰** · 픽업한 상품과 수량을 보며 리뷰를 작성하도록 화면을 구성하고, 매장별 리뷰 목록을 API와 연동했습니다.

#### 사장님 · 매장 운영

- **매장 등록** · 매장을 등록한 뒤 사장님 화면으로 전환하도록 하고, 영업시간을 모든 요일에 일괄 적용하거나 요일별로 설정할 수 있게 했습니다.
- **상품 관리** · 상품 등록, 수정, 삭제와 품절 처리·해제를 구현했습니다.
- **리뷰 관리** · 고객 리뷰를 페이지 단위로 불러오고, 리뷰가 없으면 안내 문구를, 조회에 실패하면 재시도 버튼을 표시했습니다.

#### 푸시 알림 · Firebase Cloud Messaging

- **알림별 화면 이동** · 새 주문 알림은 사장님의 주문 내역으로 연결합니다. 단골 매장·키워드 재고 알림은 상품 상세로 이동하고, 상품 ID가 없으면 매장 상세를 엽니다.
- **알림 채널 분리** · 사장님이 새 주문을 구별할 수 있도록 일반 알림과 주문 알림의 채널을 나누고 주문 전용 알림음을 적용했습니다.

</details>
