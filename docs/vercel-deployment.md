# Vercel 배포

[복지문턱](https://bokji-munteok.vercel.app/)과 [내 복지 찾기](https://bokji-munteok.vercel.app/find)는 Vercel에서 직접 실행합니다. [Streamlit Community Cloud](streamlit-deployment.md)도 기존 주소로 운영합니다.

## 실행 환경

- Vercel 프로젝트: `dohyng/bokji-munteok`
- Framework Preset: `Container`
- 실행 지역: `vercel.json`의 `icn1`(서울)
- 실행 파일: 저장소 루트 `Dockerfile`
- 실행 명령: `python -m streamlit run app.py --server.address=0.0.0.0 --server.port=80 --server.headless=true`
- `.dockerignore`·`.vercelignore`로 로컬 인증 파일·환경 파일 제외

## 자동 배포와 재실행

`main`에 변경이 들어오면 [Vercel Production Deployment](https://github.com/BOKJI-MUNTEOK/bokji-munteok/actions/workflows/deploy-vercel.yml)가 Python 3.12 테스트를 실행합니다. 통과하면 Vercel CLI로 운영 환경에 배포합니다. 같은 커밋으로 다시 배포하려면 **Run workflow**에서 `main`을 선택합니다. 중복 배포를 막기 위해 `vercel.json`의 `git.deploymentEnabled`는 `false`로 유지합니다.

- GitHub Actions에서 `VERCEL_TOKEN`은 Secret으로 관리합니다. 워크플로의 `VERCEL_ORG_ID`와 `VERCEL_PROJECT_ID`가 배포 대상을 지정합니다.
- Vercel Production 환경에 `MONGODB_URI`를 비밀값으로 등록하고 `MONGODB_DATABASE=bokji_munteok`을 설정합니다. AI 상담에는 `LLM_API_KEY`, 주소 검색에는 `JUSO_API_KEY`가 필요합니다.
- 복지 데이터는 [Welfare Data Sync](https://github.com/BOKJI-MUNTEOK/bokji-munteok/actions/workflows/sync-welfare.yml)를 직접 실행할 때만 수집합니다. 두 사이트는 MongoDB에서 마지막 저장 자료를 읽습니다.

## 배포 확인

운영 주소의 `/_stcore/health` 응답과 홈·내 복지 찾기의 실제 데이터 표시를 확인합니다. 배포가 실패하면 GitHub Actions의 테스트 결과와 Vercel 빌드 로그를 확인합니다.

Vercel에서 Streamlit을 실행하면 CPU·메모리 사용량과 장시간 WebSocket 연결이 함수 사용량에 반영됩니다. 함수 실행 시간이나 다른 인스턴스로의 재연결은 입력 세션과 메모리의 다운로드 파일에 영향을 줄 수 있습니다. 기존 팀의 사용량을 소모한 상태에서 코드 최적화만 적용한다고 이미 사용한 한도가 초기화되는 것은 아닙니다.

공식 자료: [Container Runtime](https://vercel.com/docs/functions/runtimes/container), [Functions 사용량](https://vercel.com/docs/functions/usage-and-pricing), [WebSockets](https://vercel.com/docs/functions/websockets), [Streamlit 서버 구조](https://docs.streamlit.io/develop/concepts/architecture/architecture).
