# Finewright Builders Website (finewrightbuilders.com)

Plain HTML site hosted on Netlify (project "finewright"). **Every push to `main` on GitHub goes live automatically** (a Netlify deploy takes about a minute), so preview before pushing.

## Who works here
Corey Bassett (owner) and Sergia (GitHub: Kohoku26), who helps with the website and marketing.

## Structure
| Page | File |
|---|---|
| Home | `site/index.html` |
| About | `site/about/index.html` |
| Portfolio | `site/portfolio/index.html` |
| Contact / estimate form | `site/contact/index.html` |

Styles are inline in each page (`.fw-page` CSS variables: navy #24333F, white #FAF8F4, copper #B5651D, charcoal #33312C; fonts Lora + Mulish).

## Rules
- **Meta Pixel is added by Netlify snippet injection** (Project configuration → Post processing). Do not paste pixel code into pages, or visits get counted twice.
- Load the `finewright-website`, `brand-marketing-kit`, and `finewright-brand-visuals` skills before writing copy or design.
- Name is **Finewright Builders** only, with CSLB #1162103 in the footer on every page. Never use the old names (Craftsman Builders, Wine Country Handyman, Sonoma County Craftsmen).
- No prices, hourly rates, or painting services on the site. Never invent testimonials.
- **Contact form:** keep `data-netlify='true'` and the hidden `form-name` input, or submissions stop arriving.
- Images: prefer saving photos in `site/images/` with descriptive names (`redwood-deck-windsor-ca.jpg`) and good alt text. Several images are still hotlinked from postimg.cc and an old Squarespace account; migrate them here when you touch those pages.

## Staying in sync (Corey + Sergia)
Both of you work straight on `main` and Claude does the git steps, so nobody has to remember them.
- **Start of every session:** a hook runs `git pull` automatically. If it ever fails, run `git pull` yourself before editing anything, and tell the user in plain words what happened.
- **When the user says "ship it":** preview the change, `git pull`, commit with a plain-English message, `git push`, then confirm the live site updated. Remind them the push goes live.
- **If the user stops without shipping:** their edits exist only on this Mac. Offer to ship before they close.
- **Conflicts or anything confusing:** stop and explain it simply. Never force-push, never reset, never delete the other person's work.
- **To undo a mistake:** use `git revert` (history is kept) and then ship it.

## Netlify deploy approvals
Corey owns the Netlify team; Sergia pushes as a GitHub collaborator without a Netlify login. Netlify can hold her pushes as **Pending Review** (Netlify → finewright → Deploys) until Corey approves them with **Approve and add as a Git contributor**, or until auto-approval is on (Project configuration → Configuration tab). If a push from Sergia doesn't go live within a few minutes, check Deploys before assuming it failed. Corey's own pushes are not held. Passwords and logins stay out of this repo.

## Workflow
1. Make the change.
2. Preview locally (`cd site && python3 -m http.server 8000`, then open localhost:8000).
3. Commit with a clear message and push to `main`. Netlify deploys in about a minute.
4. Check the live site.
