# outbox

Upstream actions waiting for the local poster on the owner's Mac (cloud runs cannot write to NousResearch).
One per line, exactly one of:
- `comment | <pr number> | <comment text>`
- `close | <pr number> | <closing comment text>`
- `ready | <pr number> | <optional short comment or ->`
- `pr | <branch> | <issue number or -> | <pr title>` (body in `bodies/<branch with / replaced by __>.md`)
The poster removes a line once it is done.

pr | fix/146059-numbered-env-resave | #146059 | fix(credentials): lift suppression when a removed numbered env key is saved again
pr | fix/146435-plugin-dependency-groups | #146435 | fix(pm): drop dependency-groups from generated plugin workspace members
pr | fix/147781-bootstrap-failure-context | #147781 | fix(bootstrap): name the failing startup step and stop blaming dependencies for cwd errors
comment | 164539 | @strzhao @yuzilongleif-collab pushed both fixes, `release_stale_claims` now takes the dispatched `board` instead of `get_current_board()`, and it reads the managed `worker_result` even when the lock prefix doesn't match the hostname so a drifted name no longer books a failure on exit 75. added tests for both
