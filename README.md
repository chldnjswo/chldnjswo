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

**UMC 11th** · Mobile Challenger　<sub>2026.09 – 현재</sub>  
**UMC 10th** · Android Challenger　<sub>2026.03 – 2026.08</sub>

## 📱 Projects

### <a href="https://github.com/SeniorON/SeniorON_AOS"><img src="https://avatars.githubusercontent.com/u/296907545?s=96&amp;v=4" width="28" height="28" align="absmiddle" alt="SeniorON"></a>&nbsp; [SeniorON](https://github.com/SeniorON/SeniorON_AOS)　<sub>Android · Jetpack Compose</sub>

부모님과 자녀가 건강 일정과 가족 사진을 공유하는 Android 앱입니다.  
자녀가 부모님 기기를 연결하고, 가족을 초대하고, 사진을 공유하는 화면을 개발했습니다.

<details>
<summary>구현 내용</summary>

- **[기기 연결](https://github.com/SeniorON/SeniorON_AOS/pull/123)** · 공유 코드를 입력해 부모님 기기를 연결하고, 연결 목록에서 대상을 확인한 뒤 해제할 수 있도록 했습니다.
- **[가족 관리](https://github.com/SeniorON/SeniorON_AOS/pull/123)** · 선택한 부모님을 기준으로 가족 구성원과 초대 코드를 불러오고, 사진 한 장을 여러 가족 그룹에 공유할 수 있도록 했습니다.
- **[사진 목록](https://github.com/SeniorON/SeniorON_AOS/pull/79)** · 사진을 페이지 단위로 불러오고 이미지를 캐시했습니다. S3 이미지 주소가 만료되면 새 주소를 발급받도록 처리했습니다.
- **[업로드와 다운로드](https://github.com/SeniorON/SeniorON_AOS/pull/116)** · 업로드 도중 뒤로 가거나 다른 탭으로 이동해 작업이 끊기는 것을 막고, 다운로드 직전에 최신 사진 주소를 조회했습니다.
- **[계정 전환](https://github.com/SeniorON/SeniorON_AOS/pull/135)** · 다른 계정으로 로그인한 뒤에도 화면 탭과 가족 탭에 이전 계정의 정보가 남는 문제를 수정했습니다.
- **[신고와 숨김](https://github.com/SeniorON/SeniorON_AOS/pull/139)** · 게시물과 게시자 신고를 구분하고, 신고 대상에 따라 사진 한 장 또는 해당 게시자의 모든 게시물을 숨기도록 구현했습니다.

</details>

### <a href="https://github.com/Hansung-ERsync/ersync-front-app"><img src="https://avatars.githubusercontent.com/u/301717817?s=96&amp;v=4" width="28" height="28" align="absmiddle" alt="ERSync"></a>&nbsp; [ERSync](https://github.com/Hansung-ERsync/ersync-front-app)　<sub>Flutter · Riverpod</sub>

구급대원이 환자 정보를 전송하고 병원의 수용 여부를 확인하는 Flutter 앱입니다.  
병원이 수락을 철회하거나 네트워크 응답이 끊겨도 이송 절차를 이어갈 수 있도록 구현했습니다.

<details>
<summary>구현 내용</summary>

- **[환자 평가](https://github.com/Hansung-ERsync/ersync-front-app/commit/9340cfb46fad1547d0732cfbcb55519b5ff9f713)** · 서버와 GPS 초기화를 기다리지 않고 입력 화면을 먼저 열고, 이송 요청 직전에 마지막 입력값을 저장해 같은 내용으로 전송했습니다.
- **[병원 탐색](https://github.com/Hansung-ERsync/ersync-front-app/commit/9340cfb46fad1547d0732cfbcb55519b5ff9f713)** · 응답 대기, 거절, 수락 철회를 구분하고 병원이 수락하면 전송 애니메이션을 끝내고 응답 현황을 바로 표시했습니다.
- **[긴급 고지](https://github.com/Hansung-ERsync/ersync-front-app/commit/9340cfb46fad1547d0732cfbcb55519b5ff9f713)** · 현재 목적지로 선택한 병원이 수락을 철회했을 때만 병원 이름과 함께 긴급 안내를 표시했습니다.
- **[이송 복구](https://github.com/Hansung-ERsync/ersync-front-app/commit/1d0b8c7c869eb2acececb12a6f2dd286dbe4c137)** · 진행 중인 이송 목록과 상세 정보, 병원 검색 결과, 위치 정보를 조합해 이송 화면을 복원했습니다.
- **[중복 요청 방지](https://github.com/Hansung-ERsync/ersync-front-app/commit/1d0b8c7c869eb2acececb12a6f2dd286dbe4c137)** · 응답을 받지 못한 요청은 처음 보낸 데이터와 동일한 멱등성 키로 재시도하도록 했습니다.
- **[회귀 테스트](https://github.com/Hansung-ERsync/ersync-front-app/commit/1d0b8c7c869eb2acececb12a6f2dd286dbe4c137)** · 응답 유실 후 재시도, 이송 화면 복구, 이전 기록이 최신 환자 상태를 덮어쓰지 않는 동작을 테스트했습니다.

</details>

### <a href="https://github.com/hsu-today-bread/todaybread-front"><img src="https://avatars.githubusercontent.com/u/264367529?s=96&amp;v=4" width="28" height="28" align="absmiddle" alt="오늘의 빵"></a>&nbsp; [오늘의 빵](https://github.com/hsu-today-bread/todaybread-front)　<sub>Flutter · Provider</sub>

동네 빵집의 상품을 주문하고 매장에서 픽업하는 Flutter 앱입니다.  
고객의 장바구니·결제·리뷰 화면과 사장님의 매장·상품 관리 기능을 개발했습니다.

<details>
<summary>구현 내용</summary>

- **[회원 정보](https://github.com/hsu-today-bread/todaybread-front/pull/14)** · 프로필을 수정하면 서버에서 반환한 정보를 로컬 데이터베이스에 저장해 앱에 반영했습니다.
- **[매장 탐색](https://github.com/hsu-today-bread/todaybread-front/pull/18)** · 홈 화면의 예시 데이터를 실제 등록 상품으로 교체하고, 매장 상세 화면에서 가게 정보를 확인할 수 있도록 했습니다.
- **[매장 운영](https://github.com/hsu-today-bread/todaybread-front/pull/26)** · 매장 등록을 마친 사용자가 사장님 화면으로 전환하도록 하고, 등록한 메뉴를 수정하거나 삭제하는 기능을 추가했습니다.
- **[결제 승인](https://github.com/hsu-today-bread/todaybread-front/commit/eb9b442d5194c91556067c766db8c23385c50cbb)** · 앱 주문 번호와 토스페이먼츠 주문 번호를 구분해 서버로 전송하고, 같은 결제의 승인 요청에는 동일한 멱등성 키를 사용했습니다.
- **[주문 알림](https://github.com/hsu-today-bread/todaybread-front/commit/2a826966c415e4e993cc56bca2e0ce47ce92b274)** · 사장님용 새 주문 알림을 키워드·단골 매장 알림과 별도 채널로 분리하고 전용 알림음을 적용했습니다.
- **[리뷰](https://github.com/hsu-today-bread/todaybread-front/pull/28)** · 리뷰 화면의 예시 데이터를 실제 API 응답으로 교체하고 이미지 처리 형식을 수정했습니다.

</details>
