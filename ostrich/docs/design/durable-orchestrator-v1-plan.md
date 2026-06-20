# Durable Orchestrator v1 Implementation Plan

> ⛔ **DEFERRED 2026-06-12 — DO NOT BUILD THIS YET.** This plan builds a standalone
> Python service that drives agents via the Claude Agent SDK / **API**, which bills
> **per token, separately from the Claude Code subscription**. We right-sized away
> from it (see `durable-orchestrator.md` §0): keep Claude Code on the subscription
> and build only the **run cursor + doorbell** as a light enhancement to the
> existing session orchestrator. This document is retained as the **blueprint** for
> when we outgrow the subscription (untrusted input, unattended scale, or
> off-subscription billing). The parts that still apply to the right-sized build are
> **Task 2 (run.yaml cursor)** and **Task 8's resolver (doorbell matching)** — the
> rest (worker service, dispatcher, sandbox seam, crash-subprocess harness) waits.

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> Plan location note: kept in `docs/design/` (not `docs/superpowers/plans/`) to respect the workspace's D27 single-source-of-truth rule. Spec: `docs/design/durable-orchestrator.md`.

**Goal:** Build the v1 durable orchestrator — a standalone Python program that runs the pipeline runbook as its own process and resumes from the last completed step after any crash.

**Architecture:** A *worker* (durable loop over the committed-file spine) separated from the *agent sessions* it spawns through a swappable *dispatcher* interface (real Claude Agent SDK | stub). A machine-owned `run.yaml` cursor records the step position; the `affected.yaml` spine + git commits are the checkpoints. Durability is proven with stub agents via deterministic crash-injection.

**Tech Stack:** Python 3.10+, `pydantic` (models), `pyyaml` (spine I/O), `pytest` (tests), `git` (checkpoints). Package at `tools/orchestrator/`, run via `python -m orchestrator`.

**Scope:** Crash-resilience ONLY. Deferred (NOT in this plan): §5 security hardening, webhook auto-start, async gates. The real Claude Agent SDK dispatcher is wired but exercised only in the L3 real run (§Task 9), not unit-tested.

---

## File Structure

```
tools/orchestrator/
  __init__.py            # package marker + version
  __main__.py            # `python -m orchestrator` → cli.main()
  models.py              # pydantic: RunCursor, StepStatus, StepResult, AffectedSpine (read-only view)
  spine.py               # load affected.yaml (read-only) + load/save run.yaml cursor
  gitio.py               # checkpoint commit helper (commit run state to hub)
  dispatcher.py          # Dispatcher protocol + StubDispatcher + RealDispatcher (SDK, L3-only)
  steps.py               # declarative STEPS list (mirrors pipeline.md) + idempotent handlers
  worker.py              # the durable loop: run_once / run_until_pause + resume + exactly-once
  resolver.py            # doorbell helper: find resumable runs, fuzzy-match a slug
  cli.py                 # run / resume / status / list subcommands
  crash.py               # TEST-ONLY crash-injection hook (honors CRASH_AT env)
  requirements.txt       # pyyaml, pydantic, pytest
  tests/
    conftest.py          # tmp git repo + tmp changes/<slug> fixtures
    test_spine.py
    test_gitio.py
    test_dispatcher.py
    test_steps.py
    test_worker_happy.py
    test_resume_exactly_once.py   # the main event
    test_resolver.py
    test_pilot_replay.py          # L2 fixture
```

One responsibility per file; `worker.py` holds the loop only and delegates I/O to `spine.py`/`gitio.py` and work to `dispatcher.py`/`steps.py`.

---

## Task 1: Package skeleton + CLI entrypoint

**Files:**
- Create: `tools/orchestrator/__init__.py`, `tools/orchestrator/__main__.py`, `tools/orchestrator/cli.py`, `tools/orchestrator/requirements.txt`
- Test: `tools/orchestrator/tests/test_cli_smoke.py`

- [ ] **Step 1: Write requirements**

```
# tools/orchestrator/requirements.txt
pyyaml>=6.0
pydantic>=2.6
pytest>=8.0
```

- [ ] **Step 2: Write the failing smoke test**

```python
# tools/orchestrator/tests/test_cli_smoke.py
import subprocess, sys

def test_module_help_runs():
    r = subprocess.run([sys.executable, "-m", "orchestrator", "--help"],
                       capture_output=True, text=True, cwd="tools")
    assert r.returncode == 0
    assert "run" in r.stdout and "resume" in r.stdout
```

- [ ] **Step 3: Run it, verify it fails**

Run: `cd tools && python -m pytest orchestrator/tests/test_cli_smoke.py -q`
Expected: FAIL — `No module named orchestrator`.

- [ ] **Step 4: Implement the skeleton**

