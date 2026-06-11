# CLAUDE.md

이 파일은 Claude Code (claude.ai/code)가 이 저장소에서 작업할 때 참고하는 가이드입니다.

## 프로젝트 개요

웹 클라이언트의 CORS 제한을 우회하기 위한 최소한의 Vercel 서버리스 프록시입니다. 빌드 단계, 의존성, 테스트 없이 소스 파일 하나로 구성됩니다.

## 아키텍처

**단일 진입점**: `kamis-proxy/api/proxy.js`

이 파일은 Vercel 호환 `handler(req, res)` 함수를 export합니다. 디렉토리 구조(`kamis-proxy/` 폴더 안의 `api/proxy.js`)는 Vercel의 파일 시스템 라우팅 규칙을 따르며, `api/` 파일이 자동으로 서버리스 함수 엔드포인트가 됩니다.

**요청 흐름**:
1. 클라이언트가 `GET /api/proxy?url=<TARGET_URL>` 호출
2. 핸들러가 모든 응답에 허용적인 CORS 헤더 설정
3. OPTIONS 프리플라이트 요청은 즉시 200으로 응답
4. `url` 쿼리 파라미터를 서버 측에서 네이티브 `fetch()`로 요청
5. 응답 본문을 평문(plain text)으로 클라이언트에 전달

**package.json, 빌드 도구, 린터, 테스트 없음** — 파일 그대로 배포됩니다.

## 배포

연결된 Vercel 프로젝트에 push하면 배포됩니다. Vercel이 `api/proxy.js`를 자동으로 감지하여 `GET /api/proxy`로 라우팅합니다.

런타임 요구사항: Node.js 18 이상 (네이티브 `fetch()` 사용).

## 주요 제약사항

- `url` 쿼리 파라미터는 **필수**이며, 없으면 `400` 반환.
- 모든 HTTP 메서드(GET, POST, PUT, PATCH, DELETE)가 프록시됨; OPTIONS는 로컬에서 처리.
- 프록시는 원본 클라이언트의 요청 헤더와 바디를 전달하지 않고 URL만 전달.
- 에러 메시지는 한국어(`'URL 파라미터가 없습니다.'`, `'프록시 서버 통신 에러'`)로 유지.
