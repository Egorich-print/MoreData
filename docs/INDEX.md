# Карта документации — MoreData

> Обновлено: 2026-12-01. Сгенерировано `Tools/project-scaffold.py`.
> Правило: новый документ появляется здесь в тот же день.

## Вход в проект

| Документ | Заголовок | Размер | Когда читать |
|---|---|---|---|
| `INDEX.md` | Карта документации — MoreData | 2 KB | — |
| `MISSION_REPORT.md` | Mission Report — MoreData | 2 KB | — |
| `MISSION_STATE.md` | Mission State | 1 KB | — |
| `REPOSITORY_GUIDE.md` | Repository guide | 535 B | — |

## adr/

| Документ | Заголовок | Размер | Когда читать |
|---|---|---|---|
| `0001-native-graph.md` | ADR-0001: Native graph, not Pd | 470 B | — |
| `0002-commit-scheduler.md` | ADR-0002: Commit-based scheduler | 472 B | — |
| `0003-plugin-capabilities.md` | ADR-0003: Plugin capability model | 360 B | — |
| `0004-project-format.md` | ADR-0004: JSON project format (night-1) | 542 B | — |
| `0005-realtime-guarantees.md` | ADR-0005: Realtime guarantees | 468 B | — |
| `0006-pipewire-boundary.md` | ADR-0006: PipeWire is a backend, not the graph | 389 B | — |
| `0007-hardware-model.md` | ADR-0007: Hardware model — shared DSP, split runtime | 466 B | — |
| `0008-control-api.md` | ADR-0008: CLI/JSON is the agent API | 403 B | — |
| `0009-lockfree-rt-link.md` | ADR-0009: Lock-free realtime/control engine handoff | 2 KB | — |
| `0010-rt-contract.md` | ADR-0010: Realtime/control contract (M5.2 + M5.3) | 4 KB | — |
| `0011-multithreaded-scheduler.md` | ADR-0011: Multithreaded scheduler (M5.4) | 3 KB | — |
| `0012-m55-partial.md` | ADR-0012: M5.5 OS-thread pool (partial) | 4 KB | — |

## architecture/

| Документ | Заголовок | Размер | Когда читать |
|---|---|---|---|
| `BUILDROOT.md` | Buildroot integration | 586 B | — |
| `DAISY_SEMECHKO.md` | Daisy / Semechko targets | 845 B | — |
| `OVERVIEW.md` | MoreData Architecture Overview | 2 KB | — |
| `PIPEWIRE.md` | PipeWire adapter | 672 B | — |
| `WEBUI.md` | WebUI architecture | 387 B | — |

## history/

| Документ | Заголовок | Размер | Когда читать |
|---|---|---|---|
| `2026-08-22-bootstrap.md` | 2026-08-22 bootstrap | 158 B | — |

## research/

| Документ | Заголовок | Размер | Когда читать |
|---|---|---|---|
| `ARCHITECTURE_RISKS.md` | Architecture Risks — MoreData M0 | 1 KB | — |
| `OPEN_QUESTIONS.md` | Open Questions — MoreData M0 | 1 KB | — |
| `RESEARCH_SUMMARY.md` | Research Summary — MoreData M0 | 2 KB | — |
| `TECHNOLOGY_MATRIX.md` | Technology Matrix — MoreData M0 | 3 KB | — |

## Куда писать

- Журнал сессии / handoff → `docs/history/YYYY-MM-DD-<тема>.md`
- Решение → `docs/adr/NNNN-<слаг>.md`
- Текущее состояние → `STATUS.md` (новое сверху)