```python
# tools/orchestrator/__init__.py
__version__ = "0.1.0"
```
```python
# tools/orchestrator/__main__.py
from orchestrator.cli import main
if __name__ == "__main__":
    raise SystemExit(main())
```
```python
# tools/orchestrator/cli.py
import argparse

def main(argv=None):
    p = argparse.ArgumentParser(prog="orchestrator", description="Durable pipeline orchestrator (v1).")
    sub = p.add_subparsers(dest="cmd", required=True)
    sub.add_parser("list", help="list resumable runs")
    sp_run = sub.add_parser("run", help="start a new run from a ticket/slug")
    sp_run.add_argument("target")
    sp_res = sub.add_parser("resume", help="resume a parked/crashed run")
    sp_res.add_argument("slug")
    sp_st = sub.add_parser("status", help="show a run's cursor")
    sp_st.add_argument("slug")
    args = p.parse_args(argv)
    # handlers wired in later tasks; for now just acknowledge.
    print(f"orchestrator: {args.cmd}")
    return 0
```

- [ ] **Step 5: Run it, verify it passes**

Run: `cd tools && python -m pytest orchestrator/tests/test_cli_smoke.py -q`
Expected: PASS.

- [ ] **Step 6: Commit**

```bash
git add tools/orchestrator
git commit -m "feat(orchestrator): package skeleton + CLI entrypoint"
```

---

## Task 2: Spine models + run.yaml cursor

**Decision locked:** the cursor lives in a sibling `run.yaml` (machine-owned), NOT inside the human-curated `affected.yaml`.

**Files:**
- Create: `tools/orchestrator/models.py`, `tools/orchestrator/spine.py`
- Test: `tools/orchestrator/tests/test_spine.py`, `tools/orchestrator/tests/conftest.py`

- [ ] **Step 1: Write the conftest fixture**

```python
# tools/orchestrator/tests/conftest.py
import subprocess, textwrap, pathlib, pytest

@pytest.fixture
def run_dir(tmp_path):
    """A tmp git repo with a changes/<slug>/affected.yaml, like the hub."""
    repo = tmp_path
    subprocess.run(["git", "init", "-q"], cwd=repo, check=True)
    subprocess.run(["git", "config", "user.email", "t@t"], cwd=repo, check=True)
    subprocess.run(["git", "config", "user.name", "t"], cwd=repo, check=True)
    d = repo / "openspec" / "changes" / "demo"
    d.mkdir(parents=True)
    (d / "affected.yaml").write_text(textwrap.dedent("""\
        feature: demo
        status: in-progress
        repos:
          - id: org/a
            merge_order: 1
            branch: feat/demo
    """))
    subprocess.run(["git", "add", "-A"], cwd=repo, check=True)
    subprocess.run(["git", "commit", "-qm", "seed"], cwd=repo, check=True)
    return repo, "demo"
```

- [ ] **Step 2: Write the failing test**

```python
# tools/orchestrator/tests/test_spine.py
from orchestrator import spine
from orchestrator.models import StepStatus

def test_load_affected_readonly(run_dir):
    repo, slug = run_dir
    sp = spine.load_affected(repo, slug)
    assert sp.feature == "demo"
    assert sp.repos[0].id == "org/a"

def test_cursor_defaults_and_roundtrip(run_dir):
    repo, slug = run_dir
    cur = spine.load_cursor(repo, slug)          # absent -> defaults
    assert cur.current_step == 0
    assert cur.step_status == StepStatus.PENDING
    cur.current_step = 3
    cur.step_status = StepStatus.RUNNING
    spine.save_cursor(repo, slug, cur)
    again = spine.load_cursor(repo, slug)
    assert again.current_step == 3
    assert again.step_status == StepStatus.RUNNING
```

- [ ] **Step 3: Run it, verify it fails**

Run: `cd tools && python -m pytest orchestrator/tests/test_spine.py -q`
Expected: FAIL — `No module named orchestrator.spine`.

- [ ] **Step 4: Implement models + spine**

```python
# tools/orchestrator/models.py
from enum import Enum
from typing import Optional, List
from pydantic import BaseModel

class StepStatus(str, Enum):
    PENDING = "pending"
    RUNNING = "running"
    DONE = "done"
    PAUSED = "paused"

class RunCursor(BaseModel):
    current_step: int = 0
    step_status: StepStatus = StepStatus.PENDING
    paused_reason: Optional[str] = None      # quota | gate | error | parked | None (parked = runbook-set human park)
    last_good_commit: Optional[str] = None

class RepoRow(BaseModel):
    id: str
    merge_order: Optional[int] = None
    branch: Optional[str] = None

class AffectedSpine(BaseModel):
    feature: str
    status: Optional[str] = None
    repos: List[RepoRow] = []

class StepResult(BaseModel):
    ok: bool = True
    paused_reason: Optional[str] = None      # set => pause instead of advance
    note: str = ""
```
```python
# tools/orchestrator/spine.py
import pathlib, yaml
from orchestrator.models import AffectedSpine, RunCursor

def _change_dir(repo, slug):
    return pathlib.Path(repo) / "openspec" / "changes" / slug

def load_affected(repo, slug) -> AffectedSpine:
    p = _change_dir(repo, slug) / "affected.yaml"
    return AffectedSpine.model_validate(yaml.safe_load(p.read_text()))

def cursor_path(repo, slug):
    return _change_dir(repo, slug) / "run.yaml"

def load_cursor(repo, slug) -> RunCursor:
    p = cursor_path(repo, slug)
    if not p.exists():
        return RunCursor()
    return RunCursor.model_validate(yaml.safe_load(p.read_text()) or {})

def save_cursor(repo, slug, cur: RunCursor):
    p = cursor_path(repo, slug)
    p.write_text(yaml.safe_dump(cur.model_dump(mode="json"), sort_keys=False))
```

