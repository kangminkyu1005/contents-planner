# 📋 콘텐츠 기획서 만들기

초등학생부터 중학생까지 사용할 수 있는 콘텐츠 기획서 웹 앱입니다.

## 🚀 배포 방법 (GitHub + Vercel 자동 배포)

### 1단계 — GitHub에 올리기
```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/[내아이디]/content-planner.git
git push -u origin main
```

### 2단계 — Vercel 연결 (최초 1회)
1. [vercel.com](https://vercel.com) 접속 → GitHub 계정으로 로그인
2. **Add New Project** 클릭
3. GitHub에서 `content-planner` 저장소 선택
4. 설정 변경 없이 **Deploy** 클릭
5. 완료! 자동 배포 URL 발급됨

### 이후 업데이트
```bash
git add .
git commit -m "수정 내용"
git push
```
→ Vercel이 자동으로 재배포합니다 ✅

---

## ✨ 주요 기능

- **3단계 입력 폼**: 기본 정보 → 콘텐츠 소개 → 준비 자료
- **예시 힌트**: 각 입력창마다 눌러볼 수 있는 예시 제공
- **PNG 저장**: 완성된 기획서를 이미지로 저장
- **QR코드 공유**: 스마트폰으로 스캔해서 바로 열기
- **URL 공유**: 입력 내용이 URL에 인코딩되어 링크로 공유 가능 (DB 불필요)
- **모바일 대응**: 스마트폰에서도 잘 작동

## 📁 파일 구조

```
content-planner/
└── index.html   ← 단일 파일로 모든 기능 포함
```

## 🔧 사용 라이브러리 (CDN, 무료)

- `html2canvas` — 기획서 카드를 PNG 이미지로 저장
- `qrcodejs` — QR코드 생성
