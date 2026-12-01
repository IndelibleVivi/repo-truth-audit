# Repo Truth Audit — Repository Contract

This repository owns the canonical `repository-operational-truth-audit` Skill (`skills/repository-operational-truth-audit/`), its validators, architecture specs, and distribution tooling (`IndelibleVivi/repo-truth-audit`).

## Authority & Layout

- `skills/repository-operational-truth-audit/` — canonical Skill (`SKILL.md`, `references/`, `scripts/`, `LICENSE`).
- `docs/product-spec.md`, `docs/evidence-model.md`, `docs/current-state.md` — normative behavior, evidence grading, and active state.
- `docs/architecture/audit-runtime-model.json` — semantic model paired with README Mermaid and diagram SVG (verified by `scripts/validate_architecture.py`).
- `scripts/` — `common.py`, `validate_repository.py`, `validate_architecture.py`, `selftest.py`, `install_skill.py`.
- `evals/intent-lab/` — intent/subject evaluation harness (`check_intent_subject.py`).
- `LICENSING.md` — source-available SUL-1.0 (code/scripts) + CC BY-NC-SA 4.0 (docs/references); not OSI-approved open source.

## Non-Negotiable Invariants

1. **Operating modes:**
   - **Audit** and **Plan** modes are strictly read-only against target subjects.
   - **Operate** runs only on explicit user request and only within the explicitly authorized write/execution boundary.
2. **Single payload manifest:** `SKILL_PAYLOAD_FILES` in `scripts/common.py` is the sole authoritative list of shipped Skill files. Never replace it with `shutil.copytree` or an unselective directory hash.
3. **Architecture sync:** Whenever runtime phases, gates, or payload flow change, update `docs/architecture/audit-runtime-model.json`, README Mermaid, and the SVG together before finalizing.
4. **Reversible installation & ecosystem alignment:** `scripts/install_skill.py` installs/uninstalls cleanly without corrupting unrelated user skills. Keep host/tooling references aligned with **Servotab** (not legacy `Softpowers`) and use `skill-validate` rather than legacy `quick_validate.py` paths.

## Verification

Run before committing changes:

```bash
python3 scripts/validate_repository.py
python3 scripts/validate_architecture.py
python3 -m unittest discover -s tests -p 'test*.py'
python3 scripts/selftest.py
python3 evals/intent-lab/check_intent_subject.py
skill-validate skills/repository-operational-truth-audit
```

- When exercising external evaluation integrations (e.g., Skill Field Lab `migrate-v1`), keep checks offline and do not mutate external subject repositories without authorization.