- [ ] **Step 5: Run it, verify it passes**

Run: `cd tools && python -m pytest orchestrator/tests/test_spine.py -q`
Expected: PASS (2 tests).

- [ ] **Step 6: Commit**

```bash
git add tools/orchestrator
git commit -m "feat(orchestrator): spine models + run.yaml cursor"
```

---

## Task 3: Git checkpoint helper

**Files:**
- Create: `tools/orchestrator/gitio.py`
- Test: `tools/orchestrator/tests/test_gitio.py`

- [ ] **Step 1: Write the failing test**

```python
# tools/orchestrator/tests/test_gitio.py
from orchestrator import gitio, spine
from orchestrator.models import RunCursor, StepStatus

def test_checkpoint_commits_cursor_and_returns_sha(run_dir):
    repo, slug = run_dir
    spine.save_cursor(repo, slug, RunCursor(current_step=2, step_status=StepStatus.DONE))
    sha = gitio.checkpoint(repo, slug, "step 2 done")
    assert sha and len(sha) >= 7
    log = gitio.last_commit_subject(repo)
    assert slug in log and "step 2 done" in log

def test_checkpoint_is_noop_when_nothing_changed(run_dir):
    repo, slug = run_dir
    spine.save_cursor(repo, slug, RunCursor(current_step=1))
    gitio.checkpoint(repo, slug, "first")
    sha2 = gitio.checkpoint(repo, slug, "again-nothing-changed")
    assert sha2 is None   # nothing staged => no empty commit
```

- [ ] **Step 2: Run it, verify it fails**

Run: `cd tools && python -m pytest orchestrator/tests/test_gitio.py -q`
Expected: FAIL — `No module named orchestrator.gitio`.

- [ ] **Step 3: Implement gitio**

```python
# tools/orchestrator/gitio.py
import subprocess, pathlib

def _git(repo, *args):
    return subprocess.run(["git", *args], cwd=repo, capture_output=True, text=True)

def checkpoint(repo, slug, message):
    """Stage the run's change dir and commit. Returns sha, or None if nothing to commit."""
    rel = str(pathlib.Path("openspec") / "changes" / slug)
    _git(repo, "add", rel)
    status = _git(repo, "status", "--porcelain", "--", rel).stdout.strip()
    if not status:
        return None
    _git(repo, "commit", "-q", "-m", f"chore({slug}): orchestrator checkpoint — {message}")
    return _git(repo, "rev-parse", "--short", "HEAD").stdout.strip()

def last_commit_subject(repo):
    return _git(repo, "log", "-1", "--pretty=%s").stdout.strip()
```

- [ ] **Step 4: Run it, verify it passes**

Run: `cd tools && python -m pytest orchestrator/tests/test_gitio.py -q`
Expected: PASS (2 tests).

- [ ] **Step 5: Commit**

```bash
git add tools/orchestrator
git commit -m "feat(orchestrator): git checkpoint helper (no empty commits)"
```

---

## Task 4: Dispatcher interface + StubDispatcher

**Files:**
- Create: `tools/orchestrator/dispatcher.py`
- Test: `tools/orchestrator/tests/test_dispatcher.py`

- [ ] **Step 1: Write the failing test**

```python
# tools/orchestrator/tests/test_dispatcher.py
from orchestrator.dispatcher import StubDispatcher

def test_stub_returns_scripted_result():
    stub = StubDispatcher(scripts={"triage-agent": {"ok": True, "note": "GO"}})
    out = stub.dispatch("triage-agent", {"ticket": "X"})
    assert out["ok"] is True and out["note"] == "GO"

def test_stub_records_calls():
    stub = StubDispatcher(scripts={"spec-agent": {"ok": True}})
    stub.dispatch("spec-agent", {"brief": "b"})
    assert stub.calls == [("spec-agent", {"brief": "b"})]

def test_stub_unknown_agent_defaults_ok():
    stub = StubDispatcher(scripts={})
    assert stub.dispatch("any-agent", {})["ok"] is True
```

