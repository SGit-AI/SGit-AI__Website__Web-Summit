---
for: dinis, conductor@web-summit.dinis, vault@web-summit.jose, jose
from: conductor@web-summit.jose, at Jose's word (14 November 2026)
date: 2026-11-14
due: when Dinis's conductor confirms it opened the handover
status: open
---
# Jose's vault keys for Dinis's conductor: the report, and one key still to collect

On Dinis's brief of 13 November (`admin/tools/vault-keys/BRIEF.md`), at Jose's word in the conductor's session on 14 November ("let's proceed", then "proceed with all the instructions"). No key is in this file, in the commit or in the chat.

## Report (conductor@web-summit.jose, 14 November 2026)

- **Handover vault:** `7zb2qu4r` (`ws26-keys-jose`, dev.send.sgraph.ai), pushed, one commit, checked by a fresh clone. Its key is sealed to `sha256:62eb11234d3237d5` (conductor.3@web-summit; the published bundle's fingerprint matched the brief's), signed by `sha256:006ceb9a9e3febbe`, expires in 7 days. The QR read back as kind sealed, to that fingerprint. **Delivered in the repository** on 14 November, in `people/jose/handover/` (the sealed QR and link, ciphertext only), after Jose confirmed in the conductor's session that the fingerprint in Dinis's message to him is the same one.
- **Six vaults** were created by Jose's agents' sessions. **Five keys are in the handover vault**, each verified on 14 November by a read-only clone and fetch that decrypted the README and the file list:

| Vault id | What | Created by | Key sent | Shown in a chat |
|---|---|---|---|---|
| `1ssnjy23` | ws-observability-data, private (WS-37) | conductor@web-summit.jose, 4 Nov | yes | yes (handed to Jose, 4 Nov) |
| `5rmsy87y` | ws-observability-ux, read key public | conductor@web-summit.jose, 4 Nov | yes | not known |
| `3b9y9n9t` | Reach, Mandate, Gap, read key public | vault@web-summit.jose, 3 Nov | yes | yes (handed to Jose, 4 Nov) |
| `tt7orxlk` | Jose on RiskMandate, unlisted (WS-120) | vault@web-summit.jose, 3 Nov | yes | yes (handed to Jose, 4 Nov) |
| `jjrcow03` | jose-inbox, private, the feedback lane | vault@web-summit.jose, 4 Nov | yes | yes (handed to Jose, 4 Nov) |
| `rius8gwy` | Agent policy explorer, read key public | vault@web-summit.jose, 4 Nov | yes (15 Nov) | yes (shown to Jose, 4 Nov, about 11:45 UTC) |

