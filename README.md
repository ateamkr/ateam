# 에이특공대 원페이지 사이트

정적 페이지와 Node.js 기본 모듈로 만든 웹사이트입니다. `index.html`은 원페이지 사이트, `admin.html`은 Google 계정으로 보호되는 관리자입니다. 외부 npm 패키지 없이 Node.js 20 이상에서 실행합니다.

## Google 관리자 로그인 설정

1. 전달받은 Google OAuth 웹 클라이언트 ID와 `ateamshero@gmail.com` 허용 목록이 `.env`에 설정되어 있습니다.
2. Google Cloud Console의 해당 OAuth 클라이언트에서 **Authorized JavaScript origins**에 실제 공개 주소 `https://a-team.kr`을 등록했는지 확인합니다. 로컬에서 Google 로그인을 확인할 때는 `http://localhost:4181`과 `http://127.0.0.1:4181`도 등록해야 합니다.
3. 배포 환경에서는 `.env`의 값을 호스팅 서비스 secret 설정으로 옮기고, `SESSION_SECRET`은 별도 강한 값으로 생성합니다.

`ADMIN_EMAILS`에는 `ateamshero@gmail.com`이 등록되어 있고, 전달받은 클라이언트 ID가 `.env`에 연결되어 있습니다. 실제 배포에서는 `NODE_ENV=production`, 강한 `SESSION_SECRET`과 호스팅이 제공하는 `PORT`를 설정합니다.

관리자 권한은 `ADMIN_EMAILS`의 Google 이메일과 Google ID 토큰의 검증 결과가 모두 일치할 때만 부여됩니다. 서버가 서명한 8시간 세션 쿠키는 HTTP 전용이고, HTTPS 환경에서는 Secure 속성을 붙입니다. 로그인 후 `/admin.html`에서 문구, 포트폴리오 이미지, 로고, 연락처, 소셜 주소, 문의 상태를 관리합니다.

## 실행

```sh
cd /workspace/ateam
node --env-file=.env server.mjs
```

현재 `.env` 기준 주소는 `http://localhost:4181`입니다. `.env` 없이 실행하면 기본 포트 4173을 사용합니다. 배포 시 호스팅 환경이 제공하는 `PORT` 값을 사용합니다.

## 저장 및 개인정보

- 관리자 사이트 설정과 문의 기록은 웹 루트 밖의 `ateam-private-data/`에 저장합니다. 이 폴더는 `.gitignore` 대상이며 파일 권한을 제한합니다.
- 문의 폼은 필수 개인정보 동의를 받고 서버에 저장합니다. Google 로그인 설정이 비어 있으면 문의 제출을 막아 접수 자료가 관리되지 않는 상태로 쌓이지 않게 합니다. 관리자는 Google 허용 목록으로 보호되고, 오래된 문의는 서버에서 시간별 정리 작업으로 1년 후 제거합니다.
- 백업, 저장 디스크 암호화, 서버·호스팅 사업자의 위탁관계와 개인정보 처리 조건은 배포 환경에서 별도로 확인해야 합니다. `index.html`의 사업자 법적 상호·주소·개인정보 보호책임자 정보도 실제 정보로 확정해 공개 전에 갱신합니다.
- 이미지 첨부는 PNG, JPG, WebP, GIF를 지원하며 각 파일을 3MB 이하로 제한합니다.

`assets/`에 포함된 로고와 운영 사례 이미지는 참고 사이트 `a-team.kr`에서 가져왔습니다. 외부 Google Fonts 요청은 사용하지 않습니다. 관리자 로그인에만 Google Identity Services를 사용합니다.
