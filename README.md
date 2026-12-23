# r — 핫딜 단축·OG 리다이렉터

`https://daily-hotdeal.github.io/r/<id>/` 형태의 초경량 정적 리다이렉터.

- `r/<id>/index.html` 하나가 한 딜입니다.
- 카카오톡 스크랩봇용 `og:title`(상품명)·`og:description`(할인가)·`og:image`(상품 썸네일) 정적 메타를 `<head>`에 두고,
  `meta refresh` + `location.replace()` 로 `influencers.coupang.com/s/daily_hotdeal?track=…` 로 즉시 이동합니다.
- 페이지 생성은 `scheduled-actions/⚡-미노-2번방-실시간-알림-미러링/make_shortlink.py` 사용:

```bash
python3 make_shortlink.py --id 1223seol \
  --title "상품명" --price "7,620원" --image "https://.../thumb.jpg" \
  --target "https://influencers.coupang.com/s/daily_hotdeal?track=..."
```

- `--host-image` 를 붙이면 이미지를 `<id>/thumb.jpg` 로 복사해 GitHub Pages URL을 `og:image`로 씁니다.
- `main` 브랜치 루트, GitHub Pages (legacy build) 배포. 자세한 내용은 위 스크립트 상단 주석 참고.
