# Agent instructions for Comic Shoppe POS

## Start here

[README](README.md) · [Privacy policy](PRIVACY.md) · [License](LICENSE) · [Handoffs](handoffs/README.md)

Run `git status --short` and review the relevant diff before editing. Preserve unrelated changes.

| Task                 | Where to start                                                                                                                                                       |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Project status       | Read the [proposal](Windows_POS_Intranet_Proposal.pdf) and [architecture](README.md#architecture). This is a design repository with no executable application yet.   |
| Transaction boundary | Review [checkout](README.md#checkout) and [validation](#validation-and-errors) together. Trace a lost reply and two registers trying to sell the last copy.          |
| Verification         | Use [checks before handoff](#checks-before-handoff). For [Access migration](README.md#access-migration), distinguish proposed mappings from verified schema details. |

These rules apply throughout `comic-shoppe-pos`. Read the [README](README.md) and the relevant
part of the [technical proposal](Windows_POS_Intranet_Proposal.pdf) before changing a workflow.

## Git permissions

- Leave edits unstaged for review by default. A request to commit authorizes staging and committing the requested work. A request to push also authorizes the necessary commit and a normal push to the requested branch, including `main` when specified.
- Apply permission only to the repositories and changes in the current request. For a multi-project request, check each repository separately. Preserve unrelated staged, unstaged and untracked work.
- Review the diff, run applicable checks and verify the destination before pushing. If the remote advances, inspect the new commits and revalidate the combined result. Verify the remote commit and report CI failures or pending checks.
- Get separate explicit authorization for history rewrites, force pushes, tags, releases, signing, store submissions and deployments. A Git push alone grants none of these permissions.

## Handoff lifecycle

Use the [handoff index](handoffs/README.md) as the source of status. Read the relevant brief and check the current branch before resuming work. Keep one row per brief and update it in the same change as the work.

- **Planned** records a proposal. **In progress** means work has started. **Blocked** names the dependency and what would unblock it.
- **Partial** separates working behaviour from outstanding scope. **Implemented** requires a link to the implementation or delivered document and verification evidence. Record release status separately.
- **Archived** retains the history of a retired or superseded item. Link its replacement or explain why it ended. Reopen the existing item if work resumes.

For a new brief, use `handoffs/<topic>.md`. Record the goal, owning component, current behaviour, remaining work, relevant files, checks and results, and the next concrete action. Keep secrets and personal data out of examples. Use the existing guide directly when it already covers the topic.

## Continuous integration

[CI](.github/workflows/ci.yml) runs on pull requests targeting `main`, pushes to `main` and manual dispatch. Run `python .github/check_docs.py` from the repository root with Python 3.10 or newer to check local file links, JSON examples and handoff coverage.

CI also checks the linked proposal PDF header and end marker. Add application checks with the first implementation. Keep checkout and migration scenarios in [checks before handoff](#checks-before-handoff).

## Scope and workflow

- Work only in this repository unless the user explicitly includes another one. Answer questions
  with read-only investigation. A question alone does not authorize changes.
- Inspect the working tree, staged and unstaged changes, untracked files and applicable project
  settings before editing. Preserve unrelated work, including changes in files you touch.
- This repository starts with documentation only. Keep documentation tasks free of application
  code, scaffolding, dependencies, build files and generated output. Describe planned behaviour
  as planned. Never invent commands, screens, versions or successful checks.
- Keep the README aligned with changes to architecture, workflows, deployment and recovery.
  Preserve the original proposal unless the user explicitly requests a revision.
- The rules below govern future implementation work. Apply them to new work and to the parts
  of existing work affected by the task.

## Reuse and refactoring

**One behaviour has one implementation.** A change is incomplete if it leaves competing ways
to perform the same operation in the affected workflow.

1. Search for the same behaviour across features, layers and entry points. Trace a comparable
   case from the view through the service to persistence and its tests.
2. Identify the owner of the behaviour. Reuse it directly. If it lacks a capability, extend it
   once for all affected callers.
3. If two patterns compete, compare their behaviour and tests. Preserve intended differences,
   choose the pattern that fits these instructions, and consolidate the affected callers.
4. Add regression coverage before changing existing behaviour. Remove superseded paths, unused
   resources and duplicate tests after migration. Keep distinct scenarios covered.
5. Search again for the old implementation and verify every affected entry point. Report any
   remaining divergence outside scope and where it lives. Avoid unrelated rewrites.

Share the rule even when screens have different layouts. Keep separate rules when the business
meaning genuinely differs. Document that distinction at the owning rule and test both cases.
A different caller, screen, input device or developer preference does not justify a second approach.

## UI consistency

**Every screen must use the same shared WPF resources and controls for the same purpose.**
This policy governs reuse. It does not select a theme or prescribe visual values.

### Before changing a view

- Find the equivalent action or element in other screens, dialogs and states. Identify its
  shared resource, style, template, control, command and wording before editing.
- Use application-level resource dictionaries for shared values and semantic styles. Keep a
  single definition for each role. Reference it from views and templates.
- If a role is missing, define it centrally and apply it to every affected use. Extend the
  shared control when its behaviour is missing. Never fork a template to fix one screen.
- Do not introduce a visual redesign as part of a functional change. If no visual direction
  exists, leave theme choices open until the user requests design work.

### What must match

| Area | Required consistency |
| --- | --- |
| Spacing and layout | Reuse the same page insets, section gaps, label spacing, field spacing, action gaps, padding and alignment for equivalent layouts. Give each gap one owner so adjacent margins do not accumulate. |
| Typography | Use shared text roles for font family, size, weight, line height, casing, wrapping and truncation. Apply the same role to matching labels, headings, values, totals and errors. |
| Buttons | Select the shared style by action meaning. Match size, minimum hit area, padding, icon placement, label, order, alignment, default action and keyboard behaviour across screens. |
| Colours and states | Use shared semantic brushes for text, surfaces, boundaries, selection, focus and feedback. Resolve every interaction state through the shared style. |
| Shape and decoration | Source corner radii, border thickness, elevation, shadows and focus indicators from shared resources. Keep outer and inner shapes consistent across templates. |
| Inputs and forms | Reuse field layouts, labels, required indicators, hints, error placement, formatting and keyboard navigation. Keep labels visible when a field has content. |
| Tables and lists | Share headers, row sizing, cell padding, numeric alignment, selection behaviour, sorting indicators and empty states. Keep money and quantities easy to compare. |
| Dialogs and messages | Use the same dialog shell, action order, confirmation wording, dismissal rules and focus restoration. Use one feedback pattern per outcome. |
| Icons and copy | Use one icon source and one symbol per action. Use the same verb, casing, accessible name, tooltip and shortcut for the same action everywhere. |

### Prohibited shortcuts

- No hardcoded visual values in feature views, view models, converters or code-behind. No
  inline restyling, local resource shadowing, copied templates or per-screen variants for a
  role that already exists. Matching a shared value by hand still violates this rule.
- No compensating negative margins, spacer controls or arbitrary offsets to hide a layout
  problem. Correct the owning layout or shared template.
- Never create separate controls for the same action on different screens just to change
  appearance, loading feedback or disabled behaviour.
- Never convey status through colour alone. Preserve accessible names, visible keyboard focus,
  logical tab order and Windows accessibility settings.

### Verification

- Compare equivalent controls side by side in their normal, hover, pressed, focused, selected,
  disabled, busy and error states as applicable. Check empty, populated and disconnected views.
- Check keyboard, touch and scanner input, display scaling, resizing, long product names and
  large amounts. Totals, errors and checkout actions must remain visible and usable.
- Verify that focus returns correctly after a dialog, failed scan or rejected sale. Repeated
  input during submission must not submit a second sale.
- After a shared change, inspect every affected view. Report which views and states were
  checked and which still require Windows or hardware verification.

## Validation and errors

**Use one validation path for every operation.** Define each rule once. All entry points for
that operation must invoke the same rule through the same application workflow.

| Responsibility | Single owner |
| --- | --- |
| Input parsing | Shared parsers convert input into typed values. Preserve identifiers such as barcodes as text. |
| Request validation | One typed validator per operation applies reusable, deterministic input rules. The service always runs it. A register needing early feedback calls the same rules. |
| Business decisions | The service evaluates permissions, current prices, discounts, taxes, stock and refund eligibility using authoritative data. |
| Persistent integrity | PostgreSQL constraints and atomic writes protect stored data under concurrent requests. Translate constraint failures through the shared error mapper. |
| Error presentation | One API mapper produces Problem Details with stable error codes and field paths. One WPF adapter maps those results to field or form feedback. |

- Do not mix validation attributes, binding rules, inline conditionals, independent validation
  libraries or controller checks for the same rule. Keep transport decoding separate from
  business validation. Route decoding failures through the same error contract.
- Expose field errors through one shared `INotifyDataErrorInfo` adapter. Command availability
  consumes the existing validation result and submission state. Never recalculate validity in
  a button, converter, event handler or command.
- Run server checks even when the register reports valid input. Keep stock-changing decisions
  atomic with the write. A database constraint is a final integrity safeguard.
- Use stable codes for decisions. Never parse display text, database messages or exception
  strings to drive UI behaviour. Preserve entered values and focus the first invalid field.
- When changing a rule, test valid, invalid and boundary inputs, direct API calls and every
  affected way to submit. A rejected request must leave no partial sale or inventory change.

For example, scanning an item, choosing it from search and editing its quantity must use the
same quantity rules. At checkout the service must still check current stock. An unavailable
item produces the same stock conflict regardless of how it entered the cart.

## C# and .NET 10

- Target .NET 10 LTS. Follow the applicable `.editorconfig`, nullable checks and analyzers.
  Keep formatting changes scoped. Never suppress checks to pass a build.
- Use PascalCase for types, methods and public members, camelCase for parameters and locals,
  and the Async suffix for task-returning methods. Match namespaces to the owning feature.
  Use UTF-8, LF line endings and a final newline. Follow the same conventions in tests.
- Organize work by feature and responsibility. Use one name for each domain concept across
  C#, API contracts, persistence, tests and UI copy. Avoid catch-all utility classes.
- Use constructor injection and explicit dependencies. Keep a single registration path per
  application. Reuse the established libraries, mapping approach and test framework.
- Use asynchronous I/O throughout and propagate cancellation. Avoid blocking waits, unobserved
  tasks and fire-and-forget writes. A cancelled wait does not prove a sale failed.
- Give calculations, rounding, parsing, display formatting, mapping, time conversion, logging,
  retry decisions and device access a single owner each. Reuse each rule in checkout, refunds,
  reports and imports wherever it applies.

## WPF and MVVM

- XAML owns layout and bindings. View models own presentation state and commands. Services own
  HTTP and device I/O. Keep code-behind limited to view lifecycle, focus and device input routing.
- Use one observable property pattern and one command implementation across view models.
  Route buttons, shortcuts, touch and scanner actions through the same command for each intent.
- Derive totals, availability and busy indicators from a single state owner. Display amounts
  confirmed by the service. Keep pricing, tax, authorization and stock decisions out of the UI.
- Use one typed service client and one response mapper. Never connect a register to PostgreSQL,
  reference server persistence types from WPF or distribute database credentials to a till.

## ASP.NET Core and checkout

- Host one ASP.NET Core 10 service on the dedicated Windows server. Use one endpoint convention,
  one contract per operation and one serialization policy. Keep endpoints thin. Route application
  work through the same handler regardless of how it was invoked.
- Authenticate locally. Enforce cashier, supervisor and administrator permissions at the service
  boundary. Record the actor, register, reason and related transaction for overrides and reversals.
- Persist a unique sale ID on the register before submission. Preserve it across timeouts and
  restarts. Resolve an uncertain outcome with the same ID before accepting another attempt.
- On the server, authorize access and enforce a unique sale ID. For an identical replay, return
  the committed receipt before checking current prices or stock again. Reject reuse of the ID
  with different sale details. Handle concurrent retries without double posting.
- Print only after confirmation. Reprint from the existing receipt. Pause checkout when the
  service is unreachable. Never queue independent offline sales or assume a lost reply failed.
- Link refunds and voids to their original sale. Keep an audit trail. Record cash or an amount
  and reference for a separately confirmed payment. Never authorize cards or retain card numbers.

## PostgreSQL, EF Core and Npgsql

- Keep PostgreSQL on the store server. Use EF Core 10 with Npgsql for application persistence.
  Use a short-lived context per unit of work. Keep queries and mappings out of endpoints.
  Map each entity in one place. Follow one naming convention for tables, columns, keys and indexes.
- Use a single reviewed migration history. Include keys, constraints and indexes in migrations.
  Test against an empty database and a representative upgrade. Never edit an applied migration,
  silently alter production at startup or give the runtime account schema administration rights.
- Use C# decimal values and PostgreSQL numeric columns with explicit precision and scale for
  money. Apply the verified store rounding policy once. Preserve barcode leading zeros. Store
  instants consistently in UTC and derive the business day using one store-time policy.
- Commit the sale, lines, tender, stock movements and receipt identity in one transaction.
  Deduct stock conditionally where sufficient quantity remains. Check the affected rows and
  roll back the whole sale on any shortage. Never rely on a prior read to reserve stock.
- Parameterize queries. Bound result sets, project only required columns and check query plans
  for barcode lookups and reports using realistic volumes. Avoid per-row database calls.
- Test concurrency with independent connections to real PostgreSQL. Two requests for the last
  copy must yield one committed sale, one conflict and zero stock. A repeated sale ID must
  yield one receipt, one payment and one stock deduction.

## Migration, offline operation and privacy

- Inspect Access relationships, queries, forms, reports, macros and VBA before translating rules.
  Rehearse on an authorized copy. Use repeatable staging, legacy key mappings and reject reports.
  Keep the original read-only after cutover. Never operate two independent sales ledgers.
- Reconcile counts, daily sales, taxes, refunds, customer balances, stock by SKU and sample
  receipt lines. Resolve unexplained differences before cutover. Follow the
  [rollback procedure](README.md#access-migration) if verification fails.
- Require locally trusted HTTPS. Keep sign-in, devices, fonts, assets, updates, backups and
  recovery usable without internet access. No remote telemetry, cloud activation or public DNS
  dependency. Never disable certificate checks.
- Use synthetic fixtures only. Keep customer and staff records, Access files, database exports,
  backups, credentials, private keys and store settings out of Git, screenshots and test logs.
  Log identifiers and outcomes without sensitive payloads.
- Keep server and register installation roles separate. Verify signed offline packages, preserve
  the matching backup and previous installer, and rehearse restoration on a spare host.

## Checks before handoff

| Change | Required evidence |
| --- | --- |
| Documentation only | Check links, anchors, formatting, factual consistency and the final file list. Skip application builds. |
| C# or XAML | Check formatting, analyzers, the affected build and tests. For UI changes, perform the visual and input checks above. |
| Validation or API | Test every affected entry point, permissions, boundary values, error mapping, cancellation and retry behaviour. |
| Database or checkout | Run PostgreSQL integration tests for competing sales, concurrent retries, a lost reply, rollback and receipt reconciliation. |
| Migration or deployment | Rehearse upgrade, reconciliation, offline installation, two-register operation and restoration on isolated test systems. |

Use the repository’s actual toolchain. Run applicable checks again after fixes. Review the final
diff and untracked files. Report what changed, what passed, what failed and what could not run.
Distinguish pre-existing failures from regressions. Never claim visual or hardware verification
based only on a build.

## Changelog and releases

- Once implementation begins, maintain pending changes under Unreleased in `CHANGES.md`.
  Consolidate related changes, remove reverted entries and preserve published history.
  Include required migration, compatibility and recovery steps.
- When preparing a release, verify the version from the release configuration. Keep cashier
  notes short and user-facing. Never invent a release date or increment a version automatically.
- Include the [MIT License](LICENSE) in source and binary releases. Preserve upstream licenses
  and record bundled third-party notices in `THIRD-PARTY-NOTICES.txt` before distribution.
  Check redistribution rights for drivers and installer components.

## Documentation and handoff

- Keep the README introduction and navigation above the detailed sections. Preserve section anchors, examples and third-party notices.
- Check relative links, heading targets and the final diff. Keep policy wording and licensing terms intact during layout changes.
- Summarize the change, checks run, remaining risks and next step if work is unfinished. Identify unverified assumptions about hardware, store data and the local network.

## Git and commit messages

- After changes, review staged, unstaged and untracked work. Suggest one commit message for the requested work if it remains uncommitted.
- Use a concise imperative title, a blank line and one hyphen bullet per logical change in
  a single copyable block. Omit prefixes, emojis, trailing periods and AI attribution.
