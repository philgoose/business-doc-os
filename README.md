# Business Doc OS / ProDoc Engine

문서 양식·작성·미리보기·로컬 저장 기능을 포함한 React 기반 웹앱입니다. 실제 파일 제목은 ProDoc Engine입니다.

- `index.html`: React·Babel·Tailwind CDN 기반 단일 HTML
- 브라우저에서 열어 새 문서 작성, 미리보기, 저장 기능 확인
- 원본의 특정 기업 표기를 일반 템플릿 표기로 바꾸고 실습용 안내를 추가했습니다.

브라우저 저장소는 암호화나 조직별 권한 통제를 제공하지 않습니다. 실제 고객·회사·비밀 데이터를 입력하지 마세요. 기존 문서 라이브러리와 저장 키는 변경하지 않습니다. CDN 로딩 및 JSX 실행 검증은 별도 필요합니다.

## 2026-12-28 · 사용자 중심 개선

업무 보고서와 협조 요청을 구조적으로 작성합니다.

**[사용 안내 및 직접 검수 도구 열기](guide.html)** — 단계별 시나리오, 검수 체크리스트, 검수 TXT 내려받기.

### 실제 사용 흐름
1. 가상 프로젝트 선택
2. 양식의 목적·담당·기한 구성
3. 초안 검수
4. 출력

### 검수할 항목
- [ ] 입력 변경이 미리보기에 반영되는지
- [ ] 특수문자·줄바꿈
- [ ] PDF 인쇄 확인

### 사용 범위
고객·회사 원본 자료와 비밀정보를 넣지 않습니다.

### UI/UX 참고 자료
- [Primer CSS](https://github.com/primer/css) — 디자인 토큰과 명확한 컨트롤 계층 참고 (MIT).
- [Tabler](https://github.com/tabler/tabler) — 반응형 대시보드·카드·상태 표시 패턴 참고.
- [W3C WCAG 2.2: Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible), [Target Size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum) — 키보드 초점과 조작 대상 크기 참고.

위 자료의 설계 원칙만 참고하여 자체 코드를 작성했으며 원본 UI·이미지·라이브러리 코드의 복제나 새로운 외부 의존성 추가는 하지 않았습니다.

