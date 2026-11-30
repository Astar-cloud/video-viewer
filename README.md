# Video Viewer 2.0

YouTube 검색 및 재생, YouTube 링크 재생, 로컬 동영상 파일 재생을 제공하는 정적 웹페이지입니다.

## GitHub Pages 배포

1. GitHub에서 새 **Public** 저장소를 만듭니다. 예: `video-viewer`
2. 이 폴더 안의 `index.html`, `.nojekyll`, `README.md`를 저장소 최상위(root)에 업로드합니다.
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Build and deployment → Source**에서 **Deploy from a branch**를 선택합니다.
5. Branch는 `main`, Folder는 `/(root)`를 선택하고 **Save**를 누릅니다.
6. 배포가 완료되면 `https://깃허브사용자명.github.io/video-viewer/` 형식의 주소로 접속합니다.

## YouTube 검색 설정

검색 기능에는 Google Cloud에서 발급한 YouTube Data API v3 키가 필요합니다. 페이지의 API 키 입력란에 직접 입력하세요. 공용 컴퓨터에서는 브라우저 저장 옵션을 사용하지 않는 것을 권장합니다.

API 키를 사용할 때는 Google Cloud Console에서 YouTube Data API v3만 허용하고, 웹사이트 리퍼러 제한을 설정하세요. GitHub Pages 프로젝트 사이트라면 보통 `https://깃허브사용자명.github.io/*` 형태로 제한할 수 있습니다.

## 참고

- 이 페이지는 GitHub Pages에 올리는 정적 사이트입니다. 서버나 프록시를 제공하지 않습니다.
- YouTube 영상 재생 여부는 영상 소유자의 임베드 허용 설정, 지역 및 네트워크 정책에 따라 달라질 수 있습니다.
- 이 페이지는 학교나 조직의 네트워크 차단 정책을 우회하지 않습니다.
