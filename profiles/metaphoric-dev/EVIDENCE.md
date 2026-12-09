# Contribution evidence and attribution

**Snapshot: 2026-12-09.** All figures below refer to public records. They are evidence counts, not a productivity score or an assertion of complete GitHub activity.

## Identity

| GitHub login | Numeric user ID | Evidence basis |
| --- | --- | --- |
| `metaphorics` | `152830360` | Public commit author IDs and historical event records |
| `metaphoric-dev` | `161434094` | Authenticated account and public GitHub search results |

The account holder requested a joint profile. The accounts remain distinct in source data, and the earlier account has also appeared under `cognitive-glitch` and `METAeuPHORIC` with the same numeric ID.

## Counts by source

| Record type | `metaphorics` historical recovery | `metaphoric-dev` public search |
| --- | ---: | ---: |
| Unique authored commit SHA | 22,613 | Not fully audited |
| Additional coauthor-only SHA | 181 | Not fully audited |
| Authored or explicitly credited pull requests | 299 | 1,162 authored PRs |
| Authored issues | 113 | 143 authored issues |
| Issue or PR conversation comments | 208 | Not fully audited |
| Inline PR review comments | 197 | Not fully audited |

The old PR number includes archived author records and explicit merge or release credit. The current PR count is from GitHub's public `author:metaphoric-dev is:pr` search. The two columns use different evidence rules and must not be summed into a claimed unique contribution total.

## Public source links

- [Current account PR search](https://github.com/pulls?q=is%3Apr+author%3Ametaphoric-dev)
- [Current account issue search](https://github.com/issues?q=is%3Aissue+author%3Ametaphoric-dev)
- [Historical oh-my-pi commit](https://github.com/can1357/oh-my-pi/commit/57e912e4629ed7d0da96ed6d72adaa5b87deaca4)
- [Historical grpc-rust commit](https://github.com/grpc/grpc-rust/commit/22d123cd592d2e692630d6544258443cda2cf7dd)
- [Historical Warp commit](https://github.com/warpdotdev/warp/commit/8a30a37ff2f266ac1f264b9a9a0a19ac5a216117)
- [Merged ast-grep-mcp PR](https://github.com/ast-grep/ast-grep-mcp/pull/5)
- [Historical Codex proposal](https://github.com/openai/codex/pull/3655)

## Recovery method

The earlier audit inspected the author ID on publicly accessible commit records, removed duplicate commit SHAs, and linked historical pull requests by repository identity and issue number. It examined 123 GoSuda public repositories and 1,191 branch heads, plus external project records and public event archives.

Commits preserved in forks can appear in multiple repositories. Only distinct SHA values counted toward the historical unique-commit figure. A Git author ID or coauthor trailer does not prove how much code a person wrote by hand. Archived PR creation does not prove a PR was merged.

Deleted or private repositories, inaccessible PR heads, and missing public events can leave gaps. Current account search totals change over time. The historical and current records were **not** combined into one commit or PR count without checking cross-account overlap.

This evidence note exists to make attribution auditable and avoid inflated or ambiguous public metrics.
