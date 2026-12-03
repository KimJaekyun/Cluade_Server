// 1945 SKY STRIKER 배포 파이프라인 (Jenkins 잡: https://jenkins.kjkwiner.shop/job/mygame_1945/)
// GitLab main 푸시 → (웹훅, 잡 설정의 Build Triggers) → 이 파이프라인 실행
// Jenkins는 컨테이너로 돌며 호스트의 /var/run/docker.sock을 쓴다. 그래서 docker compose가 만드는 컨테이너는 호스트에서 뜨고,
// compose 파일 안의 경로·볼륨은 (Jenkins 안이 아니라) 호스트 기준으로 해석된다.
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    environment {
        // 기존에 /srv/doc-util/game-1945/shooter1945 에서 띄운 컨테이너와 같은 compose 프로젝트로 취급해 그대로 교체한다
        COMPOSE_PROJECT_NAME = 'shooter1945'
        // 설정(.env: DB 비밀번호, JWT_SECRET, OpenRouter 키 등)은 저장소에 없고 서버에만 있다. 호스트 절대 경로
        SERVER_ENV_DIR = '/srv/doc-util/game-1945/shooter1945/server'
    }

    stages {
        stage('Prepare') {
            steps {
                sh 'git log -1 --pretty="%h %s (%an)"'
                // 서버의 .env를 작업 폴더로 복사해 compose가 읽게 한다. 끝나면 지운다(post).
                // Jenkins 컨테이너에서는 호스트 파일이 보이지 않으므로, 호스트를 마운트한 임시 컨테이너로 읽는다
                sh '''
                    docker run --rm -u 0 -v "$SERVER_ENV_DIR":/srv:ro --entrypoint cat node:20-alpine /srv/.env > shooter1945/server/.env
                    test -s shooter1945/server/.env
                '''
            }
        }

        stage('Build') {
            steps {
                // Dockerfile 안의 node check.js 가 server.js·web/*.html 문법을 검사한다. 오류가 있으면 여기서 멈추고 기존 컨테이너는 그대로 둔다
                dir('shooter1945') {
                    sh 'docker compose build --pull'
                }
            }
        }

        stage('Deploy') {
            steps {
                dir('shooter1945') {
                    sh 'docker compose up -d --remove-orphans'
                }
            }
        }

        stage('Health check') {
            steps {
                // /api/health 는 DB 연결까지 확인한다. 최대 1분 기다린다
                sh '''
                    for i in $(seq 1 12); do
                        if docker exec game_1945 node -e "fetch('http://localhost:3000/api/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"; then
                            echo "서버 정상 응답"
                            exit 0
                        fi
                        sleep 5
                    done
                    echo "서버가 응답하지 않습니다"
                    docker logs --tail 50 game_1945
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            sh 'rm -f shooter1945/server/.env'
            // 다시 빌드하며 남은 이름 없는 예전 이미지를 정리한다
            sh 'docker image prune -f || true'
        }
    }
}
