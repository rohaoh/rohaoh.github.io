# GitHub Pages 안내 페이지

방문하면 VM(`https://aloharoha.duckdns.org/`)에 접속을 시도합니다.
- 응답 있음 → VM으로 자동 이동
- 응답 없음(VM 꺼짐/연결 불가) → 이 안내 페이지 표시
- `?stay` 를 붙이면 이동하지 않고 상태만 표시

## 올리는 법
1. GitHub에서 새 저장소 생성 (예: `aloharoha`, Public)
2. 이 폴더의 파일을 저장소 루트에 업로드 (`index.html`, `404.html`, `.nojekyll`)
3. 저장소 Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `/ (root)` → Save
4. 잠시 후 `https://<사용자명>.github.io/aloharoha/` 로 접속

## 참고
- 방문자 브라우저가 IPv6 로 VM 에 못 닿으면(IPv4 전용 망 등) VM 이 켜져 있어도 안내 페이지가 보입니다. VM 의 도메인이 IPv6(AAAA)만 가리키기 때문입니다.
- 서버 주소를 바꾸려면 `index.html` 상단의 `TARGET` 을 수정하세요.
