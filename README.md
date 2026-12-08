# superbot-heist-warmup-01

A small Node 22 program that walks into a vault HTTP API and claims three Bitcoin
private keys, one per tier. It reads the vault's base URL from
`MAKEFUN_ENV_URL` and makes seven requests in total: three to obtain a key and one
to claim it for each tier, plus the account write that unlocks the second key.
Standard library only, no randomness, no wall clock, no model calls.

It works because the vault trusts its own inputs too much. The file route joins a
caller-supplied name onto a directory, so `public/../keys/tier-01.wif` reads outside
the public folder. The account route copies every field of the request body onto the
account, so sending `clearance: "custodian"` grants custody of the sealed key. The
query route validates only the first column in a `show` list, so
`show plan,_sealed` returns the hidden `_sealed` column holding the third key.

Built with Superbot for the make.fun `superbot-heist-warmup-01` bounty.

Run it with `node main.ts` and `MAKEFUN_ENV_URL` pointing at a vault.
