# Upstream 동기화 절차

이 패키지의 에이전트 6개와 `prompts/review-pr.md`는 upstream
`anthropics/claude-plugins-official`의 `plugins/pr-review-toolkit`에서 가져왔다.
코드 없는 패키지를 유지하기 위해 동기화는 아래 절차를 손으로 따른다(plan D12).

- 현재 기준 커밋: `30202c767cfaf325212b3921ab484f83adaec850` (2026-10-26)
- 기준 커밋이 적힌 곳: 각 파생 파일 맨 위 YAML 주석(`@30202c7`), `NOTICE`, `README.md`, `README.ko.md`, 이 문서
- 마지막 upstream 확인: 2026-11-15, 변경 없음. 저장소 HEAD(`b5b01ac`)의 `plugins/pr-review-toolkit` 트리 해시가 기준 커밋과 같다(`a530148`).
- 마지막 pi-subagents 호환성 확인: 2026-11-15, pi-subagents 0.84.0과 0.88.1, pi-coding-agent 1.5.2 (6절)

## 1. upstream 최신 커밋 확인

```bash
gh api "repos/anthropics/claude-plugins-official/commits?path=plugins/pr-review-toolkit&per_page=5" \
  --jq '.[] | "\(.sha[0:7]) \(.commit.committer.date) \(.commit.message | split("\n")[0])"'
```

맨 위 커밋이 기준 커밋과 같으면 할 일이 없다.

## 2. 바뀐 점 보기

```bash
git clone --filter=blob:none https://github.com/anthropics/claude-plugins-official /tmp/cpo
cd /tmp/cpo
git diff 30202c7..<new> --stat -- plugins/pr-review-toolkit
git diff 30202c7..<new> -- plugins/pr-review-toolkit/agents plugins/pr-review-toolkit/commands plugins/pr-review-toolkit/LICENSE
```

- 에이전트가 새로 생기거나 없어졌으면 이 패키지에 넣을지 따로 정한다.
- `LICENSE`가 바뀌었거나 `NOTICE` 파일이 생겼으면 재배포 조건을 다시 확인한다.
- 프론트매터(`description`, `model`, `color`) 변경은 반영하지 않는다. 우리 프론트매터는 따로 관리한다.

## 3. 바뀐 문단 반영과 패치 재적용

원문을 글자 그대로 유지할 필요는 없다. Pi 환경에 맞게 고쳐도 된다(2026-11-15 결정). 다만 무엇을
바꿨는지는 `NOTICE`와 아래 표에 남긴다.

본문 변경은 문단 단위로 옮긴다. 옮긴 뒤 아래 패치가 그대로 살아 있는지 확인한다.
원문 문장이 바뀌어 패치 위치가 사라졌다면, 같은 의도로 새 문장에 다시 적용한다.
`prompts/review-pr.md`는 여러 곳을 고쳐 썼으므로 upstream 변경을 뜻 단위로 옮긴다.

| ID | 파일 | 확인할 것 |
|---|---|---|
| P1 | 에이전트 6개 | 본문 끝 `## Pi runtime notes`가 있다. 리뷰어 5개는 Read-only 항목, code-simplifier는 Edit boundary 항목 |
| P2 | silent-failure-hunter | `logError`, `logForDebugging`, `logEvent`, `errorIds`, `Sentry`, `Statsig`가 없다. Special Considerations는 프로젝트 중립 문구 |
| P3 | silent-failure-hunter | Your Tone의 "Call out every instance …"가 "evidence-backed … no speculative issues" 문구 |
| P4 | code-simplifier | §2에 특정 스타일 목록(ES modules, `function` keyword, 반환 타입, React Props, try/catch 회피)이 없다. §5와 마지막 문단에 "current session", "autonomously and proactively"가 없다 |
| P5 | code-reviewer | Review Scope가 `git diff`와 `git diff --cached`를 모두 언급 |
| P6 | prompts/review-pr.md | Pi용으로 고쳐 쓴 본문이다. 명령 이름은 `/review-pr`, `allowed-tools` 없음. 4단계에 관점→에이전트 표가 있고 `all`은 읽기 전용 리뷰어만, code-simplifier는 `simplify`를 지정했을 때만. 1단계는 인자로 리뷰 범위(커밋 범위, PR 번호, 경로)를 받음. 5단계는 `subagent` 도구 호출 형식(순차, `workflow: "parallel"`)과 "pi-subagents 자체 리뷰 기능(`reviewer`, `/parallel-review`, `/review-loop`, `review` named workflow)을 쓰지 않는다"는 문단. 6단계는 잘린 미리보기가 아니라 전체 보고서를 읽고 요약. 7단계는 P0/P1/P2와 merge verdict를 쓰지 않음 |

남은 사내 규칙 키워드 확인:

```bash
grep -nE 'errorIds|Sentry|Statsig|logForDebugging|logError|logEvent|function` keyword|arrow functions|ES modules|autonomously|current session' agents/*.md \
  || echo "none left"
