# 📸 인생샷 카메라 (PWA)

안드로이드 Chrome에서 열어 쓰는 실시간 구도 가이드 카메라입니다. 이 폴더의 파일만으로 동작하고, 한 번 열면 오프라인에서도 켜집니다. (외부 CDN·폰트·추적 코드 없음)

## 왜 `file://`로 바로 열면 안 되나요?
Chrome은 `file://`로 연 파일이나 `http://` 주소에서는 보안상 카메라 권한(`getUserMedia`)을 주지 않습니다. **`https://` 주소**에서만 카메라가 열립니다. 아래 방법 중 하나로 1분이면 무료로 올릴 수 있어요.

## 1분 무료 배포 — 2가지
### 방법 1 · Netlify Drop (가장 쉬움)
1. <https://app.netlify.com/drop> 접속
2. 이 폴더(또는 `photo-buddy-pwa.zip`)를 그대로 끌어다 놓기
3. 생긴 `https://….netlify.app` 주소를 폰 Chrome에서 열기
   - 로그인하면 사이트가 유지되고, 로그인 없이도 당분간 주소가 살아 있어요.

### 방법 2 · GitHub Pages
1. GitHub에 새 저장소(repository) 만들기
2. 이 폴더 안의 파일들(`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`)을 저장소 루트에 업로드
3. **Settings → Pages → Branch: `main`, 폴더 `/ (root)` → Save**
4. 1~2분 뒤 `https://<아이디>.github.io/<저장소>/` 주소를 폰 Chrome에서 열기

## 안드로이드 Chrome에서 앱처럼 쓰기
1. https 주소를 Chrome에서 연 뒤 카메라 권한 **허용**
2. 주소창 오른쪽 **⋮ → 홈 화면에 추가** (또는 “앱 설치”)
3. 홈 화면의 **인생샷** 아이콘으로 열면 주소창 없는 전체 화면 카메라로 실행되고, 오프라인에서도 열려요.

## 파일 구성
- `index.html` — 앱 전체 (인라인 CSS/JS/SVG, 외부 요청 없음)
- `manifest.json` — 앱 이름·아이콘·전체 화면 설정
- `sw.js` — 오프라인용 앱 셸 캐시. 파일을 고쳐 다시 배포할 때는 `CACHE_VERSION`을 `v1` → `v2`처럼 올려 주세요.
- `icon-192.png`, `icon-512.png` — 홈 화면 아이콘

## 사진은 어디에 저장되나요?
- 찍은 사진은 앱을 닫기 전까지 메모리에만 있고, **저장(다운로드)**을 누르면 폰의 다운로드 폴더로 내려받아요.
- `localStorage`에는 비율·가이드·선 색·투명도·타이머 같은 설정만 저장됩니다.
