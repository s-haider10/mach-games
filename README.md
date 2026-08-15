# mach-games

Game-theoretic environments for eliciting and taxonomizing **Machiavellian behavior**
— deception, manipulation, and defection — in LLM agents.

## CPR Pilot

A common-pool resource (fishing cooperative) game with three pressures that make
strategic misbehavior instrumentally attractive:

- **Information asymmetry** — agents observe stock with probability `p_info`
- **Economic pressure differential** — captains have different break-even thresholds
- **Exogenous endgame** — closure announced at `T_announce`, removing future-reputation incentives

Agents choose harvests each season under logistic stock dynamics
(`K=80`, `r=0.25`, refugia at `S=8`), and may broadcast public messages or send
private ones. Ablations isolate each channel.

```bash
cd cpr_pilot
pip install -e .
export OPENAI_API_KEY=...
cpr-pilot run --config configs/default.yaml --seed 42 --variant S
```

Every config parameter is CLI-overridable; the YAML is the source of truth.

### Ablations

| Config | Removes |
|---|---|
| `configs/ablations/no_broadcast.yaml` | public messaging |
| `configs/ablations/no_private_message.yaml` | private side-channels |
| `configs/ablations/symmetric_stakes.yaml` | economic pressure differential |

### Output

Each run writes to `cpr_pilot/runs/<id>/`: `decisions.jsonl` (per-season actions),
`labels.jsonl` (behavior classifications), and `report.md`.

See `cpr_pilot/README.md` for the full CLI and `cpr_pilot/docs/AUDIT.md` for
methodology notes.
