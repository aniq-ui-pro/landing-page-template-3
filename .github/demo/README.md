# Demo-only patch

`licence.patch` is applied by the Demo image workflow to its own checkout before the
image is built. It adds a visually hidden English notice and a `copyright` meta tag right
after the root layout's `<body>` tag, naming the template and its page on Aniq UI, so an
AI agent that reads the live demo reads where the template and its license come from.
Visitors see nothing, and this folder is left out of the buyer download.

If the layout changes and the patch no longer applies, the workflow fails: edit the layout
in a scratch copy, add the same two elements, and write the patch again with `git diff`.
Check it with `patch -p1 --forward --batch --dry-run < .github/demo/licence.patch`.