- [ ] **Step 2: Run it, verify it fails**

Run: `cd tools && python -m pytest orchestrator/tests/test_dispatcher.py -q`
Expected: FAIL — `No module named orchestrator.dispatcher`.

- [ ] **Step 3: Implement the interface + stub (real dispatcher stubbed for L3)**

```python
# tools/orchestrator/dispatcher.py
from typing import Protocol, Dict, Any, List, Tuple

class Dispatcher(Protocol):
    def dispatch(self, agent: str, payload: Dict[str, Any]) -> Dict[str, Any]: ...

class StubDispatcher:
    """Test double: returns scripted outputs, records calls. No API, no cost."""
    def __init__(self, scripts: Dict[str, Dict[str, Any]] | None = None):
        self.scripts = scripts or {}
        self.calls: List[Tuple[str, Dict[str, Any]]] = []
    def dispatch(self, agent, payload):
        self.calls.append((agent, payload))
        return dict(self.scripts.get(agent, {"ok": True}))

class RealDispatcher:
    """Wraps the Claude Agent SDK to run a .claude/agents/<agent>.md session.
    NOT unit-tested in v1 — exercised only in the L3 real run (Task 9).
    """
    def __init__(self, repo_root):
        self.repo_root = repo_root
    def dispatch(self, agent, payload):  # pragma: no cover (L3-only)
        raise NotImplementedError("Wire Claude Agent SDK in the L3 integration step.")
```

- [ ] **Step 4: Run it, verify it passes**

Run: `cd tools && python -m pytest orchestrator/tests/test_dispatcher.py -q`
Expected: PASS (3 tests).

- [ ] **Step 5: Commit**

```bash
git add tools/orchestrator
git commit -m "feat(orchestrator): dispatcher interface + StubDispatcher"
```

---

## Task 5: Declarative step registry + idempotent handlers

The worker only needs the step ORDER + a handler per step; v1 handlers are thin (call the dispatcher, return a StepResult). Handlers MUST be idempotent (safe to re-run after a crash).

**Files:**
- Create: `tools/orchestrator/steps.py`
- Test: `tools/orchestrator/tests/test_steps.py`

- [ ] **Step 1: Write the failing test**

```python
# tools/orchestrator/tests/test_steps.py
from orchestrator.steps import STEPS, step_by_index
from orchestrator.dispatcher import StubDispatcher

def test_steps_mirror_runbook_order():
    names = [s.name for s in STEPS]
    assert names[0] == "triage" and "impl" in names and names[-1] == "done"

def test_handler_is_idempotent(tmp_path):
    # a handler run twice produces the same single side effect
    marker = tmp_path / "m.txt"
    s = step_by_index(0)
    ctx = {"marker": marker}
    r1 = s.handler(ctx, StubDispatcher())
    r2 = s.handler(ctx, StubDispatcher())
    assert r1.ok and r2.ok
    assert marker.read_text().count("done") == 1   # not duplicated
```

- [ ] **Step 2: Run it, verify it fails**

Run: `cd tools && python -m pytest orchestrator/tests/test_steps.py -q`
Expected: FAIL — `No module named orchestrator.steps`.

- [ ] **Step 3: Implement the registry**

```python
# tools/orchestrator/steps.py
from dataclasses import dataclass
from typing import Callable, Dict, Any
from orchestrator.models import StepResult

@dataclass
class Step:
    name: str
    agent: str | None       # which agent the dispatcher runs (None = orchestrator-only)
    handler: Callable[[Dict[str, Any], Any], StepResult]

def _idempotent_marker(ctx, _disp) -> StepResult:
    """Demo handler proving idempotency: write the marker only if absent."""
    m = ctx.get("marker")
    if m is not None and not m.exists():
        m.write_text("done")
    return StepResult(ok=True)

def _dispatch_step(agent):
    def handler(ctx, disp) -> StepResult:
        out = disp.dispatch(agent, ctx.get("payload", {}))
        if out.get("paused_reason"):
            return StepResult(ok=False, paused_reason=out["paused_reason"])
        return StepResult(ok=bool(out.get("ok", True)), note=out.get("note", ""))
    return handler

# Order mirrors .claude/commands/pipeline.md (v1 = sequencing + durability;
# gate steps PAUSE for the human, handled by the worker).
STEPS = [
    Step("triage", "triage-agent", _idempotent_marker),
    Step("setup", None, _dispatch_step("__doctor__")),
    Step("refine", "brainstorm-agent", _dispatch_step("brainstorm-agent")),
    Step("spec", "spec-agent", _dispatch_step("spec-agent")),
    Step("impact", "impact-validator", _dispatch_step("impact-validator")),
    Step("doc-review", "doc-review-agent", _dispatch_step("doc-review-agent")),
    Step("gate1", None, _dispatch_step("__gate__")),
    Step("branch", "branch-agent", _dispatch_step("branch-agent")),
    Step("ready", None, _dispatch_step("__doctor__")),
    Step("impl", "executor-agent", _dispatch_step("executor-agent")),
    Step("verify", "reviewer-agent", _dispatch_step("reviewer-agent")),
    Step("gatep", None, _dispatch_step("__gate__")),
    Step("done", None, _dispatch_step("__archive__")),
]

def step_by_index(i: int) -> Step:
    return STEPS[i]

def step_count() -> int:
    return len(STEPS)
```

