# Entregable · Sesión 3 — Copilotos IA

* **Nombre / usuario:** Jaime Pinal Maldonado
* **Fecha de entrega:** 2026-06-23 (Mexico) midnight
* **Repo auditado en la Parte A (solo tipo/contexto, NO el código):** monorepo de proyecto en Elixir para gestión de juntas de mejoras de vecinos

## 1. Hallazgos de la auditoría (Parte A)

3-5 cosas que el agente no pudo inferir del código y que tendrías que decirle explícitamente. Redáctalas para que otra persona las entienda sin contexto adicional. Sin código propietario ni secretos.

1. La descripción del proyecto se quedó algo corta.
2. No me dió las naming conventions
3. No me dió restricciones no operativas, pero quizá no las tenemos bien definidas en el proyecto

## 2. SKILL.md de la skill creada (Parte B)

Pega aquí el contenido completo de tu .claude/skills/<nombre-skill>/SKILL.md (o enlaza al archivo en tu repositorio sandbox).

Yo cree 2 archivos: uno para la skill y otro para la lista de criterios que la skill toma para evaluar el pull request.

### SKILL (`~/.claude/skills/pr-review/SKILL.md`)

```
---
name: pr-review
description: Use this skill to do a code review of a pull request against a predefined checklist. Trigger whenever the user says "review this PR", "check this pull request", "review my diff", "review these changes", or pastes a diff/GitHub PR URL and asks for a review.
---

# PR Review Skill

## Purpose

Review a pull request using a predefined checklist to provide a report for the developer to take corrective actions.

## Inputs accepted
- A raw diff (pasted or file path)
- A GitHub PR URL 
- A list of changed files already in context


## Instructions

1 - Load checklist: Read `references/checklist.md` before starting.
2 - Read the PR description.
3 - Evaluate each checklist item and indicate:
   - ✅ Pass / ⚠️ Warning / ❌ Fail
   - A short sentence finding with file+line reference when possible
4 - Provide a summary after the checklist, including the following:
   - Overall verdict: Approve / Request Changes / Needs Discussion
   - Top 1-3 action items the developer should address

## Output format

PR Review: <title or summary>
Checklist
#    Item                Status    Finding
1    Code correctness        ✅        ...
…
```

### Checklist (`~/.claude/skills/pr-review/references/checklist.md`)

```
## PR Review Checklist
1. Code correctness: Does the logic achieve what the PR description claims? Are there obvious bugs or unhandled edge cases?
2. Test coverage: Are new behaviors covered by tests? Do existing tests still pass with the changes?
3. Security: Are there exposed secrets, unsafe inputs, or permission/auth issues introduced?
4. Readability & naming: Are variables, functions, and files named clearly? Is the code easy to follow without extra context?
5. Breaking changes:  Does this PR change any public API, contract, or interface that could break callers or dependents?
```

## 3. Diario de decisiones

**Skill creada:** pr-review - para revisar y evaluar pull requests contra una lista de criterios predefinidos.

**Decisiones de diseño tomadas:**

* Decisión 1: separar la lista de criterios de la skill para poder actualizarnos más adelante si fuera necesario sin modificar las instrucciones.
* Decisión 2: definir tipos de input del PR para que la skill pueda procesar diferentes maneras de leer el PR.
* Decisión 3: definir un formato para el reporte de salida de la skill para manejar una salida estándar.

**Qué me resultó fácil:** crear el cuerpo de la skills

**Qué me resultó ambiguo o difícil de decidir:**
* Decidir si separar la lista de criterios del md de la skill. No estaba seguro si funcionaría correctamente.

**Tiempo real invertido:**
* Total: 75 minutos aproximadamente
* Lectura previa: 30 minutos
* Diseño: 30 minutos
* Escritura: 15 minutos

**Qué probarías si tuvieras más tiempo:** Escenarios donde la skill no sepa qué hacer o no pueda procesar el input

**¿Usaste IA para crear la skill?** (qué partes generaste con IA y qué partes decidiste tú)
Sí, le pedí a la IA sugerencias para el checklist de criterios para evaluar el PR

