# outbox

Upstream actions waiting for the local poster on the owner's Mac (cloud runs cannot write to NousResearch).
One per line, exactly one of:
- `comment | <pr number> | <comment text>`
- `close | <pr number> | <closing comment text>`
- `ready | <pr number> | <optional short comment or ->`
- `pr | <branch> | <issue number or -> | <pr title>` (body in `bodies/<branch with / replaced by __>.md`)
The poster removes a line once it is done.

pr | fix/147781-bootstrap-failure-context | #147781 | fix(bootstrap): name the failing startup step and stop blaming dependencies for cwd errors
close | 116068 | closing this one, #116820 already landed the aq key fix on main and the issue it came from was closed as a duplicate of #115306