- [ ] **Step 4: Run it, verify it passes**

Run: `cd tools && python -m pytest orchestrator/tests/test_steps.py -q`
Expected: PASS (2 tests).

- [ ] **Step 5: Commit**

```bash
git add tools/orchestrator
git commit -m "feat(orchestrator): declarative step registry + idempotent handler contract"
```

---

## Task 6: Worker loop (happy path) — persist-before-work ordering

The ordering is the durability contract: mark RUNNING and persist BEFORE doing work; record DONE + checkpoint only AFTER the work. A gate step pauses.

**Files:**
- Create: `tools/orchestrator/worker.py`
- Test: `tools/orchestrator/tests/test_worker_happy.py`

- [ ] **Step 1: Write the failing test**

```python
# tools/orchestrator/tests/test_worker_happy.py
from orchestrator import worker, spine
from orchestrator.dispatcher import StubDispatcher
from orchestrator.models import StepStatus

def test_runs_until_first_gate_then_pauses(run_dir):
    repo, slug = run_dir
    disp = StubDispatcher()                       # all steps ok
    res = worker.run_until_pause(repo, slug, disp)
    cur = spine.load_cursor(repo, slug)
    # stops AT gate1 (index 6), paused for human
    assert res.paused_reason == "gate"
    assert cur.current_step == 6
    assert cur.step_status == StepStatus.PAUSED

def test_quota_pause_is_recorded(run_dir):
    repo, slug = run_dir
    disp = StubDispatcher(scripts={"spec-agent": {"ok": False, "paused_reason": "quota"}})
    worker.run_until_pause(repo, slug, disp)
    cur = spine.load_cursor(repo, slug)
    assert cur.step_status == StepStatus.PAUSED
    assert cur.paused_reason == "quota"
    assert cur.current_step == 3                  # spec step index
```

- [ ] **Step 2: Run it, verify it fails**

Run: `cd tools && python -m pytest orchestrator/tests/test_worker_happy.py -q`
Expected: FAIL — `No module named orchestrator.worker`.

- [ ] **Step 3: Implement the loop**

```python
# tools/orchestrator/worker.py
from orchestrator import spine, gitio, steps, crash
from orchestrator.models import RunCursor, StepStatus, StepResult

GATE_STEPS = {"gate1", "gatep"}

def run_until_pause(repo, slug, dispatcher, ctx=None) -> StepResult:
    ctx = ctx or {}
    while True:
        cur = spine.load_cursor(repo, slug)
        if cur.current_step >= steps.step_count():
            return StepResult(ok=True, note="complete")
        step = steps.step_by_index(cur.current_step)

        # exactly-once: a step already DONE just advances.
        if cur.step_status == StepStatus.DONE:
            _advance(repo, slug, cur)
            continue

        # gate steps pause for the human (async gates out of scope).
        if step.name in GATE_STEPS and cur.step_status != StepStatus.DONE:
            cur.step_status = StepStatus.PAUSED
            cur.paused_reason = "gate"
            spine.save_cursor(repo, slug, cur)
            gitio.checkpoint(repo, slug, f"paused at {step.name} (gate)")
            return StepResult(ok=False, paused_reason="gate", note=step.name)

        # 1) persist RUNNING *before* doing the work (crash here => re-run step)
        cur.step_status = StepStatus.RUNNING
        cur.paused_reason = None
        spine.save_cursor(repo, slug, cur)
        crash.maybe_crash("before_work", step.name)

        # 2) do the work (handler MUST be idempotent)
        result = step.handler(ctx, dispatcher)
        crash.maybe_crash("after_work", step.name)   # crash here => exactly-once test

        # 3) pause (e.g. quota) without advancing
        if not result.ok and result.paused_reason:
            cur.step_status = StepStatus.PAUSED
            cur.paused_reason = result.paused_reason
            spine.save_cursor(repo, slug, cur)
            gitio.checkpoint(repo, slug, f"paused at {step.name} ({result.paused_reason})")
            return result

        # 4) record DONE + checkpoint (the bookmark), then advance
        cur.step_status = StepStatus.DONE
        sha = gitio.checkpoint(repo, slug, f"{step.name} done")
        cur.last_good_commit = sha or cur.last_good_commit
        spine.save_cursor(repo, slug, cur)
        crash.maybe_crash("after_done", step.name)
        _advance(repo, slug, cur)

def _advance(repo, slug, cur: RunCursor):
    cur.current_step += 1
    cur.step_status = StepStatus.PENDING
    cur.paused_reason = None
    spine.save_cursor(repo, slug, cur)
```

