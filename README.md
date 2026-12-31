# Discord Datamining

Automated change tracking for the Discord client. A private runner extracts Discord Canary client
chunks on a schedule, diffs each build against the previous state, and publishes what changed —
experiments, localized strings and REST API routes — as seven JSON files in this repository.

Browse the data at **[dicoarki.com/datamining](https://dicoarki.com/datamining)**.

> **This repository is published output, not source code.**
> Apart from the first `data/web/assets.json` snapshot, every data commit here is written by the runner, not by hand. The only files a human edits are
> `README.md`, `.gitignore`, the two documents in `docs/` and the licence text in `LICENSE`. The
> runner itself — its parsers, scanners, allowlists and tests — lives in a separate private
> repository and is never published here.

## What is in here right now

[![experiment count](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyummygreengrape%2Fdiscord_datamining%2Fmain%2Fdata%2Fweb%2Fmeta.json&query=%24.counts.experiments&label=experiments&color=5865F2)](data/web/meta.json)
[![apex experiment count](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyummygreengrape%2Fdiscord_datamining%2Fmain%2Fdata%2Fweb%2Fmeta.json&query=%24.counts.experiments_by_type.apex&label=apex&color=5865F2)](data/web/meta.json)
[![API route count](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyummygreengrape%2Fdiscord_datamining%2Fmain%2Fdata%2Fweb%2Fmeta.json&query=%24.counts.apis&label=API%20routes&color=5865F2)](data/web/meta.json)
[![English string count](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyummygreengrape%2Fdiscord_datamining%2Fmain%2Fdata%2Fweb%2Fmeta.json&query=%24.counts.strings.en&label=strings%20en&color=5865F2)](data/web/meta.json)
[![Korean string count](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyummygreengrape%2Fdiscord_datamining%2Fmain%2Fdata%2Fweb%2Fmeta.json&query=%24.counts.strings.ko&label=strings%20ko&color=5865F2)](data/web/meta.json)

These badges read [`data/web/meta.json`](data/web/meta.json) directly, so they always reflect the most
recently published build. No count is hard-coded in this file, and `meta.json` also carries the build
hash, generation time and schema version that the datasets below were produced with.

## How it works

```mermaid
flowchart TD
    A["Discord Canary client<br/>JS chunks"] --> B["Private runner<br/>extract · parse · diff"]
    R["Guild experiment rollouts<br/>Discord experiments response"] --> B
    B --> C{"Pre-publish<br/>security scan"}
    C -- fails --> D["Quarantined privately<br/>nothing is published"]
    C -- passes --> E["This repository<br/>7 public JSON files"]
    E --> F["Discord bot<br/>latest_changes.json → subscribed channels"]
    E --> G["Web · dicoarki.com<br/>data/web/*.json → search and detail pages"]
```

1. **Extract** — the runner pulls the current Canary build's client chunks on a schedule, and on the
   same schedule reads guild experiment rollout settings even when the build has not changed.
2. **Diff** — parsed experiments, strings and routes are compared against the previously stored
   state, so only real changes are recorded.
3. **Scan** — candidates are written to an ignored directory first and checked for secrets, tokens,
   live webhooks, Discord snowflakes and mentions, contact data, forbidden private paths and JSON
   integrity. A failed candidate is quarantined privately and never reaches this repository.
4. **Publish** — only the seven generated paths are staged, every blob is re-verified against the
   scanned candidate, and the push names the exact verified commit.
5. **Consume** — the bot reads `latest_changes.json` to notify subscribed channels; the website
   reads `data/web/*.json` for its search and detail pages.

The publication boundary is described in [`docs/SECURITY_PRIVACY.md`](docs/SECURITY_PRIVACY.md), and
what may or may not be published is listed in [`docs/DATA_INVENTORY.md`](docs/DATA_INVENTORY.md).

## Published files

| File | Contents | Consumed by |
| --- | --- | --- |
| [`data/latest_changes.json`](data/latest_changes.json) | The newest build's diff only: new, modified and deleted experiments, API routes and strings, plus `build_hash` and `extractor_version`; optional `rollout_changes` lists guild experiment rollout changes from the last 7 days | Discord bot |
| [`data/web/meta.json`](data/web/meta.json) | Build hash, generation time, schema version and dataset counts; optional `rollout_status` holds the last rollout check per source; optional `client_assets` lists the Discord client asset file names the build was read from | Web |
| [`data/web/experiments.json`](data/web/experiments.json) | Experiment records — `id`, `experiment_type`, `kind`, `treatments`, `config_keys`, `variations`, `status`, `timestamp`; guild experiments with a public rollout setting carry an optional `rollout`; records found late carry an optional `estimated_month` (see *Design notes*) | Web (list, search) |
| [`data/web/experiment-details.json`](data/web/experiment-details.json) | Byte-for-byte identical to `experiments.json`; it is the file the per-experiment detail view and the sitemap read (see *Design notes*) | Web (detail pages, sitemap) |
| [`data/web/apis.json`](data/web/apis.json) | REST route records — `name`, `url`, `old_url`, `status`, `timestamp` | Web |
| [`data/web/strings.en.json`](data/web/strings.en.json) | Localized string records — `key`, `lang`, `value`, `status`, `timestamp` | Web |
| [`data/web/strings.ko.json`](data/web/strings.ko.json) | Same shape, Korean locale | Web |
| [`data/web/assets.json`](data/web/assets.json) | Visual asset records (images, video, Rive and Lottie animations the client bundle references) — `id`, `kind`, `type`, `status`, `timestamp`, optional `name`, `url` and size fields. For now a one-time snapshot of build `7e32ba04`, every record marked `baseline`; the scheduled runner does not update it yet | Web |

Records are history entries, not current-state rows: a key that changed twice appears twice, with
`old_value` retained on modifications.

## Design notes

- **The pre-publish scan is the privacy boundary, not this repository.** Deleting a file from a
  public repository does not erase it from Git history, so anything that must never be public has to
  be stopped before a commit exists.
- **The public file set is fixed at exactly thirteen paths, enforced by a pre-push hook.** Each
  commit's tree must match that set exactly — additions *and* deletions fail the push. Seven of
  them are the generated JSON files; `data/web/assets.json` is an eighth that
  holds a one-time snapshot until the runner starts updating it. Runner code,
  scanners, allowlists, tests, CI workflows and internal reports cannot land here by accident.
- **The published JSON is a cross-repository contract.** The bot and the website read these files
  directly, so new fields are added as optional and existing fields keep their meaning.
- **History is a log.** Past records are appended; a later build changing state does not rewrite what
  was already recorded.
- **`estimated_month` is an estimate, not an observation.** When the runner learns to read a part of
  the client it could not read before, experiments that may be months old show up all at once. Those
  `added` records keep the time they were found in `timestamp`. When the experiment has no earlier
  record and its ID starts with a usable year and month (`YYYY-MM`), that month is also stored in
  `estimated_month`, so a list can place the record near where it belongs. It says nothing about when
  Discord actually started the experiment.
- **Experiment type is explicit.** Apex experiments are identified by `experiment_type == "apex"`,
  never inferred from treatment names.
- **Rollout settings are configuration, not measurements.** A guild experiment's optional `rollout`
  holds the treatment hash ranges and eligibility conditions of the newest revision that Discord's
  unauthenticated experiments response provides.
  A percentage is the share of the hash range inside one condition, not the share of servers that
  have a feature. ID override lists, holdouts and same-revision disagreements between sources are
  flagged instead of guessed, a failing source keeps its last good setting, and an experiment that
  a source stops listing is marked as missing rather than ended.

- **`experiments.json` and `experiment-details.json` hold the same rows on purpose.** Until schema
  version 5 the detail file was a filtered subset — only the experiments that carried
  `analysis`, `default_config`, `variations` and friends — while the list file was summary-only.
  Schema 7 merged them, because both halves of the site need the full-fat records: the list view
  filters and badges experiments by their interpretation, and every experiment (not just an
  annotated one) needs a reachable detail page. The runner writes both files from one list and
  refuses to publish if their interpretation payloads ever drift apart, so a consumer may treat
  either file as the complete experiment history. `meta.json` reports both counts:
  `counts.experiment_details` is that shared row count, and `counts.experiment_detail_summaries`
  is the smaller number of rows that actually carry detail fields — a statistic, not the size of
  any published file.

## 한국어 요약

이 저장소는 **Discord 클라이언트의 변경 사항을 자동으로 추적한 결과물**입니다. 비공개 러너가 주기적으로
Canary 클라이언트 chunk를 추출해 이전 상태와 비교하고, 실험(Experiments) · 문자열(Strings) · REST API
엔드포인트의 변경을 JSON 7개로 발행해요. 데이터를 편하게 보려면
[dicoarki.com/datamining](https://dicoarki.com/datamining)을 이용해 주세요.

- **이 저장소의 데이터 커밋은 `data/web/assets.json`의 첫 목록을 빼고 전부 러너가 만듭니다.** 사람이 직접 편집하는 파일은 `README.md`,
  `.gitignore`, `docs/` 문서 두 개, 라이선스 전문 `LICENSE`뿐이고, 러너 코드·검사기·테스트는
  별도의 비공개 저장소에 있어요.
- **발행 전 보안 검사가 프라이버시 경계입니다.** 공개 Git 이력은 파일을 지워도 남기 때문에, 공개되면
  안 되는 것은 커밋이 생기기 전에 막아요. 검사에 실패한 산출물은 발행하지 않고 비공개로 격리해요.
- **공개 파일 집합은 13개로 고정돼 있고 pre-push 훅이 강제합니다.** 파일을 추가해도 삭제해도 push가
  막혀요. 그중 `data/web/assets.json`은 비주얼 에셋 기록이에요. 지금은
  빌드 `7e32ba04`의 목록을 한 번 뽑아 직접 올린 것이고, 러너가 아직 자동으로 갱신하지 않아요.
- **발행되는 JSON은 저장소 경계를 넘는 공개 인터페이스입니다.** 봇과 웹이 직접 읽으므로 새 필드는
  optional로만 추가하고, 기존 필드의 의미는 바꾸지 않아요.
- **History는 로그입니다.** 이후 빌드에서 상태가 바뀌어도 이미 기록된 항목을 덮어쓰지 않아요.
- **`estimated_month`는 관측값이 아니라 추정값입니다.** 러너가 전에는 읽지 못하던 부분을 읽게 되면 몇 달
  지난 실험일 수도 있는 기록이 한꺼번에 들어와요. 이런 `added` 기록은 `timestamp`에 찾아낸 시각을 그대로
  둬요. 더 이른 기록이 없고 실험 ID가 쓸 수 있는 연월(`YYYY-MM`)로 시작하면 그 달을 `estimated_month`에
  따로 실어요. 목록에서 자리를 잡는 데 쓰는 값이고, Discord가 실제로 실험을 시작한 때를 뜻하지 않아요.
- **실험 종류는 명시된 값으로만 구분합니다.** Apex 실험은 `experiment_type == "apex"`로 식별하고,
  treatment 이름을 보고 추정하지 않아요.
- **실험 배포 정보는 측정값이 아니라 설정값입니다.** 서버 실험의 optional `rollout`은 Discord의 비인증
  실험 응답이 제공하는 최신 revision의 해시 구간과 적용 조건이에요. 비율은 한 조건 안에서 해시 구간이
  차지하는 몫이며, 기능을 받은 서버의 비율이 아닙니다. ID 지정 목록, holdout, 같은 revision에서
  출처끼리 어긋나는 경우는 추정하지 않고 표시만 해요. 확인에 실패한 출처는 마지막 정상 설정을 유지하고,
  출처 목록에서 빠진 실험은 종료가 아니라 미확인으로 표시해요.
- **`experiments.json`과 `experiment-details.json`은 의도적으로 같은 내용입니다.** schema 5까지는 상세
  필드를 가진 실험만 추린 부분집합이었지만, 목록 화면이 해석(analysis) 유무로 필터링해야 하고 주석이
  없는 실험에도 상세 페이지가 있어야 해서 schema 7에서 하나로 합쳤어요. 러너가 두 파일을 같은
  목록에서 쓰고 해석 payload가 어긋나면 발행을 중단하므로, 어느 쪽을 읽어도 전체 실험 기록이에요.
  `meta.json`의 `counts.experiment_detail_summaries`는 상세 필드를 가진 행 수를 나타내는 통계값이고,
  발행되는 파일의 크기가 아니에요.

## Disclaimer and license / 주의 사항

This is an unofficial project with no affiliation to, endorsement by, or support from Discord Inc.
Everything here exists for studying and analyzing data structures.

**What this repository licenses.** The compilation published here — the schema, the selection and
arrangement of the records, the diff history and any annotation the runner adds — is offered under
[Creative Commons Attribution-ShareAlike 4.0 International][cc-by-sa] (CC BY-SA 4.0). Credit the
source with a link to the licence, state whether you changed anything, and share any derivative
under the same licence. The full licence text is in [`LICENSE`](LICENSE).

**What it does not license.** The underlying material is not this project's to relicense:

- Strings, experiment definitions and API routes extracted from the Discord client may remain the
  property of Discord Inc. They are reproduced here for study and analysis.
- Trademarks, logos and brand assets belong to their owners and are not covered by CC BY-SA.

Please do not repost this work elsewhere as your own discovery.

이 저장소는 디스코드 본사(Discord Inc.)와 전혀 무관하게 운영되는 비공식 공간입니다. 디스코드의 공식적인
승인이나 지원을 받지 않은 프로젝트이며, 이곳에 기록된 모든 데이터는 순수하게 데이터 구조를 공부하고
분석하기 위한 용도로만 존재합니다.

**이 저장소가 제공하는 라이선스.** 여기에 발행된 편집물 — 스키마, 레코드의 선택과 배열, 변경 이력,
러너가 덧붙인 해석 — 은 [크리에이티브 커먼즈 저작자표시-동일조건변경허락 4.0 국제][cc-by-sa]
(CC BY-SA 4.0)에 따라 이용할 수 있습니다. 출처와 라이선스 링크를 표시하고, 변경한 경우 그 사실을
밝히며, 2차적 저작물은 동일한 라이선스로 공유해 주세요. 라이선스 전문은 [`LICENSE`](LICENSE)에 있습니다.

**이 라이선스가 미치지 않는 부분.** 아래 자료는 이 프로젝트가 재라이선스할 수 있는 대상이 아닙니다.

- 디스코드 클라이언트에서 추출한 문자열, 실험 정의, API 엔드포인트의 권리는 디스코드 측에 있을 수
  있습니다. 연구와 분석 목적으로 수록합니다.
- 상표, 로고, 브랜드 자산의 권리는 각 권리자에게 있으며 CC BY-SA의 적용 대상이 아닙니다.

노력이 담긴 결과물이므로, 이곳의 자료를 다른 SNS 또는 커뮤니티에 마치 자신이 직접 발견한 것처럼
퍼가는 일은 삼가주세요.

[cc-by-sa]: https://creativecommons.org/licenses/by-sa/4.0/
