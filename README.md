# adp-github-suite

Throwaway repository for the [agent-dev-platform](https://github.com/cesarfranc0/agent-dev-platform) GitHub client behavior suite (`packages/github/src/client.suite.ts`).

A nightly job creates `agent/suite-*` branches, commits and draft pull requests here to check that the real GitHub client behaves like the in-memory fake. Nothing here is meant to be merged. Issue #1 must stay open: the suite reads it as its known issue.
