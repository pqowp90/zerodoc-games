# Zerodoc games site

https://games.zerodoc.kr (Cloudflare Workers 정적 자산)

배포: `bunx wrangler@4 deploy` (이 폴더에서)

## 하중 웹 맛보기 (`site/load/`)

https://games.zerodoc.kr/load/ 의 게임 파일은 빌드 산출물이라 git 에 없다 (57 MB). **`site/load/` 없이 배포하면 맛보기가 내려간다**: 배포 전에 있는지 본다.
없으면 gameway 저장소에서 `cargo dist ferro --target web` 으로 만들어 `target/dist/web/ferro/` 를 `site/load/` 로 복사한다.
