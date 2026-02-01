# 모듈 컨텍스트

이 모듈은 "Detail Page Layout Generator" Figma 플러그인을 위한 로직을 포함합니다. AI가 생성한 JSON 레이아웃을 Figma 캔버스 레이어와 객체로 변환합니다.

- **기본 역할:** JSON-to-Canvas 렌더링 엔진.
- **주요 파일:** `code.js` (샌드박스 로직), `ui.html` (플러그인 UI/프런트엔드).

# 기술 스택 및 제약 사항

- **Figma Plugin API:** `code.js` 내에서 `figma` 전역 객체에 접근.
- **UI 통신:** `figma.ui.postMessage` 및 `onmessage` 브리지를 사용.
- **제약 사항 (한국어 최적화):**
    - `ui.html` 상단에 `<meta charset="utf-8">` 필수 포함.
    - 한국어 출력 시 폰트 로드 (`figma.loadFontAsync`) 필수 확인.
    - `code.js`와 `ui.html` 간 데이터 전송 시 한글 인코딩 깨짐 주의.
    - 모든 소스 파일은 UTF-8(BOM 없음)로 저장.

# 구현 패턴

- **레이어 생성:** `figma.createFrame()`, `figma.createText()`, `figma.createRectangle()` 사용.
- **텍스트 렌더링:** `characters`를 설정하기 전에 `figma.loadFontAsync()`를 사용하여 폰트를 로드해야 함.
- **JSON 파싱:** `code.js`로 보내기 전에 `ui.html`에서 JSON 구조를 검증.
- **오토 레이아웃:** 스크립트를 통해 가급적 Figma의 오토 레이아웃 기능 활용.

# 테스트 전략

- **수동 테스트:** Figma Desktop에서 "Plugins -> Development -> Hot reload" 또는 "Run Last Plugin" 사용.
- **콘솔 디버깅:** `ui.html` 또는 `code.js`에서 `console.log`를 사용하여 JSON 페이로드와 레이어 계층 구조를 검사.

# 로컬 핵심 원칙 (Golden Rules)

- **Do:** 새 레이아웃 프레임을 생성하기 전에 항상 기존 선택 항목을 확인하십시오.
- **Do:** 조직화를 위해 관련 레이어들을 Frame으로 그룹화하십시오.
- **Don't:** 폰트 패밀리를 하드코딩하지 마십시오. 프로젝트 템플릿에 정의된 표준 폰트를 사용합니다.
- **Don't:** 플러그인 내에서 원본 제품 JSON 구조를 수정하지 마십시오. 플러그인은 순수 렌더러여야 합니다.
