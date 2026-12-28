<div align="center">
  <img src="[https://capsule-render.vercel.app/api?type=waving&color=0:3B82F6,100:2563EB&height=180&section=header&text=Safe%20Pet&fontSize=48&fontColor=ffffff&animation=fadeIn&desc=%EB%B0%98%EB%A0%A4%EB%8F%99%EB%AC%BC%20%EC%95%8C%EB%A0%88%EB%A5%B4%EA%B8%B0%20%EC%A0%95%EB%B3%B4%EB%A5%BC%20%EB%B0%98%EC%98%81%ED%95%9C%20%EC%95%88%EC%A0%84%20%EC%82%AC%EB%A3%8C%C2%B7%EA%B0%84%EC%8B%9D%20%EC%87%BC%ED%95%91%EB%AA%B0&descAlignY=70&descSize=16](https://capsule-render.vercel.app/api?type=waving&color=0:3B82F6,100:2563EB&height=180&section=header&text=Safe%20Pet&fontSize=48&fontColor=ffffff&animation=fadeIn&desc=%EB%B0%98%EB%A0%A4%EB%8F%99%EB%AC%BC%20%EC%95%8C%EB%A0%88%EB%A5%B4%EA%B8%B0%20%EC%A0%95%EB%B3%B4%EB%A5%BC%20%EB%B0%98%EC%98%81%ED%95%9C%20%EC%95%88%EC%A0%84%20%EC%82%AC%EB%A3%8C%C2%B7%EA%B0%84%EC%8B%9D%20%EC%87%BC%ED%95%91%EB%AA%B0&descAlignY=70&descSize=16)" width="100%" />

  <p>
    <img src="[https://img.shields.io/badge/Java-6DB33F?style=for-the-badge&logo=openjdk&logoColor=white](https://img.shields.io/badge/Java-6DB33F?style=for-the-badge&logo=openjdk&logoColor=white)" />
    <img src="[https://img.shields.io/badge/Spring%20Boot-4.1.2-6DB33F?style=for-the-badge&logo=springboot&logoColor=white](https://img.shields.io/badge/Spring%20Boot-4.1.2-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)" />
    <img src="[https://img.shields.io/badge/Spring%20Data%20JPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white](https://img.shields.io/badge/Spring%20Data%20JPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white)" />
    <img src="[https://img.shields.io/badge/Thymeleaf-005F0F?style=for-the-badge&logo=thymeleaf&logoColor=white](https://img.shields.io/badge/Thymeleaf-005F0F?style=for-the-badge&logo=thymeleaf&logoColor=white)" />
    <img src="[https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)" />
    <img src="[https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)" />
  </p>

  <p>
    <b>반려동물의 알레르기 정보를 상품 성분과 대조해 안전한 사료·간식을 구매할 수 있도록 돕는 B2C 쇼핑몰입니다.</b><br/>
    장바구니 · 찜하기 토글 · 반려동물 알레르기 경고 · 주문/취소 · 리뷰 · 관리자 기능
  </p>
</div>

<br/>

## 📌 프로젝트 개요

