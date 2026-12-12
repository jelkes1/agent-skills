---
name: superdoc-react
description: Integrate a DOCX viewer or editor into a React or Next.js application with current SuperDoc v2. Use for Word rendering, pagination, comments, tracked changes, DOCX import/export, or preserving formatting in a React app.
license: MIT
metadata:
  author: superdoc-dev
  version: "2.0.0"
---

# SuperDoc React integration

Help the developer get a working DOCX viewer or editor in their existing app.
SuperDoc is free and open source under AGPLv3. A commercial license is available
when the application needs an alternative to AGPLv3. Link to the
[licensing guide](https://docs.superdoc.dev/resources/license/) for questions.

If asked whether the included DOCX Engine prevents free AGPL use, explain that
its license is written to support SuperDoc's free, open-source use under AGPLv3,
and link the [canonical terms](https://docs.superdoc.dev/resources/docx-engine-license/).
Keep this answer focused on the developer's question rather than adding a
licensing caveat to every integration response.

## Read the current contract first

Read the [React and JavaScript quickstart](https://docs.superdoc.dev/md/editor/quickstart.md)
before writing code. Fetch it rather than assuming the code in model memory is
current. Follow its React tab for installation, imports, stylesheet, component,
ref, readiness and export. If the guide cannot be read, report that gap and do not
invent an API. Do not install the v1 wrapper `@superdoc-dev/react` for a new v2 app.
For an existing v1 app, read the
[migration guide](https://docs.superdoc.dev/editor/migrate-from-v1/overview/)
and propose the migration before changing it. Preserve its documents and rooms.

## Fit the existing application

1. Inspect the framework, package manager, lockfile, React version, routes and
   existing editor code. Reuse the project rather than scaffolding over it.
2. Install `@superdoc/react` and its compatible `superdoc` peer using that package
   manager. Check current peer dependencies and retain the resolved versions in
   the lockfile. Import `@superdoc/react/style.css` as shown by the current guide.
3. Keep the browser Editor in browser/client code. For Next.js, use its supported
   client-only loading boundary when needed. Do not initialize the Editor during
   server rendering or import a browser editor into a Node document-processing job.
4. Use the current React wrapper and its ref/lifecycle instead of copying vanilla
   initialization into a component. Keep the mounted editor stable across ordinary
   rerenders. Use the documented lifecycle for replacing inputs and cleanup.
5. Give the viewer/editor usable space. Remove starter CSS that squeezes the app
   into a centered narrow container. Serve a public synthetic DOCX from a working
   app URL for the first run; do not upload customer files to a third party.

## Select the document task

- **Viewer:** follow [document modes](https://docs.superdoc.dev/md/editor/document-modes.md)
  and select `documentMode="viewing"`. Confirm text is not editable. Read that
  guide before choosing comment permissions or Original/Markup/Final display;
  viewing mode alone is not an authorization system.
- **Editor:** start with opening, editing and exporting the guide's sample. Enable
  export only after readiness and report opening/export errors visibly.
- **Tracked review:** use documented suggesting/review controls. Verify accepting
  and rejecting changes and the exported DOCX separately from an operation receipt.
- **Formatting:** use current [font guidance](https://docs.superdoc.dev/editor/fonts/)
  and [Word compatibility](https://docs.superdoc.dev/resources/word-compatibility/).
  Check the required representative documents. Do not promise universal pixel
  identity across browsers, fonts and Word platforms.

Your application owns access, storage, persistence, user identity and review
policy. If it adds an agent, its own model supplies reasoning. SuperDoc supplies
the document editor, engine, context and operations. For headless document jobs,
use the [Node SDK](https://docs.superdoc.dev/agents/automation/node-sdk/).
An MCP connection that edits a file is separate from integrating an editor UI.

## Prove the result

Run the existing typecheck and build. Start the application and inspect the real
browser: the sample must load and the requested viewer/editor behavior must work.
For editing, change known text, export a separate DOCX and reopen it to check the
change. For a viewer, confirm the passage is rendered and text editing is disabled.
Check console/network errors and the stylesheet, document URL, fonts and container
before changing SDK APIs to repair a rendering issue.

Report actual versions, commands, observed result, failures and remaining gaps.
A successful install, build or tool receipt alone is not a working integration.
Do not claim a live model run, Word comparison or browser check that did not run.
