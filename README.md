# VIRO_WINAPP-releases
VIRO Windows app update feed (installer, blockmap, latest.yml only). Source is private.

## 서명과 게시

사용자가 Actions → Sign and publish → Run workflow에서 `main`을 선택한다.
`channel`, `version`(v 제외), `commit`(앱 저장소의 40자리 커밋 SHA)을 입력한다.
승인자는 태그와 커밋, 채널을 대조한 뒤 환경 `release`에서 승인한다.

- `staging`은 `X.Y.Z-rc.N`, `production`은 `X.Y.Z`다. 앱 태그 `v<version>`이 필요하다.
- `test`는 앱 main 이력의 `X.Y.Z-dev`로 staging 설치 파일을 만든다. 초안 `workflow-test`에만 올린다. 초안을 공개하지 않는다. 실행 로그와 1일 보관 artifact는 공개된다.

에이전트 권한 교체 후에는 앱 저장소의 `.local-context`에 수정 패치를 만든다. 사용자가 이 저장소에 적용한다.