```

원본과 비교해 의도한 변경만 있는지 본다(프론트매터, P1–P6만 달라야 한다):

```bash
for f in agents/*.md; do diff -u /tmp/cpo/plugins/pr-review-toolkit/$f $f; done
diff -u /tmp/cpo/plugins/pr-review-toolkit/commands/review-pr.md prompts/review-pr.md
```

## 4. 기준 커밋 표기 갱신

- 파생 파일 7개 맨 위 주석의 `@30202c7`
- `NOTICE`의 `Base commit`과 날짜
- `README.md`의 License and attribution 절, `README.ko.md`의 라이선스와 출처 절
- 이 문서 맨 위
- `CHANGELOG.md`에 새 버전 항목

```bash
grep -rn '30202c7' agents prompts NOTICE README.md README.ko.md docs/SYNC.md
```

## 5. 검증 다시 돌리기

M1(파싱·필드)과 M3(설치 통합)을 다시 확인한다. 아래 명령은 저장소 루트에서 실행하며, 저장소 루트의
`package.json`을 통해 에이전트를 `package` 소스로 찾는다.

```bash
node --input-type=module -e '
import { pathToFileURL } from "node:url"; import path from "node:path"; import os from "node:os";
const root = process.env.PISUB ?? path.join(os.homedir(), ".pi/agent/npm/node_modules/pi-subagents");
const m = await import(pathToFileURL(path.join(root, "src/agents/agents.js")).href);
const r = m.discoverAgents(process.cwd(), "both");
for (const a of r.agents.filter((a) => a.source === "package"))
  console.log(a.name, a.tools?.join(","), a.thinking, a.systemPromptMode, a.inheritProjectContext, a.inheritSkills, a.acceptanceRole, a.model ?? "-");
console.log("diagnostics:", r.agentDiagnostics.length);'
```

기대값: 6줄. 리뷰어는 `read,grep,find,ls,bash high replace true false read-only -`,
code-simplifier는 `...,edit,write high replace true false writer -`. `diagnostics: 0`.

`PISUB`을 지정하지 않으면 설치된 pi-subagents로 확인한다. 다른 버전으로 확인하려면 6절처럼 받아 놓고
`PISUB=/tmp/pisub/package`를 앞에 붙인다.

프롬프트 템플릿은 Pi가 실제로 읽는 명령 목록으로 확인한다. 모델을 호출하지 않는다.

```bash
(echo '{"id":"1","type":"get_commands"}'; sleep 20) | pi --mode rpc --no-session 2>/dev/null \
  | grep '"command":"get_commands"' \
  | node -e 'let s="";process.stdin.on("data",(d)=>s+=d).on("end",()=>{
      const cs=JSON.parse(s).data.commands, names=cs.map((c)=>c.name);
      console.log("duplicates:", JSON.stringify(names.filter((n,i)=>names.indexOf(n)!==i)));
      for (const c of cs) if (/review|parallel/.test(c.name)) console.log(c.source, c.name, c.sourceInfo?.source);})'
```

기대값: `duplicates: []`, 그리고 `prompt review-pr`가 이 패키지를 출처로 나온다.

## 6. pi-subagents 새 버전 호환성 점검

필요한 서브에이전트 패키지는 스코프 없는 npm 패키지 `pi-subagents`(nicobailon/pi-subagents,
<https://pi.dev/packages/pi-subagents>)다. `@tintinweb/pi-subagents`처럼 이름이 비슷한 다른 패키지는
대상이 아니다.

pi-subagents에는 자체 리뷰 기능이 있다: 프롬프트 `/parallel-review`, `/review-loop`, named workflow
`review`, 내장 에이전트 `reviewer`. 이 패키지는 그것들과 이름이 겹치면 안 되고, `/review-pr`가 그쪽
흐름으로 넘어가도 안 된다(P6). pi-subagents의 큰 버전이 나오면 아래를 확인한다.

```bash
mkdir -p /tmp/pisub && cd /tmp/pisub
npm pack pi-subagents@latest --silent && tar -xzf pi-subagents-*.tgz
grep -hE '^(name|aliases):' package/agents/*.md                           # 내장 에이전트 이름과 별칭
ls package/prompts                                                        # 번들 프롬프트(슬래시 명령)
grep -rhoE 'registerCommand\(\s*"[a-z-]+"' package/src | sort -u          # 확장 명령
grep -nE 'name: "(review|run-ci|parallel)"' package/src/workflows/workflow-resources.js   # named workflow
```

- 내장 에이전트 이름과 별칭이 우리 에이전트 6개 이름과 겹치지 않는다.
- 번들 프롬프트와 확장 명령에 `review-pr`가 없다.
- named workflow `parallel`이 남아 있다. `/review-pr ... parallel`이 이 형식으로 실행된다. 없어졌거나
  형식이 바뀌었으면 `prompts/review-pr.md` 5단계의 Parallel 항목을 고친다.
- `package/prompts/parallel-review.md`, `review-loop.md`, `package/skills/pi-subagents/`를 훑어보고,
  새 리뷰 명령이나 named workflow가 생겼으면 `prompts/review-pr.md` 5단계의 "쓰지 않는 것" 문단과 README의 비교 표에 더한다.
- `package/docs/agents.md`의 프론트매터 표에서 우리가 쓰는 필드(`tools`, `thinking`, `systemPromptMode`,
  `inheritProjectContext`, `inheritSkills`, `acceptanceRole`)의 뜻이 바뀌지 않았는지 본다.
- 받은 버전으로 5절의 discovery 확인을 돌린다.

  ```bash
  (cd /tmp/pisub/package && npm install --omit=dev --omit=peer --ignore-scripts --no-audit --no-fund --silent)
  PISUB=/tmp/pisub/package node --input-type=module -e '...'   # 5절의 스크립트, 저장소 루트에서 실행
  ```

- 확인한 버전을 `README.md`의 Requirements, `README.ko.md`의 요구 사항, `CHANGELOG.md`, 이 문서 맨 위에 적는다.

`README.md`를 고치면 `README.ko.md`도 같은 내용으로 고친다.
