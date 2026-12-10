# 청년부 워십 안무 연습실 (Worship Choreo Practice)

원본 워십 안무 영상을 파트별로 쪼개서 **구간 무한 반복(A-B 루프), 3-2-1 카운트다운, 느린 배속(0.25x~1.25x), 좌우 반전(거울 모드), 메인 댄서(중앙) 확대/크롭**으로 집중 연습할 수 있는 모바일·PC 웹 앱입니다.

## 웹 앱 주소
- https://oshmos.github.io/worship-choreo-practice/

## 추후 새 워십 안무 영상 추가하는 방법
1. 영상을 `videos/` 폴더에 추가합니다 (모바일 스트리밍 최적화를 위해 H.264 MP4 + `faststart` 권장).
2. `data/songs.json` 의 `songs` 배열에 새 곡 항목과 구간(`sections`)을 추가합니다.
   - 웹 앱 내 **`+ 로컬 영상 임시 연습`** 으로 새 영상을 먼저 열어 구간을 잡은 뒤 **`JSON 복사`** 기능을 쓰면 `data/songs.json` 에 바로 붙여넣을 수 있습니다.
3. 변경 사항을 `main` 브랜치에 push하면 GitHub Pages에 자동 반영됩니다.
