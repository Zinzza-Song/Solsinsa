# Solsinsa

> **Java Swing · TCP Socket · Oracle JDBC 기반 데스크톱 의류 쇼핑몰 애플리케이션**
>
> 멀티스레드 소켓 서버와 Oracle DB 연동을 통해 클라이언트-서버 통신 구조 및 기본적인 쇼핑몰 도메인(회원·상품·장바구니·결제·재고)을 구현한 Java 프로젝트입니다.

---

## 1. 프로젝트 개요

프레임워크 없이 순수 **Java(Swing, Socket, JDBC)**만으로 클라이언트-서버 아키텍처를 직접 구현한 의류 쇼핑몰 데스크톱 프로그램입니다.

- **개발 형태:** 5인 팀/학습 프로젝트 (Client-Server 데스크톱 애플리케이션)
- **통신 구조:** TCP Socket 기반 커스텀 프로토콜 (`데이터:프로토콜코드`) 및 직렬화(`ObjectInputStream` / `ObjectOutputStream`) 통신

---

## 2. 기술 스택 (Tech Stack)

- **Language:** Java 16
- **GUI:** Java Swing (`JFrame`, `JPanel`)
- **Network:** Java Socket (`ServerSocket`, `Socket`, `ExecutorService` 멀티스레드 처리)
- **Database:** Oracle DB, JDBC (`ojdbc8.jar`, `CallableStatement` 저장 프로시저 호출)
- **IDE:** Eclipse

---

## 3. 주요 기능

- **회원 관리 (`NewUser`, `Home`, `MyPage`):** 회원가입(아이디 중복 확인), 로그인·로그아웃, 회원 정보 수정, 회원 탈퇴
- **상품 조회 (`Products`, `DressPanel`, `ProdDetail`):** 카테고리별(상의·아우터·하의) 의류 목록 및 상품 상세 정보 조회
- **장바구니 및 결제 (`Cart`, `Payment`, `Lookup`):** 장바구니 담기·조회, 상품 결제, 구매 내역 조회
- **재고 관리 (`Server`):** 상품 재고량 추가 처리

---

## 4. 클라이언트-서버 통신 프로토콜 (`Server.java`)

| 프로토콜 코드 | 기능 | 프로토콜 코드 | 기능 |
| :---: | :--- | :---: | :--- |
| `1000` | 초기 데이터(회원·상품·로그) 로드 | `1006` | 결제하기 |
| `1001` | 회원가입 | `1007` | 회원 정보 수정 |
| `1002` | 아이디 중복 검사 | `1008` | 회원 탈퇴 |
| `1003` | 로그인 | `1009` | 구매 목록 조회 |
| `1004` | 장바구니 담기 | `1010` | 상품 재고량 추가 |
| `1005` | 장바구니 조회 | `9999` | 연결 종료 |

---

## 5. 프로젝트 디렉터리 구조

```text
Solsinsa/
├── lib/
│   └── ojdbc8.jar              # Oracle JDBC 드라이버
└── src/
    ├── client/                 # 클라이언트 소켓 통신(Client) 및 메인 실행(SolsinsaMain)
    ├── server/                 # 멀티스레드 소켓 서버(Server) 및 도메인 모델(User, Product, Top, Outer, Bottom, Log)
    ├── jdbc/                   # Oracle DB 연결 관리(JdbcConnector)
    ├── gui/                    # Swing 화면 (Home, NewUser, Products, ProdDetail, Cart, Payment, Lookup, MyPage 등)
    ├── icon/                   # UI 아이콘 리소스
    └── 쇼핑몰 사진/              # 카테고리별(상의/아우터/하의) 상품 이미지
