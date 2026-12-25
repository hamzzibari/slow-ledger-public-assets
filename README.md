# 느린 가계부 공개 운영 자료

GitHub Pages로 **앱 소개 · 고객지원** 페이지를 게시하는 저장소입니다.  
비공개 앱 소스(`hamzzibari/asset_check`)와 분리되어 있습니다.

## 확정 연락처

- 고객지원: `hamzziyo.support@gmail.com`
- `hamzziyo`는 이메일 로컬파트의 일부이며, 법적 운영자 명칭이 아닙니다.

## 페이지 구성

| 경로 | 설명 |
|------|------|
| `index.html` | 앱 소개 |
| `support/index.html` | 고객지원 |
| `privacy/index.html` | 개인정보 처리방침(가족 테스트 빌드) |
| `styles.css` | 공통 스타일 |
| `announcements/images/` | 공지 이미지 보관(실제 가족 데이터 금지) |

개인정보 처리방침은 `privacy/index.html`에 가족 테스트 빌드 적용 범위로 게시합니다. 정식 출시 시 실제 동작 및 처리 항목에 맞춰 갱신합니다.

## GitHub Pages 게시 (운영자)

1. 이 저장소 Settings → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / folder: **/ (root)** → Save
4. 수 분 후 예상 주소: `https://hamzzibari.github.io/slow-ledger-public-assets/`
5. 배포 후 HTTPS로 소개·지원 페이지가 열리는지, 모바일에서 상대 링크가 동작하는지 확인합니다.

권한이 없는 자동화 계정은 이 저장소에 push할 수 없습니다. 운영자가 직접 push하거나 Cursor GitHub App에 이 저장소 write 권한을 부여하세요.

## 페이지 수정

1. `main`에서 파일 수정
2. 커밋·푸시
3. Pages가 main/root이면 자동 반영(수 분 소요)

링크는 프로젝트 하위 경로에서도 동작하도록 **상대 경로**만 사용합니다.

## 공지 이미지 관리

1. `announcements/images/`에 이미지 추가(개인·가족 실데이터 금지)
2. 앱 Remote Config 공지의 이미지 URL은 **앱 쪽 allowlist에 호스트가 등록된 뒤에만** 사용
3. 후보 호스트:
   - `hamzzibari.github.io` + 경로 `/slow-ledger-public-assets/announcements/images/...`
   - 또는 `raw.githubusercontent.com/hamzzibari/slow-ledger-public-assets/...`
4. 공유 호스트이므로 **owner/repo(또는 Pages 프로젝트 경로) 제한**이 필요합니다. 앱 allowlist 변경은 별도 승인 후 앱 저장소에서 진행합니다.

## 운영 담당자 체크

- [ ] Pages 활성화 및 HTTPS 확인
- [ ] 지원 이메일 수신·스팸함 확인
- [ ] 처리방침 확정(법적 명칭·시행일) 후 `privacy/` 게시 및 소개·앱 연결
- [ ] 앱 `kDeveloperSupportEmail` / Play 콘솔 문의 이메일 반영(별도 앱 작업)
- [ ] 공지 이미지 allowlist 앱 반영(별도 앱 작업)

## 금지

실광고·실결제 활성화, 유료 도메인 구매, Play 업로드, 비공개 앱 소스 공개, 장부·비밀키·개인정보 커밋.
