# VIRO_WINAPP-releases
VIRO Windows app update feed (installer, blockmap, latest.yml only). Source is private.

## 서명과 게시

사용자가 대화에서 출시를 승인하면 출시 작업 총괄이 사용자 브라우저 세션으로 Actions → Sign and publish → Run workflow에서 `main`을 선택한다.
`channel`, `version`(v 제외), `commit`(앱 저장소의 40자리 커밋 SHA)을 입력한다.
출시 작업 총괄은 태그와 커밋, 채널을 사용자가 승인한 출시와 대조한 뒤 환경 `release`의 승인 버튼을 누른다(앱 저장소 결정 3460-Q8=1).

- `staging`은 `X.Y.Z-rc.N`, `production`은 `X.Y.Z`다. 앱 태그 `v<version>`이 필요하다.
- `test`는 앱 main 이력의 `X.Y.Z-dev`로 staging 설치 파일을 만든다. 초안 `workflow-test`에만 올린다. 초안을 공개하지 않는다. 실행 로그와 1일 보관 artifact는 공개된다.

이 저장소의 변경은 사용자 브라우저 세션으로 만든 브랜치와 PR로 하고, 앱 저장소의 병합 관문을 거쳐 병합한다.
