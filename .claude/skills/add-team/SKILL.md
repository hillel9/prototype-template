---
name: add-team
description: Adds a whole team as collaborators to this prototype's GitHub repo. Use when the user asks to add, invite or share the repo with a team, for example "add the KMS team", "add the product team", "invite product design", "add the Genie team", or "add everyone".
---

# Add a team to the repo

Invites every member of a named team as a collaborator on this repo's GitHub repo, using `gh`.

## Teams

Match the user's words loosely ("KMS", "the kms team", "product", "PMs", "design", "product design", "UX", "Genie", "Player", "Content Lab"). If it's unclear which team they mean, ask. "Everyone" or "all teams" means every team below.

### KMS
- Tanya Libatter: `tanyaLibatter`
- David Cohen: `davidCohenKaltura`
- Alon Ainbinder: `alon1980`
- Tal Bone: `talbone`
- Atar Shadmi: `atarsh`
- Muli Dayan: `muli`
- Roi Levi: `roileviK`
- Oded Berihon: `Oded12`

### Product
- David Ben Shushan: `benshkme`
- Dana Raviv: `Dana-Raviv`
- Ido Achrak: `idodido`
- Yair Neumann: `yairneumann11`

### Product design
- Hillel Cohen: `hillel9`
- Shlomit Ravit: `ShlomitRaivit`
- Tzurit Avraham: `tzurit-avraham`

### Genie
- Eran Sakal: `esakal`
- Tornike Meabde: `tokomeno-kaltura`
- Stanislas Kogut: `diamond-darrell`

### Player / Content Lab
- Ravit Shalem: `ravitshalem`
- Tzipi Maksev: `Tzipi-kaltura`
- Roee Dean: `roeedean`
- Lian Benjamin: `lianbenjamin`

To add or change a team, edit this list.

## Steps

1. **Find the repo.** Run `gh repo view --json nameWithOwner -q .nameWithOwner` in the repo root. This is a template copied into many repos, so never hardcode the repo name. If `gh` isn't signed in, tell the user to run `gh auth login` and stop.

2. **Permission.** Default is `push` (write: can clone, push and open PRs). If the user asked for another level, map it: read → `pull`, triage → `triage`, write → `push`, maintain → `maintain`, admin → `admin`.

3. **Skip who's already in.** Leave out:
   - the repo owner (the part before `/`) and the signed-in user (`gh api user -q .login`);
   - existing collaborators: `gh api repos/OWNER/REPO/collaborators/USER` succeeds (204) only for them;
   - pending invites: `gh api repos/OWNER/REPO/invitations -q '.[].invitee.login'`.

4. **Invite.** The user asking to add the team is the go-ahead, so don't ask again. For each remaining member:
   ```
   gh api -X PUT repos/OWNER/REPO/collaborators/USER -f permission=PERMISSION
   ```
   201 means an invitation was sent; 204 means they already had access. Keep going if one fails (a wrong username gives 404), and collect the error.

5. **Report** a short table: name, username, result (invited / already a collaborator / invite already pending / skipped as owner / failed + reason). Remind the user that invitees must accept the email invite (or at `https://github.com/OWNER/REPO/invitations`) before they get access, and that invites expire after 7 days.

## Notes

- Only the repo owner or an admin can invite. A 403 means the signed-in account can't; say so.
- Don't remove anyone or change existing collaborators' permissions unless the user asks.
