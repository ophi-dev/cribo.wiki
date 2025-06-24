## Claude is always looking for an escape hatch

Seems to be an internal mechanism or human behavior replication, but
Claude is ALWAYS looking for shortcut or escape hatch while implementing or
debugging a feature. "Let me apply a simpler workaround for now",
"let me check if this actually works on main", "this is not working by design",
"that is out of scope of current task", "this is a known limitation of current architecture".
WHATEVER you put into CLAUDE.md - claude code will attempt to resort to an option of not
doing a complete job.

## Claude cannot separate two complex bugs when facing them together

Claude will fail whatever guidance you providing if two bugs are affecting the problem in the same
time. It seems to be incapable to separate a problem into two independent bugs affecting
the code in the same time. You have to design two separated cases and let claude fix
them one by one before attempting to attend a problem where several problems are mixed.

## Claude loves TDD and willingly generates very complex fixtures

Human normally trying to make test simpler to pass. Claude takes task to write
a test or create a test fixtures as an independent mechism and really exels in
creating complex, edgy test cases and fixtures.