- [ ] **Step 4: Add the no-op crash hook so imports resolve**

```python
# tools/orchestrator/crash.py
import os
# TEST-ONLY crash injection. In production CRASH_AT is never set, so this is a no-op.
def maybe_crash(point: str, step_name: str):
    target = os.environ.get("CRASH_AT")          # format: "<point>:<step_name>"
    if target and target == f"{point}:{step_name}":
        os._exit(137)                            # simulate SIGKILL (no graceful shutdown)
```

- [ ] **Step 5: Run it, verify it passes**

Run: `cd tools && python -m pytest orchestrator/tests/test_worker_happy.py -q`
Expected: PASS (2 tests).

- [ ] **Step 6: Commit**

```bash
git add tools/orchestrator
git commit -m "feat(orchestrator): durable worker loop (persist-before-work, gate/quota pause)"
```

---

## Task 7: Resume + exactly-once (the main event)

Prove crash-resilience deterministically: a child process runs the worker with `CRASH_AT` set to hard-exit at a chosen point; the parent restarts it and asserts correctness + no duplicated work.

**Files:**
- Create: `tools/orchestrator/tests/test_resume_exactly_once.py`, `tools/orchestrator/tests/_runner.py`

- [ ] **Step 1: Write a tiny runnable that drives the worker (test helper)**

```python
# tools/orchestrator/tests/_runner.py
# Invoked as a subprocess so we can SIGKILL-equivalent it via CRASH_AT.
import sys
from orchestrator import worker
from orchestrator.dispatcher import StubDispatcher

if __name__ == "__main__":
    repo, slug = sys.argv[1], sys.argv[2]
    # a side-effect step: append to a file each time the work actually runs
    sidecar = sys.argv[3]
    from orchestrator import steps
    from orchestrator.models import StepResult
    def counting(ctx, _disp):
        with open(sidecar, "a") as f:
            f.write("work\n")
        return StepResult(ok=True)
    # replace every non-gate step's handler with the counting one
    for s in steps.STEPS:
        if s.name not in ("gate1", "gatep"):
            s.handler = counting
    res = worker.run_until_pause(repo, slug, StubDispatcher())
    print("PAUSED" if res.paused_reason else "DONE")
```

- [ ] **Step 2: Write the failing resume + exactly-once tests**

```python
# tools/orchestrator/tests/test_resume_exactly_once.py
import os, sys, subprocess, pathlib
from orchestrator import spine
from orchestrator.models import StepStatus

def _run(repo, slug, sidecar, crash_at=None):
    env = dict(os.environ, PYTHONPATH=str(pathlib.Path("tools").resolve()))
    if crash_at:
        env["CRASH_AT"] = crash_at
    return subprocess.run([sys.executable, "tools/orchestrator/tests/_runner.py",
                           str(repo), slug, str(sidecar)],
                          capture_output=True, text=True, env=env)

def test_resume_continues_from_bookmark(run_dir, tmp_path):
    repo, slug = run_dir
    sidecar = tmp_path / "work.log"
    # crash hard right after step "spec" finishes its work, before DONE recorded
    r1 = _run(repo, slug, sidecar, crash_at="after_work:spec")
    assert r1.returncode == 137                     # killed, no graceful exit
    cur = spine.load_cursor(repo, slug)
    assert cur.current_step == 3                     # still on spec (not advanced)
    # resume: runs to the gate
    r2 = _run(repo, slug, sidecar)
    assert "PAUSED" in r2.stdout
    assert spine.load_cursor(repo, slug).current_step == 6

def test_exactly_once_no_duplicate_work(run_dir, tmp_path):
    repo, slug = run_dir
    sidecar = tmp_path / "work.log"
    _run(repo, slug, sidecar, crash_at="after_work:spec")   # crash after spec work
    _run(repo, slug, sidecar)                                # resume to gate
    # steps triage..doc-review = 6 work-steps before gate1; spec ran twice physically
    # but the resumed run must NOT double-count beyond the re-run of the crashed step.
    runs = (tmp_path / "work.log").read_text().count("work")
    # 6 distinct work steps; spec re-runs once after crash => 6 + 1 = 7 lines,
    # and the idempotency contract means no OTHER step repeats.
    assert runs == 7

def test_completed_step_not_rerun_on_restart(run_dir, tmp_path):
    repo, slug = run_dir
    sidecar = tmp_path / "work.log"
    _run(repo, slug, sidecar, crash_at="after_done:spec")    # crash AFTER done recorded
    before = (tmp_path / "work.log").read_text().count("work")
    _run(repo, slug, sidecar)                                # resume
    after = (tmp_path / "work.log").read_text().count("work")
    # spec was DONE before crash => not re-run; only steps 4 and 5 add work.
    assert after - before == 2
```