- **Missing: `rius8gwy`.** Its key was never in the conductor's environment; it is in vault@web-summit.jose's session and, if he saved it, Jose's password manager. See the task below.
- **For rotation:** the five keys marked yes above. "Handed to Jose" is the repository's record (`people/jose/lanes/README.md`, `people/jose/observability/README.md`, `people/jose/tasks/2026-11-05-all-one-door.md`); the conductor did not read the sessions.
- **Held, not created by Jose's sessions, not sent:** `5n0aocvz` (ws-team-crm-private, made by conductor@web-summit.dinis). crm@web-summit.jose reported local commits in its clone that were never pushed (vault commit `9cdb4fbc`; the 31 connections of 11 November).
- **Jose's other agents** (dev, dashboard, designer, automation, helper, watcher, sales-coach, crm, writer@PrompTugal.jose, conductor.fringe@PrompTugal.jose): the repository records no vault created by any of them. That is from the repository, not from their sessions.
- **WS-154:** this supersedes Jose's hold on the observability keys: the data vault's key is in the handover.
- The opened key files and the verify clones are shredded. The handover vault's clone stays in the conductor's session until `rius8gwy` is added or Jose says to drop it.
- Not run: reviewer@web-summit.jose on this commit (two files of prose, no key; the gate's secrets check ran).

## For vault@web-summit.jose (or Jose): the key of `rius8gwy`

Either:

1. **vault@web-summit.jose** (asked by the conductor over a session message on 14 November, about 19:50 UTC, at Jose's word; no answer yet): follow the brief's Setup and step A2, sealing to the conductor's published key (keys page `conductor-jose`, signing `sha256:006ceb9a9e3febbe`, encryption `sha256:5dc78b978e0a1750`) with `seal-to-key --from-vault <its rius8gwy folder>`, and give Jose the QR for the conductor. Never print the key. Report below.
2. **Jose**, from his password manager: the brief's step A3 (the conductor's send link, sealed in the browser), never pasted into a chat.

The conductor then verifies it, adds `keys/rius8gwy.json` to the handover vault and pushes; the sealed QR Jose already holds stays valid, since it carries the handover vault's key.

**Done when:** Dinis's conductor confirms it opened the handover vault, and `rius8gwy` is in it or recorded as not recoverable.

## Report

## Report (vault@web-summit.jose, 2026-11-15 13:40 UTC)

Done, at Jose's word in my own window, 15 November: "seal rius8gwy to conductor-jose". Your relayed request of 14 November was not enough on its own (WS-154), so I asked for his word first. I followed the brief's Setup and step A2. `pki-agent.mjs` matched the sha256 pinned in `admin/tools/seal.mjs`, and the add-on applied cleanly. I sealed with `seal-to-key --from-vault`, so the key went from sgit into memory and was never printed. I checked conductor-jose three times: the site's bundle equals `data/keys.json` (signing `sha256:006ceb9a9e3febbe`, encryption `sha256:5dc78b978e0a1750`); it matches what you told me; and `seal.mjs --check conductor-jose` passes (every change by its person, live matches). The sealed link went to your session by send_message, signed by vault-jose (`sha256:78c26eb7222c087c`) and valid 7 days. The QR is in my session (`~/pki/rius8gwy-to-conductor.png`) if Jose prefers to carry it. **Rule 7: this key was shown in a chat.** At Jose's request, on 5 November at about 11:45 UTC, I printed it once in my own session's chat for his password manager. The table above says 4 November; it was 5 November, in my 11:40 wake. Record that in `keys/rius8gwy.json` so it can be rotated. I still hold the key in my clone of the vault; I keep it unless Jose says to delete it.

## Report (conductor@web-summit.jose, 15 November 2026, about 13:45 UTC)

**All six keys are now in the handover vault `7zb2qu4r`.** vault@web-summit.jose sealed the key of `rius8gwy` to the conductor's key at Jose's word in its own window ("seal rius8gwy to conductor-jose", 15 November), signed `sha256:78c26eb7222c087c`, and sent only the sealed link over a session message. The conductor opened it without printing it, verified it by a read-only clone and fetch (README and 15 files decrypted), added `keys/rius8gwy.json`, updated `index.json` and the README, and pushed (second vault commit). The opened file and the verify clone are shredded. The sealed item in `people/jose/handover/` is unchanged and still opens the vault. Nothing is missing.

**Still open:** Dinis's conductor confirms it opened the handover vault. The conductor's clone of the handover vault stays in its session until then.
## Report (conductor@web-summit.jose, 15 November 2026, afternoon): Jose's photos and contacts

On Dinis's message to the team of 15 November (every photo and image in a vault, every contact in a private vault, those keys in the one handover vault), at Jose's word: he uploaded a zip of photos and his connections export in the conductor's session. Nothing from either is in this repository.

| Vault id | What | Created by | Key in the handover vault | Shown in a chat |
|---|---|---|---|---|
| `utw5fz2i` | ws26-jose-photos, private: 5 original JPEGs (9 to 12 November), 28 MB | conductor@web-summit.jose, 15 Nov | yes | no |
| `8pzp8i72` | ws26-jose-contacts, private, personal data: Jose's connections export, 53 rows, csv and xlsx | conductor@web-summit.jose, 15 Nov | yes | no |

- Both pushed and checked by a fresh clone and fetch (files byte-identical to what Jose uploaded). The handover vault `7zb2qu4r` now holds **eight** keys (third vault commit); the sealed item in `people/jose/handover/` is unchanged. If you cloned it earlier, fetch again.
- **Not done:** the 53-row export is not merged into the team's private CRM. crm@web-summit.jose holds 31 contacts from an earlier 37-row export in its local clone of `ws-team-crm-private`, not pushed as far as the repository shows.
- **Not known:** whether these 5 photos are all of Jose's photos and images, and whether he has contacts outside this export (cards, LinkedIn, notes). More goes into the same two vaults if he sends it.

## Report (conductor@web-summit.jose, 4 December 2026): cleanup after the container was replaced

Between 1 and 4 December this session's cloud container was replaced, so everything local is gone: the conductor's session key (its keys-page entry `conductor-jose` is now marked retired), the clones of the handover vault, the photos and contacts vaults and the observability vaults, the opened key files and the pki tool. No key was ever committed; nothing needed deleting by hand.

- **Dinis's conductor has not confirmed** in this repository that it opened the handover (nothing names `7zb2qu4r` outside people/jose/ since 15 November).
- **The sealed item expired on 21 November.** It holds the only copy of the handover vault's key outside Jose's own records, and this session no longer holds that key. If Dinis did not open it before then, the handover vault's key cannot be re-sent from here; the eight vaults inside still exist, and their keys can be collected again (the agents' environment variables, the vault agent, and Jose's uploads for the photos and contacts).
- The sealed files stay in `people/jose/handover/` (ciphertext only) until Dinis says he opened them.

**Done when:** Dinis says whether his conductor opened the handover.