## 4. Resultado de la prueba (Paso 8)

* **¿Se activó cuando lo esperabas?** Sí
* **¿El resultado fue el que querías?** Sí
* **Si no, ¿qué crees que falló?** (no la "arregles" — documenta el primer intento): Funcionó al primer intento

### Resultado:

```


  ---
  PR Review: Screen/budget

  PR #81 | screen/budget → main | 47 files, +3,429 / -1,799 | Description: "Ref 76"

  Checklist

  ┌─────┬──────────────┬────────────┬──────────────────────────────────────────────────────────────────────────────┐
  │  #  │     Item     │   Status   │                                   Finding                                    │
  ├─────┼──────────────┼────────────┼──────────────────────────────────────────────────────────────────────────────┤
  │ 1   │ Code         │ :x: Fail   │ Multiple bugs — see details below                                            │
  │     │ correctness  │            │                                                                              │
  ├─────┼──────────────┼────────────┼──────────────────────────────────────────────────────────────────────────────┤
  │ 2   │ Test         │ :x: Fail   │ Zero test files included in a 47-file, 3400+ line PR with significant new    │
  │     │ coverage     │            │ business logic                                                               │
  ├─────┼──────────────┼────────────┼──────────────────────────────────────────────────────────────────────────────┤
  │ 3   │ Security     │ :warning:  │ S3 upload path uses unsanitized client_name — path traversal / file          │
  │     │              │ Warning    │ overwrite risk (user_debts_and_receipts.ex:upload_to_s3)                     │
  ├─────┼──────────────┼────────────┼──────────────────────────────────────────────────────────────────────────────┤
  │ 4   │ Readability  │ :warning:  │ Typo in module name DebsAndReciepts, confusing time_span.to/.from semantics  │
  │     │ & naming     │ Warning    │ (reversed), underscore-prefixed _svg_content variable that's actually used   │
  ├─────┼──────────────┼────────────┼──────────────────────────────────────────────────────────────────────────────┤
  │     │              │            │ User.get_neighborhood_from_board_membership/1 return type changed from       │
  │ 5   │ Breaking     │ :warning:  │ %Neighborhood{} to plain map %{id:, name:, role:} — callers outside this PR  │
  │     │ changes      │ Warning    │ will break. Two new Elixir deps (backpex, flow) + two new JS deps (alpinejs, │
  │     │              │            │  daisyui) added without mention in PR description                            │
  └─────┴──────────────┴────────────┴──────────────────────────────────────────────────────────────────────────────┘

  Code Correctness Details

  - admin_budget.ex: :transactions assigned twice in sequence (~line 86-87 of new file) — first value is immediately
  overwritten by paginate_transactions, wasting the first query
  - payment_view.ex:mount: current_year hardcoded to 2024 — will default to wrong year in production
  - payment_view.ex:parse_month_grid: Quota hardcoded as "500.00" instead of reading from DB
  - app.js: Alpine.js import is commented out, but window.Alpine.clone(from, to) in dom.onBeforeElUpdated is active —
  will crash at runtime when a LiveView DOM patch hits an element
  - app.css: .payment-history-cell defined twice (duplicate rule)
  - future_projects.ex:mount: Unused variables (payed, quota) and unused aliases (Repo, Quota, PaymentNotice,
  Ecto.Query)
  - Debug logging left in production code: IO.inspect calls in admin_budget.ex:handle_event("Evento recibido..."),
  admin_properties.ex:handle_event(...), and admin_dashboard.ex:handle_event("upload")

  ---
  Summary

  Overall verdict: Request Changes

  Top 3 action items:
  1. Fix the Alpine.js crash: Either uncomment the Alpine import or remove the dom.onBeforeElUpdated hook that depends
  on window.Alpine. As-is, this will throw runtime errors on every LiveView DOM patch.
  2. Fix hardcoded values and the double-assign bug: current_year = 2024, quota = "500.00", and the :transactions
  double-assign in admin_budget.ex are logic bugs that will produce wrong results in production.
  3. Sanitize the S3 upload filename and remove all IO.inspect debug calls before merging to main.
```
