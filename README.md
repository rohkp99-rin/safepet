# 🐾 SafePet — 알레르기 걱정 없는 반려동물 쇼핑몰

반려동물의 알레르기 정보를 등록해 두면, 장바구니 담기 단계에서 알레르기 유발 성분을 사전에 대조·경고해 주는 Spring Boot 기반 이커머스 웹 애플리케이션입니다.

- **기간 / 인원:** 2026.10.30 ~ 2026.12.07 (약 6주, 4인 팀 프로젝트)
- **담당 역할 (노경빈):** 장바구니, 찜하기(위시리스트), 반려동물 알레르기 성분 경고 기능 구현
- **관련 문서:** [GitHub Repository](https://github.com/rohkp99-rin/safepet) · [Notion 상세 문서](https://app.notion.com/p/2-SafePet-41acf645579e81a38f03c55bafc1622b#41acf645579e81f6a2f9dca359001d99)

## 🛠️ Tech Stack

- **Backend:** Java, Spring Boot (내장 Tomcat), Spring MVC, Spring Data JPA (Hibernate), Gradle
- **Frontend:** Thymeleaf, HTML5, CSS3, JavaScript (`Fetch API`)
- **Database:** MySQL (MySQL Workbench 기반 ERD 설계, 총 10개 테이블)
- **External / Auth:** 카카오페이 테스트 결제·환불, 카카오맵/우편번호 연동, BCrypt·세션 기반 인증
- **Tools:** IntelliJ IDEA, Git, GitHub

## 👥 팀 구성 및 역할

| 이름 | 역할 | 담당 업무 |
| :--- | :--- | :--- |
| 김승연 | 팀장 | 총괄, 브랜치 병합, 배송지·주문·결제(카카오페이 테스트)·주문내역·리뷰, 관리자 주문/리뷰 |
| 민하연 | 팀원 | 회원가입·로그인(BCrypt), 마이페이지, 반려동물 관리, 관리자 회원 관리 |
| 소강민 | 팀원 | 상품 목록·검색·카테고리·상세, 관리자 상품 등록/수정/비활성/삭제 |
| 노경빈 | 팀원 | 장바구니, 찜하기(위시리스트), 반려동물 알레르기 성분 경고 기능 |

## 📐 데이터베이스 구조 (ERD · 10개 테이블)

![SafePet ERD](./docs/erd.png)

- **회원 / 반려동물 / 배송지:** `members`, `pets`, `addresses`
- **상품 / 카테고리 / 리뷰:** `categories`, `products`, `reviews`
- **장바구니 / 찜 / 주문:** `cart_items`, `wishlists`, `orders`, `order_items`

## ✨ 주요 화면 및 기능 (담당 영역 중심)

| 메인 화면 | 상품 탐색 · 필터 |
| :---: | :---: |
| ![메인 화면](./docs/main.png) | ![상품 목록 및 필터](./docs/products-filter.png) |

| 장바구니 · 알레르기 경고 | 찜하기(위시리스트) |
| :---: | :---: |
| ![장바구니 및 알레르기 경고](./docs/cart-allergy.png) | ![찜하기 화면](./docs/wishlist.png) |

| 주문 · 카카오페이 결제 | 관리자 주문 관리 |
| :---: | :---: |
| ![카카오페이 결제](./docs/kakaopay.png) | ![관리자 주문 관리](./docs/admin-orders.png) |

- **장바구니 관리:** 담기, 수량 변경, 삭제, 총 결제금액 계산 및 재고 초과 방지 검증
- **알레르기 성분 경고:** 등록된 반려동물 알레르기 정보와 상품 성분을 대조해 경고 팝업 및 마우스오버 툴팁으로 안내
- **찜하기(위시리스트):** 비동기 토글 처리 및 마이페이지 관심상품 목록 조회
- **서비스 전반 흐름:** 상품 탐색·필터링, 카카오페이 테스트 결제·취소/환불, 배송 단계 확인, 리뷰 작성, 관리자 기능

## 🔧 트러블슈팅 (담당 이슈)

### 알레르기 경고 `[취소]` 선택 시에도 장바구니에 저장되던 문제
- **문제:** 알레르기 경고 팝업에서 `[취소]`를 눌러도 장바구니에 상품이 등록됨
- **원인:** `addCart()`가 재고 검증·알레르기 검사·DB 저장을 먼저 마친 뒤 경고 문구만 반환하는 구조라 사용자 취소 의사가 저장 여부에 반영되지 않음
- **해결:** `force`(기본값 `false`) 파라미터로 저장 시점을 분리해 경고가 있고 `force=false`면 저장 없이 경고만 반환하고, `[확인]` 시 `force=true`로 재요청할 때만 저장(재고 검증은 저장 직전 수행)하도록 수정

## 🚀 실행 방법

```bash
git clone [https://github.com/rohkp99-rin/safepet.git](https://github.com/rohkp99-rin/safepet.git)
cd safepet
# application.yml / 비밀키(카카오페이 등) 및 MySQL 접속 정보 설정 후 실행
./gradlew bootRun
