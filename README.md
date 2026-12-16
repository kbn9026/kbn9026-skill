# kbn9026 Skills

Codex와 Claude Code에서 업무별로 골라 설치할 수 있는 스킬 모음입니다. 두 환경이 같은 스킬 본문과 참고 문서를 사용합니다.

| 스킬 | 하는 일 |
| --- | --- |
| [korean-grant-planning](plugins/korean-grant-planning/README.md) | 한국 지원사업 공고와 회사 증빙을 읽어 신청 자격을 브리핑하고, 과제 후보를 비교해 지정 양식에 맞춘 검토용 초안을 작성합니다. |

## 설치

### Codex

```sh
codex plugin marketplace add kbn9026/kbn9026-skill
codex plugin add korean-grant-planning@kbn9026-skill
```

설치 후 새 세션에서 `$korean-grant-planning`을 선택합니다. 데스크톱에서는 플러그인 디렉터리에서 **kbn9026 Skills** 카탈로그를 선택할 수도 있습니다. [Codex 플러그인 설치·구성](https://developers.openai.com/plugins/build/plugins)

### Claude Code

```sh
claude plugin marketplace add kbn9026/kbn9026-skill
claude plugin install korean-grant-planning@kbn9026-skill
```

새 세션에서 `/korean-grant-planning:korean-grant-planning`을 실행합니다. [Claude Code 마켓플레이스 안내](https://code.claude.com/docs/en/plugins/create-marketplace)

## 스킬을 추가할 때

`plugins/<플러그인>/skills/<스킬>/SKILL.md` 아래에 스킬과 참고 문서를 둡니다. 플러그인 디렉터리에 Codex와 Claude Code의 매니페스트를 두고, 두 마켓플레이스에 동일한 플러그인 경로를 등록합니다. 필요한 도구·연결과 연결이 없을 때 제공할 수 있는 결과는 각 플러그인의 README에 적습니다.
