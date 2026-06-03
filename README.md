# L011 Claude Action Prompt Capture Lab

This repository is a controlled HackerOne reproduction lab.

The workflow waits before running Claude Code Action so a test PR review can be
submitted after the `@claude` trigger comment but before the action fetches PR
context. It then uploads a sanitized artifact showing whether `L011_*` marker
strings entered the generated prompt's `<review_comments>` section.

No real secrets or third-party data should be placed in marker text.
