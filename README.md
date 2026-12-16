
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=slice&color=gradient&height=200&text=New%20Project&fontSize=60" alt="New Project" width="100%" />

### 개인 프로젝트(최신순)

📂 **More Projects** 더 많은 프로젝트는 [GitHub Repositories](https://github.com/chunhj?tab=repositories)에서 확인하실 수 있습니다.

</div>

---

## 📌 프로젝트

### 🗳 [TOP(Today's Opinion & Poll) · 실시간 투표 서비스](https://github.com/chunhj/top-test-centum)

**오디션 프로그램처럼 투표하고 실시간으로 결과를 확인하는 서비스**

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square)

🔗 [서비스 보기](http://15.164.155.124)

- **중복 투표 및 중복 요청 방지**  
  <br/>DB 유니크 제약 · 트랜잭션 · Idempotency-Key
- **서버 시간을 기준으로 투표 마감 및 결과 공개 제어**  
  <br/>클라이언트 시간 조작과 무관한 마감 정책 적용
- **투표 결과 실시간 갱신**  
  <br/>Spring SSE(Server-Sent Events)를 통한 서버 푸시
- **목록 조회 응답 시간 약 60% 개선 (103ms → 41ms)**  
  <br/>Redis 캐싱 적용 · 로컬 환경 k6 테스트 (동시 50명)

### 📨 [GitHub Issue → Discord 알림 중계](https://github.com/chunhj/issue-discord-relay)

**GitHub Issue 이벤트를 안정적으로 수신하고 Discord로 전달하는 서비스**

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square)

🔗 [서비스 보기](http://3.34.217.173)

- **이벤트 수신 후 DB에 먼저 저장해 데이터 유실 방지**  
  <br/>DB 저장 완료 후 응답하는 처리 구조
- **전송 실패 시 최대 5회 자동 재시도**  
  <br/>실패 유형별 재시도 정책 적용
- **동일 이벤트 동시 요청 100건에도 발송 작업 1건만 생성**  
  <br/>DB UNIQUE 제약을 통한 중복 작업 방지
- **다중 워커 기반 작업 분산 및 장애 복구**  
  <br/>PostgreSQL 잠금 기능을 활용한 `FOR UPDATE SKIP LOCKED` · lease 기반 작업 점유 및 복구

### 📚 [Online Bookstore · 온라인 서점](https://github.com/chunhj/mern-bookstore)

**비회원은 무료 도서, 회원은 전체 도서를 이용할 수 있는 온라인 서점**

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

- **bcrypt 기반 비밀번호 해싱 및 회원 인증**
- **재사용 가능한 React 도서 카드 컴포넌트 구현**
- **Tailwind CSS를 활용한 반응형 UI 구현**

---

## 🚀 개발부터 배포까지

**코드 변경부터 테스트, 서버 배포까지 자동화**

```mermaid
flowchart LR
    A[코드 Push] --> B[자동 테스트<br/>GitHub Actions]
    B -->|통과| C[자동 배포<br/>AWS EC2]
    C --> D[서비스 실행<br/>Docker Compose]
```

| 단계 | TOP | Issue Relay |
|---|---|---|
| 테스트 | JUnit, Testcontainers | 백엔드 테스트, 프론트엔드 검사, 이미지 빌드 |
| 배포 방식 | GitHub OIDC + AWS SSM | SSH |
| 실행 환경 | AWS EC2, Docker Compose | AWS EC2, Docker Compose |
| 특징 | SSH 포트를 열지 않고 장기 AWS 키를 저장하지 않음 | 테스트한 커밋을 배포하고 응답 확인 |
