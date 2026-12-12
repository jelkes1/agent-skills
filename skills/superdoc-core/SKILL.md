---
name: superdoc-core
description: Integrate a DOCX viewer or editor into a browser application using current SuperDoc v2. Use for vanilla JavaScript, Word rendering, pagination, document viewing, comments, tracked changes, or DOCX import/export. Route React and server automation to their maintained guides.
license: MIT
metadata:
  author: superdoc-dev
  version: "2.0.0"
---

# SuperDoc browser integration

Build a working DOCX viewer or editor in the developer's application.
SuperDoc is free and open source under AGPLv3. A commercial license is available
when the application needs an alternative to AGPLv3. Use the
[licensing guide](https://docs.superdoc.dev/resources/license/) for questions.

If asked whether the included DOCX Engine prevents free AGPL use, explain that
its license is written to support SuperDoc's free, open-source use under AGPLv3,
and link the [canonical terms](https://docs.superdoc.dev/resources/docx-engine-license/).
Keep this answer focused on the developer's question rather than adding a
licensing caveat to every integration response.

## Read before coding

Read the current [quickstart](https://docs.superdoc.dev/md/editor/quickstart.md)
and [configuration](https://docs.superdoc.dev/md/editor/configuration.md) before
writing integration code. Fetch the guides rather than guessing from old examples.
If they are unavailable, state the limitation. Do not invent options or APIs.

Inspect the existing application, package manager, lockfile and framework. Use
its existing project and components. The browser package is `superdoc`; React
uses `@superdoc/react` and a compatible `superdoc` peer. For Vue, follow current
[package compatibility](https://docs.superdoc.dev/resources/package-compatibility/)
rather than inventing a wrapper or allowing duplicate Vue runtimes.

Use the guide's `SuperDoc` import, `superdoc/style.css`, provided DOM container,
readiness callback and error handling. Initialize only after the browser container
exists, preserve the instance through ordinary UI updates, and destroy it when the
owning view is removed. A server-rendered route needs a client-only boundary.

## Match the task

- **DOCX viewer:** read [document modes](https://docs.superdoc.dev/md/editor/document-modes.md)
  and choose `documentMode: 'viewing'`. Check text editing, comments and the
  Original/Markup/Final view independently. Modes do not replace server authorization.
- **DOCX editor:** open the public sample, make a known edit and export a separate
  Word file. Enable export after readiness and preserve the original input.
- **Tracked review:** follow current commenting and tracked-change guides and
  test the requested review decisions in the saved DOCX.
- **Layout:** give the editor usable dimensions, import the stylesheet, and
  check document loading and [fonts](https://docs.superdoc.dev/editor/fonts/).
  Use [Word compatibility](https://docs.superdoc.dev/resources/word-compatibility/)
  to explain supported features and limits. Do not promise every document will
  render identically across Word platforms and browser/font environments.

Use the [Node SDK](https://docs.superdoc.dev/agents/automation/node-sdk/) for
server-side document jobs. A browser editor, headless SDK, app-integration skill
and MCP file-editing connection serve different tasks. If adding an agent, the
application brings its own model, prompts and orchestration; SuperDoc supplies
document context and operations. Preserve the application's permissions and
review policy. Do not add a provider, document upload or telemetry by assumption.

## Verify and hand back

Run the project's typecheck/build and the actual app. Inspect a public synthetic
DOCX in the browser. For a viewer, confirm reading works and text editing is
disabled. For editing, change known text, export a separate DOCX and reopen it to
verify the edit. Inspect errors and actual request destinations. A successful
install, build, tool receipt or file download alone does not prove the task worked.

Record package versions, test input, checks, observed result, failures and gaps.
Do not claim Word rendering parity or a coding-client/model test without evidence.
