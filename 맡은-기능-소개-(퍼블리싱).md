# 로그인, 회원가입, 비밀번호찾기, 마이페이지
## ✔️ 백엔드 진행률
![김주연 백엔드_진행도](https://github.com/coder-juyeon/simbongsa/assets/122768623/ef84e5d6-5000-4a2f-b5e7-bbd02e20dac1)

## ✔️ 로그인
 - Redis
 - Spring Security 로그인,로그아웃 구현
 - OAuth 2.0 을 사용하여 카카오, 네이버 로그인 구현

### 📷 View
<details>
<summary> 이메일 로그인 </summary>

![이메일로그인](https://github.com/coder-juyeon/simbongsa/assets/122768623/36494747-94a3-4d02-b055-942ce22d70c7)

</details>

<details>
<summary> 카카오 로그인 </summary>

![카카오회원가입](https://github.com/coder-juyeon/simbongsa/assets/122768623/082deba5-37f0-45fb-86b6-5aeaa5c38d17)

</details>

<details>
<summary> 네이버 로그인 </summary>

![네이버회원가입](https://github.com/coder-juyeon/simbongsa/assets/122768623/2d0a56bf-6c07-4d6e-87bc-3b413f9044f1)

</details>

## ✔️ 회원가입
 - PasswordEncoder로 비밀번호 암호화

<details>
<summary> 이메일 회원가입 </summary>

![이메일회원가입](https://github.com/coder-juyeon/simbongsa/assets/122768623/c27b89aa-2568-49d5-b989-0e9902ce2404)

</details>

## ✔️ 비밀번호 찾기, 비밀번호 변경
 - SMPT를 이용하여 이메일로 비밀번호 변경 설정링크 보내기

<details>
<summary> 비밀번호 찾기 </summary>

![비밀번호찾기](https://github.com/coder-juyeon/simbongsa/assets/122768623/f2ba11d6-b857-4895-8f3c-a5d827f3527b)

</details>

<details>
<summary> 비밀번호 변경 </summary>

![비밀번호변경](https://github.com/coder-juyeon/simbongsa/assets/122768623/e2e15779-d09e-4023-aba7-cd69e7d5b57b)

</details>

<details>
<summary> 이메일 비밀번호 설정 링크 </summary>

![비밀번호변경 비밀번호설정링크_이메일](https://github.com/coder-juyeon/simbongsa/assets/122768623/428f7f30-98c2-4ed7-9c63-5d62e420f74a)

</details>


# 마이페이지

## ✔️  후원요청목록
 - Get 방식의 후원요청목록 정보, 후원요청 승인여부 불러오기, PageDTO를 이용해 페이징처리 구현

### 📷 View
<details>
<summary> 후원요청목록 </summary>

![마이페이지 후원요청목록](https://github.com/coder-juyeon/simbongsa/assets/122768623/bbfd75a9-5c1f-462b-9216-4346acd2a35b)

</details>

## ✔️  작성한 게시물
 - Get 방식의 게시물목록 정보, 게시물 썸네일 불러오기, PageDTO를 이용해 페이징처리 구현
 - Rest 방식의 게시물 삭제 구현

### 📷 View
<details>
<summary> 작성한 게시물</summary>

![마이페이지 내게시물목록](https://github.com/coder-juyeon/simbongsa/assets/122768623/ca1e477a-c4c2-4446-bd8d-d5b79cdf2e0c)

</details>

## ✔️  내 문의사항
 - Get 방식의 내 문의사항 목록 정보, 문의사항 답변여부 불러오기, PageDTO를 이용해 페이징처리 구현
 - 답변이 있으면 수정, 삭제 가능 답변이 없으면 답변확인 가능 버튼

### 📷 View
<details>
<summary> 내 문의사항 답변확인 </summary>

![마이페이지 내문의사항_답변확인버튼](https://github.com/coder-juyeon/simbongsa/assets/122768623/f2914b53-5f01-4f2e-b30f-56360ea7e5e5)

</details>

<details>
<summary> 내 문의사항 수정모달 </summary>

![마이페이지 내문의사항_수정모달](https://github.com/coder-juyeon/simbongsa/assets/122768623/5d841fef-352c-4544-94e5-a7f7ff612e78)

</details>

## ✔️  봉사활동 내역
 - Get 방식의 내 봉사활동 목록 정보, PageDTO를 이용해 페이징처리 구현

<details>
<summary>봉사할동 내역 </summary>

![마이페이지 봉사활동내역](https://github.com/coder-juyeon/simbongsa/assets/122768623/cd0b913a-41a1-4db0-8c6b-4242552d2803)

</details>

## ✔️  후원내역
 - Get 방식의 내 후원 목록 정보, PageDTO를 이용해 페이징처리 구현

<details>
<summary> 후원내역 </summary>

![마이페이지 후원내역](https://github.com/coder-juyeon/simbongsa/assets/122768623/790a67a3-617e-4bf8-8deb-ecdcc8ee1f76)

</details>

## ✔️  공양미내역
 - Get 방식의 내 공양미내역 목록 정보, PageDTO를 이용해 페이징처리 구현

<details>
<summary> 공양미내역</summary>

![마이페이지 공양미내역](https://github.com/coder-juyeon/simbongsa/assets/122768623/e4de415a-0bd7-4397-8c73-ece6b38e2e93)

</details>

## ✔️  공양미 환전 요청
 - Post 방식의 환전 요청
 - 은행, 계좌번호, 환전할 공양미 입력
 - 환전이 가능한 공양미 (후원받은 공양미) 계산

<details>
<summary>  공양미 환전 요청</summary>

![마이페이지 공양미환전요청](https://github.com/coder-juyeon/simbongsa/assets/122768623/289fdea0-d7c0-4af7-ab96-0b22344c838f)

</details>

## ✔️  회원정보 수정
 - Post 방식의 회원정보 업데이트

<details>
<summary> 회원정보 수정 페이지</summary>

![마이페이지 회원정보수정_변경버튼안눌렀을때](https://github.com/coder-juyeon/simbongsa/assets/122768623/f48ea095-7dc1-40fc-8d28-42da7d3e0294)

</details>

<details>
<summary> 회원정보 수정 버튼 눌렀을 때</summary>

![마이페이지 회원정보수정_변경버튼눌렀을때](https://github.com/coder-juyeon/simbongsa/assets/122768623/fec09b14-1007-4b05-97e5-f63ada51f83d)

</details>

## ✔️  회원탈퇴
 - Post 방식의 회원 상태 탈퇴로 업데이트
 - 본인확인 비밀번호 입력

<details>
<summary> 회원탈퇴</summary>

![마이페이지 회원탈퇴](https://github.com/coder-juyeon/simbongsa/assets/122768623/083ba2f9-d1cb-493b-b8cb-0f12b0988a21)

</details>

<details>
<summary> 회원탈퇴 본인확인</summary>

![마이페이지 회원탈퇴_본인인증](https://github.com/coder-juyeon/simbongsa/assets/122768623/564d5039-9ac3-46be-b946-07a2844f43da)

</details>

## ✔️  공양미충전
 - Boot Pay 활용하여 결제 서비스 구현

<details>
<summary> 공양미충전</summary>

![마이페이지 공양미충전](https://github.com/coder-juyeon/simbongsa/assets/122768623/da73f546-7d46-4dab-b3e9-c00dec802a26)

</details>

<details>
<summary> 공양미충전 부트페이</summary>

![마이페이지 공양미충전_부트페이](https://github.com/coder-juyeon/simbongsa/assets/122768623/2595682e-42b9-4b9f-89b0-30cb4c370997)

</details>