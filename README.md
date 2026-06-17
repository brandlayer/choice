# 초이스의원 일본 피부과 마케팅 제안서

GitHub Pages 배포용 정적 웹사이트 패키지입니다.

## 포함 파일
- `assets/choice_clinic_quotation_20260617.pdf`: 초이스의원 운영 견적서 원본
- `assets/choice_clinic_quotation_20260617.png`: 견적서 미리보기 이미지


- `index.html` — 제안서 본문 및 비밀번호 진입 화면
- `.nojekyll` — GitHub Pages의 Jekyll 처리를 비활성화
- `404.html` — 잘못된 주소 접근 시 안내 페이지
- `robots.txt` — 검색엔진 크롤링 차단 요청
- `README.md` — 배포 방법
- `SECURITY_NOTICE.md` — 비밀번호 방식의 보안 한계

## 진입 비밀번호

`0220`

## 가장 쉬운 GitHub Pages 배포 방법

1. GitHub에서 새 저장소를 만듭니다.
   - 권장 저장소명: `choice-clinic-japan-proposal`
2. 이 폴더 안의 파일을 **폴더째가 아니라 파일 자체가 저장소 최상위에 위치하도록** 업로드합니다.
3. 업로드 후 저장소의 `Settings`로 이동합니다.
4. 왼쪽 메뉴에서 `Pages`를 선택합니다.
5. `Build and deployment`에서 다음과 같이 설정합니다.
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
6. `Save`를 누릅니다.
7. 배포가 완료되면 다음 주소로 접속합니다.
   - `https://사용자명.github.io/저장소명/`

## 404가 표시될 때

- `index.html`이 저장소의 최상위에 있는지 확인합니다.
- 파일명이 정확히 소문자 `index.html`인지 확인합니다.
- Pages 설정이 `main` 브랜치와 `/(root)`를 가리키는지 확인합니다.
- 저장소명과 접속 URL의 대소문자가 일치하는지 확인합니다.
- GitHub의 `Actions` 또는 `Deployments` 화면에서 배포 상태를 확인합니다.

## 내용 수정 후 재배포

수정한 `index.html`을 기존 파일과 교체하여 커밋하면 GitHub Pages가 다시 배포합니다.

## 검색 노출 관련

`robots.txt`와 `noindex` 메타태그를 적용했지만, 이는 검색엔진에 대한 차단 요청이며 보안 장치가 아닙니다.