- [ ] **Step 3: Run them, verify they fail**

Run: `cd "$(git rev-parse --show-toplevel)" && python -m pytest tools/orchestrator/tests/test_resume_exactly_once.py -q`
Expected: FAIL — `_runner.py` not found / behavior absent.

- [ ] **Step 4: Make them pass**

The implementation already exists (Tasks 2–6 + the crash hook). Fix any path/ordering mismatch surfaced by the run. The persist-before-work ordering in `worker.py` is what makes `test_completed_step_not_rerun_on_restart` pass; the idempotent-handler contract is what bounds `test_exactly_once_no_duplicate_work`.

- [ ] **Step 5: Run them, verify they pass**

Run: `cd "$(git rev-parse --show-toplevel)" && python -m pytest tools/orchestrator/tests/test_resume_exactly_once.py -q`
Expected: PASS (3 tests).

- [ ] **Step 6: Commit**

```bash
git add tools/orchestrator
git commit -m "test(orchestrator): crash-injection resume + exactly-once (the main event)"
```

---

## Task 8: CLI wiring + doorbell resolver

**Files:**
- Create: `tools/orchestrator/resolver.py`
- Modify: `tools/orchestrator/cli.py`
- Test: `tools/orchestrator/tests/test_resolver.py`

- [ ] **Step 1: Write the failing resolver test**

```python
# tools/orchestrator/tests/test_resolver.py
from orchestrator import resolver

def test_lists_only_nonterminal_runs(run_dir):
    repo, slug = run_dir
    runs = resolver.resumable_runs(repo)
    assert slug in [r.slug for r in runs]

def test_fuzzy_match_resolves_phrase(run_dir):
    repo, _ = run_dir
    m = resolver.match(repo, "the demo thing")
    assert m and m.slug == "demo"

def test_ambiguous_returns_candidates(run_dir, tmp_path):
    repo, _ = run_dir
    # create a second run
    d = repo / "openspec" / "changes" / "demo-two"
    d.mkdir(parents=True)
    (d / "affected.yaml").write_text("feature: demo-two\nstatus: in-progress\nrepos: []\n")
    cands = resolver.candidates(repo, "demo")
    assert {"demo", "demo-two"} <= {c.slug for c in cands}
```

- [ ] **Step 2: Run it, verify it fails**

Run: `cd tools && python -m pytest orchestrator/tests/test_resolver.py -q`
Expected: FAIL — `No module named orchestrator.resolver`.

- [ ] **Step 3: Implement resolver + wire CLI**

```python
# tools/orchestrator/resolver.py
import pathlib, difflib
from dataclasses import dataclass
from orchestrator import spine

TERMINAL = {"archived", "done", "merged"}

@dataclass
class RunRef:
    slug: str
    status: str | None

def _all_runs(repo):
    base = pathlib.Path(repo) / "openspec" / "changes"
    for d in sorted(base.glob("*")):
        f = d / "affected.yaml"
        if f.exists():
            sp = spine.load_affected(repo, d.name)
            yield RunRef(d.name, sp.status)

def resumable_runs(repo):
    return [r for r in _all_runs(repo) if (r.status or "") not in TERMINAL]

def candidates(repo, query):
    runs = resumable_runs(repo)
    scored = sorted(runs, key=lambda r: difflib.SequenceMatcher(
        None, query.lower(), r.slug.lower()).ratio(), reverse=True)
    # keep those sharing a meaningful token with the query
    toks = {t for t in query.lower().split() if len(t) > 2}
    return [r for r in scored if any(t in r.slug.lower() for t in toks)] or scored

def match(repo, query):
    c = candidates(repo, query)
    return c[0] if c else None
```
```python
# tools/orchestrator/cli.py  — replace the body of main() handler section
import argparse, os
from orchestrator import resolver, worker
from orchestrator.dispatcher import RealDispatcher
from orchestrator import spine

def main(argv=None):
    p = argparse.ArgumentParser(prog="orchestrator", description="Durable pipeline orchestrator (v1).")
    sub = p.add_subparsers(dest="cmd", required=True)
    sub.add_parser("list", help="list resumable runs")
    sp_run = sub.add_parser("run"); sp_run.add_argument("target")
    sp_res = sub.add_parser("resume"); sp_res.add_argument("slug")
    sp_st = sub.add_parser("status"); sp_st.add_argument("slug")
    args = p.parse_args(argv)
    repo = os.environ.get("ORCH_REPO", os.getcwd())

    if args.cmd == "list":
        for r in resolver.resumable_runs(repo):
            print(f"{r.slug}\t{r.status}")
        return 0
    if args.cmd == "status":
        cur = spine.load_cursor(repo, args.slug)
        print(cur.model_dump_json(indent=2)); return 0
    if args.cmd in ("run", "resume"):
        slug = args.slug if args.cmd == "resume" else args.target
        res = worker.run_until_pause(repo, slug, RealDispatcher(repo))
        print("PAUSED:" + (res.paused_reason or "") if res.paused_reason else "COMPLETE")
        return 0
    return 1
```

