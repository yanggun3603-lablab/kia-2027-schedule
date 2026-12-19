# 배포 메모 (2026-12-19)

- 대상: 공개 저장소 `kia-2027-schedule` → https://yanggun3603-lablab.github.io/kia-2027-schedule/
- 저장소: https://github.com/yanggun3603-lablab/kia-2027-schedule (public)
- Pickle의 GitHub 연결에 저장소 생성·Pages 설정 권한이 없어서(403), 저장소는 사용자가 직접 만들었고
  GitHub Pages는 **`gh-pages` 브랜치를 푸시하니 자동 활성화**됐습니다(소스: `gh-pages` / root, legacy 빌드, HTTPS 강제).
- 그래서 배포 스크립트 `work/kia_2027_deploy.sh`는 `HEAD:main` 과 `HEAD:gh-pages` 를 **둘 다** 푸시합니다.
  사이트에 실제로 반영되는 브랜치는 `gh-pages` 이므로, 손으로 고칠 때도 `gh-pages` 를 함께 밀어야 합니다.
- 대안(기존 공개 저장소 하위 폴더): `sh work/kia_2027_deploy.sh study-coach-mvp` → https://yanggun3603-lablab.github.io/study-coach-mvp/kia-2027-schedule/ (현재는 미사용)
