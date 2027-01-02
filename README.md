# 다올홈 여행노트 (daoltrip)

다올홈(@daolhome_kr) 유튜브 프로필에 연결하는 무료 여행 링크 모음 1페이지입니다.
공개 주소: https://daolsaju.github.io/daoltrip/

## 링크 바꾸는 방법 (1줄 입력)

`links.json` 하나만 고치면 페이지 버튼·리스트가 바로 바뀝니다.

### 1) 온천 특가 버튼에 새 쿠팡 트래블 링크 넣기

현재 `links.json`의 `hotspring`은 실제 쿠팡 트래블 제휴 링크로 연결돼 있습니다.
다른 링크로 바꿀 때는 `url` 한 줄만 교체합니다.

```json
"hotspring": {
  "url": "https://link.coupang.com/a/새링크",
  "label": "♨️ 이천 테르메덴 특가·예약 확인하기",
  "hint": "쿠팡 트래블에서 이천 테르메덴 특가·예약 가능 여부를 확인해 보세요.",
  "status": "live"
}
```

- `status`가 `"live"`가 되면 버튼이 초록색 진한 버튼으로 바뀌고 `nofollow sponsored`가 붙습니다.
- 링크가 아직 없을 때는 원래 값(티스토리 `https://daol-note.tistory.com` · `"soon"`)을 그대로 두세요.

### 2) 예정 리스트(오사카·다낭·강릉/속초)에 링크 넣기

`upcoming`의 해당 항목에만 `url`을 넣으면 그 줄이 클릭 가능한 링크로 바뀝니다.

```json
"osaka": { "url": "올릴 링크", "label": "보기 →" }
```

## 수정 후 올리기

GitHub 화면에서 `links.json`을 편집(연필 아이콘) → Commit changes.
약 1~2분 뒤 https://daolsaju.github.io/daoltrip/ 에 반영됩니다. (캐시 때문에 최대 10분 정도 늦게 보일 수 있음)

## 구조

- `index.html` — 페이지 전체 (모바일 우선 1페이지)
- `links.json` — 버튼·리스트 링크 설정
- `hero-hotspring.jpg` — 온천 카드 대표 사진 (900×675, 기존 블로그 온천 실사를 경량 JPG로 변환)
- `hero-ski.jpg` — 스키장 카드 대표 사진 (900×675, 실사 참고 이미지를 4:3으로 크롭)
- 기존 `daolsaju/daolsaju.github.io`(다올사주)와 리틀리(`litt.ly/van10443`)는 이 저장소와 무관합니다.