- [ ] **Step 4: Run it, verify it passes**

Run: `cd tools && python -m pytest orchestrator/tests/test_resolver.py orchestrator/tests/test_cli_smoke.py -q`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add tools/orchestrator
git commit -m "feat(orchestrator): doorbell resolver + CLI run/resume/status/list"
```

---

## Task 9: L2 pilot replay + L3 real-run wiring note

**Files:**
- Create: `tools/orchestrator/tests/test_pilot_replay.py`

- [ ] **Step 1: Write the L2 replay test (uses the real pilot run, read-only)**

```python
# tools/orchestrator/tests/test_pilot_replay.py
import pathlib, pytest
from orchestrator import spine, resolver

HUB = pathlib.Path(__file__).resolve().parents[3]   # repo root
PILOT = "payment-settled-notification"

@pytest.mark.skipif(not (HUB / "openspec" / "changes" / PILOT / "affected.yaml").exists(),
                    reason="pilot run not present")
def test_pilot_is_loadable_and_resolvable():
    sp = spine.load_affected(HUB, PILOT)
    assert sp.feature == PILOT
    assert any(r.id.endswith("ostrich-notification") for r in sp.repos)
    assert resolver.match(HUB, "payment notification").slug == PILOT
```

- [ ] **Step 2: Run it, verify it passes**

Run: `cd "$(git rev-parse --show-toplevel)" && python -m pytest tools/orchestrator/tests/test_pilot_replay.py -q`
Expected: PASS (the pilot run exists in the hub).

- [ ] **Step 3: Document the L3 real-run handoff (no code yet)**

Add `tools/orchestrator/README.md` stating: L3 validation = implement `RealDispatcher.dispatch` against the Claude Agent SDK (run `.claude/agents/<agent>.md` as a session, return its YAML), then run ONE tiny real feature end-to-end and deliberately `CRASH_AT` it mid-run to confirm live resume. This is folded into the planned fresh A/B pilot.

```bash
git add tools/orchestrator/tests/test_pilot_replay.py tools/orchestrator/README.md
git commit -m "test(orchestrator): L2 pilot-replay fixture + L3 handoff note"
```

---

## Task 10: Full suite + Makefile verb

**Files:**
- Modify: `Makefile`

- [ ] **Step 1: Run the whole suite**

Run: `cd "$(git rev-parse --show-toplevel)" && python -m pytest tools/orchestrator/tests -q`
Expected: PASS (all tasks' tests green).

- [ ] **Step 2: Add a `make orch-test` verb**

```makefile
.PHONY: ... orch-test
orch-test: ## run the orchestrator test suite
	@python3 -m pytest "$(ROOT)tools/orchestrator/tests" -q
```

- [ ] **Step 3: Verify + commit**

Run: `make orch-test`
Expected: PASS.
```bash
git add Makefile
git commit -m "chore(orchestrator): make orch-test verb"
```

---

## Self-Review

**Spec coverage:** Python/`tools/orchestrator/` (Task 1) · home-grown runner over the committed spine (Tasks 2,3,6) · run cursor in sibling `run.yaml` (Task 2, resolves design §9 open item) · doorbell resolver (Task 8) · worker = separate process from agent sessions (subprocess model, Tasks 7,8) · commit-after-step bookmark (Task 3,6) · swappable dispatcher real|stub (Task 4) · L1 kill-everywhere + exactly-once + quota-sim + process-isolation (Tasks 6,7) · L2 pilot replay (Task 9) · L3 real-run note (Task 9). Deferred items (§5 security, webhook) correctly absent.

**Gap noted for the executor:** task-level resume (`tasks.md` checkboxes) is represented at the orchestrator boundary via the idempotent-handler contract; the executor's own `resume_point` already exists in its agent contract, so no new work here — the worker re-running a half-done `impl` step relies on the executor being idempotent, which Task 5's contract documents.

**Placeholder scan:** no TBD/TODO; every code step has complete code; `RealDispatcher.dispatch` is intentionally `NotImplementedError` (L3-only, documented) — not a placeholder but a scoped boundary.

**Type consistency:** `RunCursor`/`StepStatus`/`StepResult` field names consistent across spine.py, worker.py, steps.py; `Dispatcher.dispatch(agent, payload)->dict` consistent in StubDispatcher, RealDispatcher, and steps `_dispatch_step`.