| 항목 | 내용 |
| :--- | :--- |
| **개발 기간** | 2026.10.30 ~ 2026.12.07 |
| **개발 인원** | 4인 팀 프로젝트 (풀스택) |
| **담당 역할 (노경빈)** | 팀원 / 풀스택 (장바구니, 찜하기, 반려동물 알레르기 경고) |
| **저장소** | [GitHub Repository](https://github.com/rohkp99-rin/safepet) |
| **상세 문서** | [Notion 포트폴리오](https://app.notion.com/p/2-SafePet-41acf645579e81a38f03c55bafc1622b?source=copy_link) |

---

## ✨ 주요 기능 및 담당 구현

### 담당 업무 (노경빈)
- **장바구니 · 찜:** 장바구니 담기·수량 변경·삭제 및 총액 계산, 찜 토글, 재고 초과 방지
- **알레르기 경고:** 반려동물 알레르기 정보와 상품 성분을 대조해 경고하고 팝업 및 마우스오버 툴팁으로 표시
- **상세 구현 연계:** `CartItem` · `Wishlist` 엔티티 및 연관관계 매핑, Fetch API 비동기 반영, Git 브랜치 병합·검증 및 자체 QA

### 서비스 전반 기능
- **회원:** 회원가입, 로그인·로그아웃(세션), 비밀번호 암호화, 마이페이지, 회원정보 수정·탈퇴, 배송지 관리
- **반려동물:** 반려동물 등록·수정, 알레르기 정보 관리
- **상품:** 목록, 상세, 카테고리, 검색(키워드·가격·재고·정렬), 페이징
- **장바구니·찜:** 담기·수량 변경·삭제·총액 계산, 찜 토글, 재고 초과 방지
- **알레르기 경고:** 반려동물 알레르기 정보와 상품 성분을 대조해 경고하고 팝업과 마우스오버로 표시
- **주문:** 장바구니 주문, 즉시구매, 주문내역, 주문 취소(재고 복구)
- **리뷰:** 배송 완료 상품에 별점과 내용을 작성
- **관리자:** 회원·상품·주문·리뷰 관리, 주문 상태 순서 변경

---

## 🖼️ 화면 예시

| 장바구니 및 마우스오버 알레르기 표시 | 상품 상세 페이지 |
| :---: | :---: |
| <img src="images/a.jpg" alt="장바구니 및 마우스오버 알레르기 표시" width="100%" /> | <img src="images/a.jpg" alt="상품 상세 페이지" width="100%" /> |

| 장바구니 담기 시 알레르기 경고 | 찜하기 리스트 |
| :---: | :---: |
| <img src="images/a.jpg" alt="장바구니 담기 시 알레르기 경고" width="100%" /> | <img src="images/a.jpg" alt="찜하기 리스트" width="100%" /> |

---

## 📐 시스템 아키텍처

```mermaid
flowchart LR
    A[Thymeleaf + HTML/CSS/JS<br/>Fetch API 비동기 통신] -->|HTTP Request / Session| B[Spring MVC Controller]
    B --> C[Service Layer<br/>장바구니 · 찜 · 알레르기 판별]
    C --> D[Spring Data JPA / JPQL<br/>CartItem · Wishlist]
    D --> E[(MySQL / H2)]
```

---

## 🛠️ 트러블슈팅

### 1. 상품페이지 '담기 취소'에도 장바구니에 등록되는 문제
- **이슈/현상:** 상품페이지에서 장바구니 담기를 취소했음에도 실제 장바구니 데이터에는 상품이 등록되는 현상이 발생했습니다.
- **원인 분석:** 취소 액션이 전달되었을 때 담기 처리와 취소 처리의 분기·동기화 타이밍이 어긋나면서 취소 의도가 반영되지 않은 채 등록 로직이 실행된 것이 원인이었습니다.
- **해결 및 개선:** 취소 동작 시 장바구니 등록 요청이 실행되지 않도록 제어 흐름을 점검하고, 담기·취소 상태가 일관되게 반영되도록 로직을 정리했습니다. 이를 통해 사용자의 의도와 다른 장바구니 반영을 막고 구매 직전 단계의 데이터 정합성과 신뢰도를 높였습니다.

### 2. Git 병합 과정에서 발생한 충돌 및 연동 이슈
- **이슈/현상:** 팀원들과 각자 맡은 기능을 개발한 뒤 Git 병합(Merge)을 진행하는 과정에서 코드 충돌이 발생하거나, 병합 이후 기존에 동작하던 흐름과 맞물리지 않는 문제가 나타났습니다.
- **원인 분석:** 여러 작업이 동시에 진행되면서 수정 범위가 겹쳤고, 병합 직후 변경된 코드 간의 연결 상태와 예외 흐름을 충분히 재점검하지 못한 채 반영한 것이 원인이었습니다.
- **해결 및 개선:** 병합 과정에서 충돌 지점을 하나씩 확인하며 필요한 로직을 선별해 정리하고, 머지 이후에는 관련 기능의 동작과 연동을 다시 테스트해 안정화했습니다. 이 경험을 통해 병합 자체로 끝내지 않고 머지 후 검증까지 챙기는 협업 습관을 갖추게 되었습니다.

---

## 📝 프로젝트 소감

장바구니, 찜하기, 반려동물 알레르기 경고 기능을 담당하며 사용자 선택과 안전 안내가 실제 구매 흐름과 맞물려 동작하는 과정을 깊이 고민할 수 있었습니다. 구현 과정에서 담기 취소 시 의도치 않게 장바구니에 반영되거나 Git 병합 이후 연동 상태를 다시 점검해야 하는 시행착오를 겪었지만, 직접 QA를 진행하며 예외 케이스와 흐름을 꼼꼼히 확인하고 원인을 정리하면서 데이터 정합성과 협업 검증의 중요성을 체감했습니다. 기능 하나를 만드는 데 그치지 않고 사용자 입장에서 안정성을 검증하며 전체 코드 흐름을 함께 보는 시야를 넓힌 의미 있는 프로젝트였습니다.

---

## 🚀 실행 방법

```bash
git clone https://github.com/rohkp99-rin/safepet.git
cd safepet

# DB 설정(application.properties / application.yml) 확인 후 Gradle 실행
./gradlew bootRun
```
~~~~
