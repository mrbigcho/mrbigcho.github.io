# mrbigcho.github.io

GitHub Pages user-page. 도메인 root 가 필요한 파일을 호스팅한다.

## 현재 게시 파일

- **`app-ads.txt`** — Final Whistle AdMob publisher 검증 (`pub-2518525974316553`)
- **`index.html`** — 빈 랜딩 페이지

## 배포

GitHub 에 `mrbigcho.github.io` 라는 이름의 public 저장소를 만들고 push 하면 자동 배포된다.

```bash
git init
git add .
git commit -m "init: app-ads.txt + landing"
gh repo create mrbigcho.github.io --public --source=. --push
```

배포 확인:
- https://mrbigcho.github.io/app-ads.txt
- https://mrbigcho.github.io/

크롤링 시점:
- AdMob 콘솔 → 앱 → "앱 ads.txt 상태" 가 24~48시간 내 "확인됨" 으로 갱신
