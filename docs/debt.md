# Debt

- No LICENSE (public repo). Why: owner decides licence for company code. Fix: owner picks one, then add it.
- 3 of 12 `agent/scripts` tests fail on the owner's Mac (spawn ENOEXEC from the mise pnpm shim). Why: help-bundle diagnosis spawns `pnpm`. Fix: spawn through a shell or resolve the real binary.
