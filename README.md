# Launchpad

A small task list for practicing browser testing. Add a release check, mark it complete and switch filters to verify the same task across views. A reset button makes the exercise repeatable.

Built with Codex as a TestDriver screening demo. All tasks are fictional and stored in the current browser.

## Run locally

Use Node.js 20 or newer. There are no packages to install.

```sh
HOST=127.0.0.1 npm start
```

Open [localhost:3000](http://localhost:3000). To use a different port, set `PORT` before starting the server. Running `npm start` without a `HOST` setting binds to `0.0.0.0` for sandbox access.

## Try the test case

| Action | Expected result |
| --- | --- |
| Select **Reset demo**. | Three tasks appear, one completed. |
| Add `Verify release checklist`. | The new task appears at the end of the list. Total tasks increase to four. |
| Complete the new task. | The progress bar reads two of four. |
| Switch between **Active** and **Completed**. | Only **Completed** includes the new task. |
| Delete it and reload the page. | Three tasks remain. The deleted item stays deleted when browser storage is enabled. |

## Explore the code

- [Task state and rendering](public/app.js) handles filters, progress, task actions and local storage.
- [HTML](public/index.html) and [CSS](public/styles.css) define the form, keyboard controls and responsive layout.
- [Node.js server](server.mjs) serves the files in `public/`.

`npm run check` checks JavaScript syntax. The table above describes a manual test plan.
