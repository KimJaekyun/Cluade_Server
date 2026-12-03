# Jenkins CI/CD 설정 (GitLab)

GitLab `main` 푸시 → (웹훅) → Jenkins 잡 `mygame_1945` (`/Jenkinsfile`) → 서버 `.env` 복사 → `docker compose build`(문법 검사 포함) → `docker compose up -d` → `/api/health` 확인.

Jenkins는 컨테이너로 돌며 호스트의 `/var/run/docker.sock`을 쓴다(치과기록 `dentalHistory` 잡과 같은 방식). 그래서 SSH 키나 서버 쪽 배포 스크립트가 필요 없다.
- compose 프로젝트 이름은 `shooter1945`: 기존에 `/srv/doc-util/game-1945/shooter1945`에서 띄운 `game_1945` 컨테이너를 그대로 교체한다.
- 비밀 값은 서버의 `/srv/doc-util/game-1945/shooter1945/server/.env`에만 있다. 빌드 중에만 작업 폴더로 복사하고 끝나면 지운다.
- 문법 오류가 있으면 Build 단계에서 멈추고 기존 컨테이너는 그대로 유지된다.

## 1. GitLab 저장소
GitLab(`https://gitlab.kjkwiner.shop`)에 프로젝트를 만들고 코드를 올린다.
```bash
git remote add gitlab https://gitlab.kjkwiner.shop/kjkwiner/<프로젝트>.git
git push gitlab main
```

## 2. Jenkins 잡 (`mygame_1945`) 설정
Configure →
- **Build Triggers**: `Build when a change is pushed to GitLab` 체크 → 고급 → **Secret token** `Generate` (값을 복사해 둔다). 표시되는 webhook URL은 `https://jenkins.kjkwiner.shop/project/mygame_1945`
- **Pipeline**: `Pipeline script from SCM` → SCM `Git`
  - Repository URL: 1번의 GitLab 저장소 주소
  - Credentials: 비공개 저장소면 GitLab 계정(또는 Deploy token) 자격 증명 선택
  - Branch Specifier: `*/main`
  - Script Path: `Jenkinsfile`

## 3. GitLab 웹훅
GitLab 프로젝트 → Settings → Webhooks → Add new webhook
- URL: `https://jenkins.kjkwiner.shop/project/mygame_1945`
- Secret token: 2번에서 만든 값
- Trigger: **Push events** (브랜치 `main`)
- 저장 후 `Test` → `Push events` 로 Jenkins 빌드가 시작되는지 확인

## 확인
- Jenkins에서 `Build Now` → 로그 끝에 `서버 정상 응답`이 나오면 완료.
- 이전 SSH 방식 파일(`deploy-game-1945.sh`, 서버의 `game1945-deploy` 키)은 더 쓰지 않는다.
