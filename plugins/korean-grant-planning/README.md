# korean-grant-planning

한국 지원사업을 준비할 때 공고와 회사 증빙을 검토하고, 신청 자격 브리핑과 과제 후보 비교부터 지정 양식 초안까지 돕습니다. [레포 설치 안내](../../README.md#설치)

Claude Code 세션에서 바로 설치하려면 `/plugin install korean-grant-planning --marketplace kbn9026/kbn9026-skill`을 실행합니다.

## 사용 예시

> 첨부한 공고와 회사 자료로 이 사업을 브리핑하고, 신청 요건과 보유 증빙을 대조해줘. 과제 후보를 비교하고 가장 근거 있는 안으로 지정 양식에 맞춘 초안을 작성해줘. 방향을 바꿀 내용만 물어보고, 세부 공백은 표시해줘.

공고와 증빙을 확인한 뒤 기관이 원하는 결과, 회사의 신청 자격, 접수에 쓸 수 있는 서류부터 보여줍니다. 이후 후보별 고객·성과·실행 조건을 비교하고, 확인이 필요한 부분을 표시한 개조식 원고를 작성합니다. 제공할 수 있는 파일과 기능을 확인하려면 [가상 예제](examples/first-review.md)를 사용합니다.

## 필요한 스킬과 도구

| 항목 | 구분 | 사용하는 범위 |
| --- | --- | --- |
| Codex 또는 Claude Code | 필수 | 두 환경 중 하나에서 실행합니다. 기본 검토에는 읽을 수 있는 공고나 회사 자료가 필요합니다. |
| `office-hours`, `grill-with-docs` | 참고 방식 | 과제 후보 발산과 문서 기반 전제 검증의 방식을 공통 본문에 반영했습니다. 각각 별도 설치나 자동 호출이 필요한 스킬은 아닙니다. |
| `ego-browser` | 선택 도구 | 공고 첨부 열기, 내려받기, 웹 문서 검수에 사용할 수 있습니다. 설치되어 있다면 `ego-browser skill`의 작업 지침을 따릅니다. 사용 가능한 브라우저나 제공된 파일로도 진행할 수 있습니다. [ego Lite](https://lite.ego.app/) |
| Google Drive·Gmail 연결 | 선택 연결 | 사용자가 접근을 허용한 증빙과 첨부파일을 검색할 때 사용합니다. 연결이 없으면 첨부한 자료와 지정한 로컬 파일을 사용합니다. |
| HWP/HWPX 편집기 또는 한컴독스 | 양식 파일 편집 시 필요 | 지정 한글 양식에 쓰고 페이지와 표를 검수하는 데 사용합니다. 편집 도구가 없으면 문항별 원고와 확인사항을 제공합니다. |

사업 진단에는 [gstack office-hours](https://github.com/garrytan/gstack/tree/main/office-hours)를 참고했습니다. 유형별 인터뷰는 [디마툴즈 비즈](https://biz.dima.tools/prompts), 가설 검토는 [business-counselor](https://github.com/sodam-ai/business-counselor), 공고와 양식 연결은 [business-plan-writer](https://github.com/Dayoooun/dayoun-marketplace/tree/main/plugins/business-plan-writer)가 참고 자료입니다.
