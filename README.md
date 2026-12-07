# TBN 밸런싱 벡터 (영흥화력 #1~#11 BRG)

휴대폰/PC 브라우저에서 쓰는 웨이트 밸런싱 앱입니다. 설치·서버 없이 파일만 올리면 됩니다.

## GitHub Pages로 올리기 (처음 한 번)
1. github.com 로그인 → 오른쪽 위 **+** → **New repository**
2. Repository name: `tbn-vector` (아무 이름 가능) → **Public** 선택 → **Create repository**
3. 새 저장소 화면에서 **uploading an existing file** 클릭 → 이 폴더의 파일 7개(index.html, manifest.webmanifest, sw.js, icon.svg, icon-180.png, icon-192.png, icon-512.png)를 끌어다 놓기 → **Commit changes**
4. 저장소 **Settings → Pages** → Source: **Deploy from a branch**, Branch: **main / (root)** → **Save**
5. 1~2분 뒤 `https://<내아이디>.github.io/tbn-vector/` 로 접속

휴대폰에서 열고 **홈 화면에 추가**하면 앱처럼 쓸 수 있고, 한 번 연 뒤에는 오프라인에서도 열립니다
(엑셀 불러오기/내보내기는 인터넷 필요).

## 주의
- 측정 데이터는 서버가 아니라 **각 기기의 브라우저**에 저장됩니다. 저장소(Public)에는 데이터가 올라가지 않습니다.
- 기기 변경·브라우저 데이터 삭제 전에는 메뉴 → **백업 파일 저장(.json)** 을 해 두세요.
- 수정본을 올릴 때는 index.html만 다시 업로드(덮어쓰기)하면 됩니다.

## 계산 기준 (엑셀과 동일)
- 위상 0° = 12시, 반시계(CCW) 증가 (VEC수식: x = −A·sinφ, y = A·cosφ). 메뉴에서 시계 방향 표시로 바꿀 수 있음(계산 결과는 동일).
- 감도 = (후 측정 − 전 측정) ÷ (웨이트 g/100) → ㎛/100g, 위상 = Δ위상 − 부착각
- 예상 진동 = 시작 측정 + Σ 감도 × (웨이트/100) ∠(감도 위상 + 부착각) [+ 출력효과(출력 − 시도)]
- 최적 웨이트 = 선택한 베어링·방향 잔류진동 제곱합 최소(최소자승, 평면 1~3개)
