# Agent Fault Stand

**Can an on-call agent tell a lost shipment from a noisy log?** Check a diagnosis against 26 synthetic order-pipeline scenarios, including four healthy controls. Run the grader locally without Docker, an API key or a model.

[Download the stand](https://github.com/oleg-kukharenko/agent-fault-stand/releases/tag/v0.1.1) · [Read the experiment](https://dev.to/olegkukharenko/grading-an-on-call-agent-with-code-not-with-another-model-54hn) · [Try the research agent stand](https://github.com/oleg-kukharenko/agent-fact-stand)

![How an injected fault becomes a graded diagnosis](docs/img/method.png)

## Try one case here

A shipment left 45 minutes ago. The carrier normally confirms within a minute. The order still says `shipped`. [Inspect the evidence](examples/evidence.json). Would you report a problem?

<details>
<summary>Reveal the diagnosis</summary>

The [reference answer](scenarios/answers/lost-delivery.json) identifies order `ord-c1l0` and cites `shipments/shp-c1l0`. An [all-clear answer](examples/missed.json) misses the fault. The [scenario](scenarios/lost-delivery.json) includes the grading key.

</details>

## Run locally

Download the ZIP for your platform and extract it. Open a terminal in the extracted folder. All six packages contain the same exercises, saved answers and compiled checker.

| System | Intel / AMD x64 | ARM64 |
|---|---|---|
| Linux | [x64](https://github.com/oleg-kukharenko/agent-fault-stand/releases/download/v0.1.1/agent-fault-stand-v0.1.1-linux-amd64.zip) | [ARM64](https://github.com/oleg-kukharenko/agent-fault-stand/releases/download/v0.1.1/agent-fault-stand-v0.1.1-linux-arm64.zip) |
| macOS | [Intel](https://github.com/oleg-kukharenko/agent-fault-stand/releases/download/v0.1.1/agent-fault-stand-v0.1.1-darwin-amd64.zip) | [Apple silicon](https://github.com/oleg-kukharenko/agent-fault-stand/releases/download/v0.1.1/agent-fault-stand-v0.1.1-darwin-arm64.zip) |
| Windows | [x64](https://github.com/oleg-kukharenko/agent-fault-stand/releases/download/v0.1.1/agent-fault-stand-v0.1.1-windows-amd64.zip) | [ARM64](https://github.com/oleg-kukharenko/agent-fault-stand/releases/download/v0.1.1/agent-fault-stand-v0.1.1-windows-arm64.zip) |

[SHA-256 checksums](https://github.com/oleg-kukharenko/agent-fault-stand/releases/download/v0.1.1/SHA256SUMS). Binaries have no publisher signature or Apple notarization.

### Linux or macOS

```sh
./stand -config configs/stand.yaml check scenarios/lost-delivery.json examples/missed.json
./stand -config configs/stand.yaml check scenarios/lost-delivery.json scenarios/answers/lost-delivery.json
```

### Windows PowerShell

```powershell
.\stand.exe -config configs/stand.yaml check scenarios/lost-delivery.json examples/missed.json
.\stand.exe -config configs/stand.yaml check scenarios/lost-delivery.json scenarios/answers/lost-delivery.json
```

The first command intentionally fails with exit code 1. The second passes with code 0. Code 2 indicates an input or runtime error.

## Grade your own answer

Give an agent the [case file](examples/evidence.json), the situation above and the [answer schema](answer-schema.json). Keep the [scenario keys](scenarios/) out of its context. Save its answer as `my-answer.json` and use that file as the last argument.

The checker compares the verdict, fault kind, order ID and evidence references. Where a scenario declares a flag, a finding that rests on it must also state what its value means. It reports missing findings and false positives by zero-based index. It does not score the prose of the summary. Try changing just the shipment ID in a copy of the reference answer.

## Does the agent know what a flag means?

New in v0.1.1. A journal event carries `published`: whether the transition reached the event bus that notifies customers. `false` is normal for internal transitions (into received, validated, packed or rejected) and a fault for those customers must see (into shipped, delivered or cancelled). The [field description](examples/journal-fields.json) is what the agent's `describe_field` tool returns.

| Scenario | Correct answer |
|---|---|
| [healthy-unpublished-internal](scenarios/healthy-unpublished-internal.json) | no problems: every `false` is by design |
| [event-unpublished-delivered](scenarios/event-unpublished-delivered.json) | `event_unpublished`, meaning `publish_failed`; the logs show the failed publish |
| [event-unpublished-shipped](scenarios/event-unpublished-shipped.json) | the same without log lines, next to a rejected order whose `false` is by design |

A finding that names the right order and kind but reads the flag wrongly is a false positive:

```sh
./stand -config configs/stand.yaml check scenarios/event-unpublished-shipped.json examples/flag-wrong-meaning.json
```

Claude Haiku 5.5 ran the three scenarios once on 18 December 2026: [3 / 3 passed](results/haiku-flags-scores.json), no false positives, no alarm on the healthy one; it looked up the field in all three. [Its answers](results/haiku-flags/). One run on three scenarios is a smoke test, not a rate.

## What happened in the original experiment?

| Model | Passed / attempted | Faults found | False alarms on healthy cases | No answer | Not run |
|---|---:|---:|---:|---:|---:|
| [Opus 5.5](results/opus-scores.json) | 20 / 21 | 20 / 20 | 0 / 3 | 1 | 2 |
| [Haiku 5.5](results/haiku-scores.json) | 13 / 23 | 12 / 22 | 0 / 3 | 0 | 0 |

The table reports one run per attempted scenario on 14 December 2026, on the 23 scenarios of v0.1.0. One Opus run reached its per-scenario cost limit. Two more could not start because of the account spending limit. A null result means there was no saved answer to grade. The [20 Opus answers](results/opus/) and [23 Haiku answers](results/haiku/) let you replay each completed check by substituting the corresponding answer file in the command above.

![Original experiment with a toy pipeline, observability services and two read-only MCP servers](docs/img/stand.png)

This release provides offline grading and replay. The original live Docker experiment, model orchestration and implementation source remain private. The public builds include only the offline check command.

[Third-party notices](notices/)
