---
name: roadmap-check
description: >-
  Use this skill whenever the user says "체크 N", "N단계 완료", or asks to mark a
  curriculum roadmap item as completed in README.md (e.g., "체크 1", "1단계 완료",
  "체크 1, 2"). Updates "- [ ]" to "- [x]" for the matching numbered item in
  README.md, commits the change, and pushes to origin/main.
---

# Roadmap Checklist Auto-Check Workflow

Automatically checks off completed curriculum steps in `README.md`, commits the update, and pushes it to `origin/main`.

## Trigger Examples

- `"체크 1"`
- `"1단계 완료"`
- `"체크 3"` / `"3단계 완료"`
- `"체크 1, 2"` / `"1, 2단계 완료"`

## Steps

1. **Parse Step Number(s)**:
   - Extract the target step number(s) `N` (valid range: `1`–`11`) from the user's request.
   - If the number is out of range or ambiguous, ask the user to clarify before editing.

2. **Inspect `README.md`**:
   - Read `README.md` in the repository root and find the checklist line starting with:
     `- [ ] **<N>.`
   - If the item is already marked `- [x] **<N>.`, inform the user that step `N` is already checked and stop without creating an empty commit.

3. **Update `README.md`**:
   - Replace `- [ ] **<N>.` with `- [x] **<N>.` for each requested step, leaving all other lines unchanged.

4. **Verify Diff**:
   - Run `git diff README.md` to confirm only the intended checklist line(s) changed.

5. **Commit and Push**:
   - Stage only `README.md`: `git add README.md`
   - Commit with message:
     - Single step: `로드맵 <N>단계 완료 체크`
     - Multiple steps: `로드맵 <N1>, <N2>단계 완료 체크`
   - Push to remote: `git push origin main`

6. **Report Result**:
   - Concisely report the checked step title(s), commit hash, and push status to the user.
