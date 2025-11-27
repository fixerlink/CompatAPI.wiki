## Do I need to register anything manually?

No. Compat API finds and loads everything automatically.

## What if I forget to add dependency on Compat API?

Your mod will not be scanned. No integrations will load.

## What if my integration errors?

Compat API logs the error and skips that compat module safely.

## Can I disable only one integration?

Yes — per-target toggles allow granular control.

## Can users override compat data packs?

Yes — built-in packs can be overridden by normal data packs.

## Do I need to write global_loot_modifiers.json?

Never. API builds it automatically.