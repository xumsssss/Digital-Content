# Tasting Memory — GitHub Pages 배포 파일

## 업로드 방법
1. 이 ZIP을 압축 해제합니다.
2. GitHub 저장소의 최상위(root)에 `index.html`, `assets` 폴더, `.nojekyll` 파일을 함께 업로드합니다.
3. `index.html`만 따로 업로드하거나 `assets` 폴더 이름/위치를 변경하지 마세요.
4. 저장소의 **Settings → Pages**에서 배포 소스를 선택하고 저장합니다.
5. 배포된 사이트를 새로고침할 때는 브라우저 캐시를 비우거나 강력 새로고침(Ctrl/Cmd + Shift + R)을 해보세요.

## 파일 구조
- `index.html` : 메인 사이트
- `assets/` : 이미지, GIF, GLB 3D 모델 및 UI 디자인 리소스
- `.nojekyll` : GitHub Pages가 에셋 폴더를 그대로 제공하도록 하는 설정 파일

모든 에셋 경로는 저장소 루트 기준의 상대 경로(`./assets/...`)로 맞춰져 있어,
`https://계정명.github.io/저장소명/` 형태의 프로젝트 페이지에서도 동작하도록 구성했습니다.
