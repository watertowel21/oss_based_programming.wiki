# 문제 해결

## 대시보드가 로딩되지 않을 때

1. `http://localhost:3000`을 새로고침합니다.
2. 저장소 이름이 `owner/name` 형식인지 확인합니다.
3. 브라우저 개발자 도구에서 GitHub API 오류를 확인합니다.
4. 공개 API 요청 제한에 도달했다면 읽기 전용 `REACT_APP_GITHUB_TOKEN`을 설정합니다.

## GitHub API 403 오류

GitHub 공개 API의 요청 제한에 도달했을 가능성이 있습니다.

PowerShell에서 읽기 전용 토큰을 설정한 뒤 개발 서버를 다시 시작합니다.

```powershell
$env:REACT_APP_GITHUB_TOKEN="github_pat_..."
npm start