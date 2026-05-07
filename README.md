# 삼인건설 자재관리시스템

평택 브레인시티 공동3블럭 현장 자재관리 웹 시스템

## 접속 URL

👉 **https://sea7374.github.io/samIn-materials**

## 로그인 계정

| 아이디 | 비밀번호 | 이름 | 권한 |
|---|---|---|---|
| admin | samIn2025! | 관리자 | 관리자 |
| manager | samIn1234 | 현장소장 | 관리자 |
| stock1 | stock1234 | 자재담당1 | 일반 |
| stock2 | stock5678 | 자재담당2 | 일반 |
| office | office1234 | 사무실 | 일반 |

> ⚠ 보안을 위해 초기 비밀번호는 반드시 변경하세요 (index.html 내 USERS 객체 수정)

## 주요 기능

- 로그인 / 권한 관리 (관리자 / 일반)
- 재고현황 조회 및 관리
- 입출고 등록 및 이력 관리
- 발주서 작성 / 인쇄 (A4)
- 업체 관리
- 거래원장 조회 (8월·10월)
- Google Sheets 실시간 연동 (다중 사용자)

## 파일 구조

```
samIn-materials/
├── index.html          ← 메인 시스템 (이 파일만 GitHub에 올리면 됨)
├── apps_script.js      ← Google Sheets 서버 코드 (Apps Script에 붙여넣기)
├── setup-guide.html    ← 설정 가이드 (로컬에서 열어서 참고)
└── README.md           ← 이 파일
```

## 업데이트 방법

1. 새 `index.html` 다운로드
2. GitHub → samIn-materials → index.html → Upload files
3. 2~3분 후 자동 반영

## 버전 이력

| 버전 | 날짜 | 내용 |
|---|---|---|
| v1.0 | 2025-08 | 최초 구축 (로컬 저장) |
| v2.0 | 2025-10 | Google Sheets 연동 |
| v2.1 | 2025-10 | GitHub Pages 배포 |
| v2.2 | 2025-10 | 로그인 / 권한 관리 추가 |
