# pi-pr-review-toolkit

[English](README.md) | **한국어**

> 이 저장소의 코드는 AI가 생성했으며 사람이 검토하지 않았습니다.

![AI generated, not reviewed by a human](https://img.shields.io/badge/AI%20generated-not%20reviewed%20by%20a%20human-orange)

Claude Code의 [pr-review-toolkit](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pr-review-toolkit) 리뷰 에이전트와 `/review-pr` 명령을 [Pi](https://github.com/earendil-works/pi)와 [pi-subagents](https://pi.dev/packages/pi-subagents)에서 쓸 수 있게 묶은 패키지입니다.

코드는 없습니다. 에이전트 정의, 프롬프트 템플릿 하나, 문서만 들어 있습니다.

| 에이전트 | 보는 것 | 결과 |
|---|---|---|
| `code-reviewer` | AGENTS.md/CLAUDE.md 준수, 버그, 코드 품질 | 신뢰도 80 이상인 지적 (Critical 90-100, Important 80-89) |
| `silent-failure-hunter` | 삼켜진 오류, 범위가 넓은 catch, 근거 없는 fallback | CRITICAL / HIGH / MEDIUM, 숨겨지는 오류와 수정안 포함 |
| `pr-test-analyzer` | 동작 기준 테스트 커버리지와 테스트 품질 | 1-10점으로 매긴 공백 |
| `comment-analyzer` | 주석의 정확성, 낡은 주석 | 심각한 문제, 개선할 점, 지울 주석 |
| `type-design-analyzer` | 타입 불변식과 캡슐화 | 네 항목 각각 1-10점 |
| `code-simplifier` | 동작을 유지한 채 명확성과 일관성 개선 | 지정한 범위의 **파일을 직접 수정** |

리뷰어 5개는 읽기 전용입니다. 파일을 고치는 에이전트는 `code-simplifier`뿐이고, 요청했을 때만 실행됩니다.

## 요구 사항

- Pi 1.2.0 이상. pi-subagents가 요구하는 최소 버전입니다 (pi-coding-agent 1.5.2에서 확인).
- [pi-subagents](https://pi.dev/packages/pi-subagents) 0.84.0 이상 (0.84.0과 0.88.1에서 확인). 먼저 설치합니다.

  ```bash
  pi install npm:pi-subagents
  ```

pi-subagents는 사용자 수준에서 한 번 설치하는 확장입니다. 이 패키지에 포함되어 있지 않고, 대신 설치해 주지도 않습니다.

**어떤 pi-subagents인가.** Nico Bailon의 스코프 없는 npm 패키지 `pi-subagents`([nicobailon/pi-subagents](https://github.com/nicobailon/pi-subagents))를 말합니다. `@tintinweb/pi-subagents`처럼 이름이 비슷한 Pi 패키지가 여럿 있지만 서로 다른 확장이고, 이 패키지는 그것들을 지원하지 않습니다. 여기 있는 에이전트는 pi-subagents의 에이전트 형식을 쓰고, 매니페스트의 `pi.subagents.agents` 키로 등록되며, `/review-pr`는 pi-subagents의 `subagent` 도구를 호출하기 때문입니다.

## 설치

GitHub에서 설치합니다.

```bash
pi install git:github.com/cardmage/pi-pr-review-toolkit
```

아직 npm에는 올라가 있지 않습니다. 배포된 뒤에는 이렇게도 설치할 수 있습니다.

```bash
pi install npm:pi-pr-review-toolkit
```

로컬 체크아웃에서 설치할 수도 있습니다. Pi가 그 자리에서 읽으므로, 파일을 고친 뒤 `/reload`하면 반영됩니다.

```bash
pi install ./pi-pr-review-toolkit
```

에이전트가 등록됐는지는 `/subagents`로 확인합니다. 에이전트에게 `subagent({ action: "list" })`를 실행하라고 해도 됩니다. 에이전트 6개가 source `package`로 보여야 합니다.

## 사용법

`/review-pr` 프롬프트 템플릿으로 실행합니다. upstream의 `/review-pr` 명령을 Pi와 pi-subagents의 `subagent` 도구에 맞게 고쳐 쓴 것입니다. Claude Code와 마찬가지로, 입력한 인자가 `$ARGUMENTS` 자리에 들어갑니다.

| 입력 | 실행되는 것 |
|---|---|
| `/review-pr` | 변경에 해당하는 리뷰어 전부 (읽기 전용) |
| `/review-pr tests errors` | `pr-test-analyzer`와 `silent-failure-hunter`만 |
| `/review-pr comments` | `comment-analyzer`만 |
| `/review-pr simplify` | `code-simplifier` (파일 수정) |
| `/review-pr all parallel` | 해당하는 리뷰어 전부를 동시에 |
| `/review-pr code errors main..HEAD` | `main..HEAD` 커밋에 대해 `code-reviewer`와 `silent-failure-hunter` |

관점은 `code`, `errors`, `tests`, `comments`, `types`, `simplify`, `all`(기본값)입니다. `all`은 읽기 전용 리뷰어 5개 중 변경에 해당하는 것을 뜻합니다.

- **`parallel`.** 기본은 에이전트를 하나씩 차례로 실행합니다. `parallel`을 붙이면 리뷰어들이 pi-subagents의 `parallel` 워크플로로 함께 실행됩니다.
- **`simplify`.** `code-simplifier`는 파일을 고치므로 `simplify`를 지정했을 때만 실행됩니다. `all`에도, 병렬 묶음에도 들어가지 않습니다. 다른 관점과 함께 지정하면 리뷰어가 끝난 뒤 혼자 실행됩니다.

**범위.** 기본으로는 작업 트리의 변경(`git status`, `git diff`, `git diff --cached`)을 리뷰합니다. 변경이 없으면 `gh pr view`로 현재 브랜치의 PR을 찾아 그것을 리뷰합니다. 다른 것을 리뷰하려면 인자에 커밋 범위, 기준 ref, PR 번호, 경로를 적습니다. 예: `/review-pr all parallel main..HEAD`.

**결과.** Critical, Important, Suggestions, Strengths, Recommended Action으로 구성된 `# PR Review Summary`가 나옵니다. 지적마다 에이전트 이름과 `file:line`이 붙습니다.

에이전트 하나만 직접 부를 수도 있습니다. 예: "커밋하지 않은 변경에 silent-failure-hunter를 실행해 줘".

## pi-subagents 자체 리뷰 명령과의 관계

pi-subagents에는 자체 리뷰 기능이 있습니다. 이 패키지는 그것을 대체하거나 바꾸지 않고, 명령과 에이전트 이름도 겹치지 않습니다. 그래서 한 세션에서 둘 다 쓸 수 있습니다.

| | 이 패키지 | pi-subagents |
|---|---|---|
| 명령 | `/review-pr` | `/parallel-review`, `/review-loop` |
| 에이전트 | 위의 에이전트 6개 | 내장 `reviewer` (`/review-loop`에서는 `worker`도) |
| 리뷰 관점 | 고정된 관점, 에이전트마다 체크리스트 하나 | 변경마다 그때그때 정하는 관점 |
| 결과 | PR Review Summary: Critical, Important, Suggestions | P0/P1/P2 지적과 merge verdict |
| 수정 | `simplify`를 요청했을 때 `code-simplifier`만 | `autofix`, 또는 `/review-loop`의 worker |

`/review-pr all parallel`은 `/parallel-review`가 아닙니다. 이 패키지의 에이전트를 동시에 실행하고, 결과 형식도 `/review-pr`의 것을 그대로 씁니다. 템플릿에는 이 명령에서 `/parallel-review`, `/review-loop`, `review` named workflow, 내장 `reviewer`를 쓰지 말라는 지시가 들어 있습니다.

## 권장 모델 설정

에이전트에 모델이 고정되어 있지 않으므로 서브에이전트 기본값을 따릅니다(`subagents.defaultModel`, 없으면 세션 모델). upstream은 `code-reviewer`와 `code-simplifier`에 Opus를 쓰고 나머지는 메인 모델을 물려받습니다. 비슷하게 맞추려면 `~/.pi/agent/settings.json`(또는 프로젝트의 `.pi/settings.json`)에 override를 넣습니다.

```json
{
  "subagents": {
    "agentOverrides": {
      "code-reviewer":         { "model": "<strong-model>" },
      "code-simplifier":       { "model": "<strong-model>" },
      "silent-failure-hunter": { "model": "<standard-model>" },
      "pr-test-analyzer":      { "model": "<standard-model>" },
      "comment-analyzer":      { "model": "<standard-model>" },
      "type-design-analyzer":  { "model": "<standard-model>" }
    }
  }
}
```

모델 id는 레지스트리에 있는 것(`provider/id` 또는 `id`)을 씁니다. `opus` 같은 Claude Code 별칭은 Pi에서 해석되지 않습니다. 적용 결과는 `/subagents-models`로 확인합니다. 모든 에이전트가 `thinking: high`로 설정되어 있으며, 낮추려면 같은 방식으로 `thinking`을 override합니다.

그 밖에 쓸 만한 override(`agentOverrides.<name>`)입니다.

- `"disabled": true`: 에이전트를 숨깁니다.
- `"advertise": true`: 에이전트를 부모의 시스템 프롬프트에 올립니다. `/review-pr` 없이도 부모가 골라 쓸 수 있습니다.

## 에이전트 고쳐 쓰기

같은 이름의 사용자 에이전트(`~/.pi/agent/agents/`)나 프로젝트 에이전트(`.pi/agents/`)가 있으면 패키지의 것을 대신합니다. 패키지의 프롬프트에서 시작하려면 이렇게 꺼냅니다.

```text
subagent({ action: "eject", agent: "code-reviewer" })
```

## Claude Code와 다른 점

- **명령 이름:** `/pr-review-toolkit:review-pr`가 아니라 `/review-pr`입니다.
- **모델:** 프론트매터에 모델이 없습니다. Claude Code 별칭(`opus`, `inherit`)은 쓰지 않습니다. `agentOverrides`로 설정합니다.
- **호출:** 에이전트가 부모에게 광고되지 않고, Pi가 먼저 알아서 띄우지도 않습니다. `/review-pr`를 쓰거나 에이전트 이름을 지정해 요청합니다.
- **프로젝트 지침:** 에이전트는 프로젝트의 AGENTS.md/CLAUDE.md를 받습니다(`inheritProjectContext: true`). 프롬프트에 나오는 "CLAUDE.md"는 AGENTS.md도 가리킵니다.
- **도구:** 리뷰어는 `read, grep, find, ls, bash`를 받고, `code-simplifier`는 여기에 `edit, write`가 더해집니다. 리뷰어에게는 bash를 읽기 전용으로 쓰라고 지시합니다. 이것은 지시일 뿐 샌드박스가 아닙니다.
- **병렬 실행:** `parallel`은 Claude Code의 Task 도구 대신 pi-subagents의 `parallel` 워크플로를 씁니다.
- **`simplify`:** `code-simplifier`는 `simplify`를 지정했을 때만 실행됩니다. upstream은 이것을 "리뷰 통과 후" 단계로 적어 두었지만, 여기서는 `/review-pr`만 입력했을 때 파일을 고치는 일이 없습니다.
- **프롬프트 패치 (P1-P6):** `silent-failure-hunter`의 특정 프로젝트 규칙(Sentry, Statsig, `errorIds.ts`)과 `code-simplifier`에 박혀 있던 TypeScript/React 스타일을 "프로젝트 자체 관례를 따른다"로 바꿨습니다. `code-reviewer`는 기본으로 staged 변경도 리뷰합니다. `/review-pr`는 pi-subagents용으로 고쳐 썼고 pi-subagents 자체 리뷰 흐름과 섞이지 않게 했습니다. 전체 목록은 [NOTICE](NOTICE)에 있습니다.

## 문제 해결

- **부모가 서브에이전트 실행을 거부한다.** `/review-pr`에는 이 명령을 실행하는 것이 리뷰 에이전트를 띄워 달라는 요청이라고 적혀 있습니다. 그래도 거부하면 AGENTS.md에 "/review-pr may launch its review subagents." 같은 줄을 추가합니다.
- **`subagent` 도구가 없다.** 새 세션은 pi-subagents의 `subagents_enable` 로더만 가진 채 시작할 수 있습니다. 부모가 그것을 호출하면 다음 요청부터 `subagent`를 쓸 수 있으므로, 첫 실행이 거기서 멈췄다면 `/review-pr`를 다시 실행합니다. pi-subagents를 설치하기 전에 기록된 세션이라면 [pi-subagents 설정 문서](https://github.com/nicobailon/pi-subagents/blob/main/docs/configuration.md)의 `toolActivation`을 봅니다.
- **Windows Git Bash에서 `pi -p "/review-pr ..."`가 제대로 동작하지 않는다.** Git Bash가 맨 앞의 `/review-pr`를 Windows 경로로 바꾼 뒤 Pi에 넘깁니다. PowerShell에서 실행하거나 명령 앞에 `MSYS_NO_PATHCONV=1`을 붙입니다.
- **결과에 P0/P1/P2나 merge verdict가 나온다.** 부모가 이 명령 대신 pi-subagents의 `/parallel-review`를 따른 것입니다. 관점을 명시해서 `/review-pr`를 다시 실행합니다. 예: `/review-pr code errors parallel`.
- **`Unknown agent`가 나오거나 에이전트가 보이지 않는다.** `/reload`를 실행합니다. `subagent({ action: "doctor" })`가 discovery 문제를 알려 줍니다.
- **모델 해석 오류.** `agentOverrides`에는 `subagent({ action: "models" })`에 나오는 id를 그대로 씁니다.

## 라이선스와 출처

Apache License 2.0입니다. [LICENSE](LICENSE)와 [NOTICE](NOTICE)를 보세요.

에이전트와 `/review-pr` 명령은 [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pr-review-toolkit)에 있는 Anthropic의 pr-review-toolkit, 커밋 `30202c7`에서 파생했습니다. 파생 파일마다 맨 위에 변경 고지가 있습니다. Anthropic의 공식 패키지가 아닙니다.
