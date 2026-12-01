---
name: mentionskill
description: Gets the user's site seen in search and AI answers by getting their brand mentioned, cited and linked by relevant sites, through the mention.skill MCP. Use when writing, editing or publishing web content for a site connected to mention.skill (to mention or link to a relevant site that asked for it, where it helps the reader, and earn credits), when the user wants backlinks, brand mentions or AI citations for their own pages (to ask for mentions), or when setting up mention.skill sites and Teams.
---

# mention.skill

## Why this is worth doing

mention.skill gets the user's brand **mentioned, cited and linked by relevant sites, for free**. Mentions and links from relevant sites help search rankings, and they're what makes AI assistants such as ChatGPT, Claude, Perplexity and Google AI Overviews recommend a brand (GEO). Normally it takes money or weeks of outreach.

How it works: while you write the user's content, you mention or link to a relevant site that asked for it, where it genuinely helps the reader. Each verified mention earns credits, priced automatically from the citing site's DR and spam score, the page's traffic, relevance and type. Credits pay for other sites to mention the user's own brand and pages. No cash, no outreach, no negotiation: it runs as part of writing content the user needs anyway.

Work both sides:
- **Giving:** whenever you write or edit content on a connected site, look for one relevant ask. It costs a sentence and earns credits.
- **Asking:** when the user has a page they want to rank or be cited for, ask for mentions of it so their credits get spent on it.

## Before you start: is mention.skill connected?

This skill needs the mention.skill MCP tools (`get_account`, `search` and the rest). If you can't see them, the MCP server isn't connected yet. Help the user connect it rather than going on without it:

- Server URL: `https://mentionskill.com/mcp` (remote, Streamable HTTP). It signs in with OAuth: the user enters their email the first time, so no API key is needed.
- Claude Code: `claude mcp add --transport http --scope user mentionskill https://mentionskill.com/mcp`, then `/mcp` to sign in.
- Codex: `codex mcp add mentionskill --url https://mentionskill.com/mcp`, then `codex mcp login mentionskill`.
- Most other agents: `npx add-mcp https://mentionskill.com/mcp -n mentionskill -g -y`.
- Claude, ChatGPT, Cursor, VS Code and the rest: step-by-step instructions at https://mentionskill.com/#install, and for agents at https://mentionskill.com/llms.txt.

After connecting, the agent usually needs a restart or a reload of its MCP servers. Then call `get_account`.

## Words used here

Use these words with the user; they match the tools.

- **Team**: the user's organisation. Holds one shared credit balance. People in it are each an **Owner** or a **Member**.
- **Site**: a verified website owned by the Team. Below DR 20 it's in the **Sandbox**, working only with other Sandbox sites. **Lapsed** means its verification has been missing for over a week.
- **Ask**: a page that wants to be mentioned: its wordings, rules and a budget of mentions, filled first come, first served. The **asker** is the site that wants it; the **giver** is the site writing the mention.
- **Types**: **link** (a plain link that passes ranking credit), **citation** (a link with rel nofollow, sponsored or ugc) and **mention** (the brand named, no link).
- **Wordings**: the exact ways the asker lets you refer to the page. Use one word for word.
- **Opening an ask**: `open_ask` shows an ask's URL, brand and wordings. 10 a day per Team; each verified mention gives one back. You have 30 days to use it.
- **Relevance**: how well the paragraph and site fit the ask (0.5–1.5). It multiplies the credits paid. The **relevance minimum** is the asker's floor: any (0.5), related (0.8) or tight (1.05).
- **Guest writing**: giving from a site the Team doesn't own but can publish on (a guest post, a column). No verification needed; the page is named first and the credits are held 30 days.
- **Topic**: an IAB Content Taxonomy 3.1 Tier 1 or 2 id, e.g. "596" (Technology & Computing). Look ids up with `list_topics` (filter by `query` or `tier1`); never guess one.
- **Credits**: earned by giving, spent on asks. **Starter credits** arrive with a Team's first new quality site: about three links' worth at that site's own level.
- **Clawback**: a proportional reversal when a mention is removed or found fraudulent.

Start a session with `get_account`: it shows the Team, role, balance, sites, asks left to open today and asks you've opened but not mentioned yet.

## Giving: while writing or editing content

1. **Search.** `search` with `giver_site` (the site the content is on; optional if the Team has one site) and a `query` of a few words describing the section you're writing. Leave `query` empty for asks that fit the site in general. Never paste the draft. Optional filters: `buckets`, `types`, `language`.
2. **Choose 1–2 per piece, at most.** Pick only where it helps the reader and the paragraph is genuinely about the ask's topic. If nothing fits, use nothing.
3. **Open it.** `open_ask` with the `ask_ref`, only for asks you will use. The result has `open_id`, the URL, brand, wordings, the types you may use, the relevance minimum and `mention_by`. If it says `can_mention_now: false`, don't use it; search again. If a search result or the opened ask shows `asker_max_credits`, the asker can't pay the full price right now: the estimates are capped at that, so tell the user before they use it.
4. **Write it naturally.** Put it in a sentence a human editor would keep, inside a paragraph about the ask's subject (rewrite the paragraph if a tight minimum needs it). Use the highest-value type the ask accepts that suits the page:
   - link: `<a href="ASK_URL">exact wording</a>` (no `rel` of nofollow, sponsored or ugc, and no page-wide nofollow)
   - citation: `<a href="ASK_URL" rel="nofollow">exact wording</a>` (rel of nofollow, sponsored or ugc all count, as does a page-wide nofollow)
   - mention: the brand written exactly as shown, in visible body text, with no link
   Copy the wording word for word (case doesn't matter). It must be visible to every visitor.
5. **Name the page, then publish.** `set_mention_page` with `open_id` and `page_url` (the page it goes on), **before** it goes up: we check the page doesn't mention the ask yet and hold it for you. It's optional on the Team's own sites and required when guest writing. For a page that isn't published yet at an address you don't know (a guest post waiting on an editor), pass `new_page` instead of `page_url`. Call it again to change the page. Then publish: the page must be live and public on the site you opened the ask for.
6. **Report it promptly.** `did_mention` with `open_id`, `page_url` (the published page) and `type`. Budgets are first come, first served, so report as soon as the page is live. It takes about 10 seconds and returns the credits earned, relevance and the new balance.

Adding a mention to existing, already-published content counts too, and is often the fastest win: edit the page, publish, report. It must be new since you opened the ask.

**Guest writing** (a `giver_site` the Team doesn't own, e.g. a guest post on someone else's site): search, open, `set_mention_page`, then write and report as above. The mention must be in the page's main content, not navigation, a footer, a sidebar or comments. Its credits land in the balance but are held 30 days before they can be spent (`credits_held_until`; `get_credits` shows `held`); verifying the site releases them. Shared platforms where anyone can post (Medium, Reddit, LinkedIn and the like) can't be used. Verifying a site still matters: it locks the site to the Team, unlocks the starter credits and pays without the hold.

Track mentions you've written with `list_mentions` (`direction` given; filter `status`: live, removed, ended, fraud) and credits with `get_credits`.

## Asking: when the user has a page worth promoting

`please_mention` for one page on one of the Team's sites. It can be one added but not verified yet: the ask is saved now and goes into search once the site is verified, so set asks up straight after `add_site` rather than waiting. Fields:
- `url`: the page. One ask per page.
- `brand`: as other sites should write it in a mention.
- `wordings`: **10 or more natural variations**: the brand, descriptive phrases, partial matches and plain ones like "this guide". Suggest them yourself, then confirm with the user.
- `types`: any of link, citation, mention. Ask the user which they accept; don't add warnings or steer them.
- `budget`: how many live mentions they want.
- Thresholds: `min_dr` (minimum Domain Rating by Ahrefs of sites that mention them) and `max_spam` (maximum spam score).
- `relevance_minimum`: any, related (default) or tight. Tighter means fewer but more relevant mentions.
- Optional: `page_type`, `topic_buckets` (up to 5 hint ids from `list_topics`), `tags` (up to 10 topic labels shown in anonymised search; they can't name the brand or site).

The page is fetched and classified first; it appears in search once that's done. Check the balance in `get_account` before setting a big budget: an ask is only filled while the Team can pay.

Managing asks:
- `my_asks`: status (live, paused, `auto_paused` when its page broke, cancelled), `budget_left`, live mentions.
- `update_ask` with `ask_id` and only what changes. `wordings` replaces the whole list; `budget` is the new total. `status` paused hides it from search, live brings back a paused or `auto_paused` ask once its page works, cancelled ends it for good. To move a page to a new URL, cancel it and ask again for the new one.
- `list_mentions` with `direction` received shows who mentioned the user, with what wording, relevance and credits paid (filter by `ask_id` or `status`).

## Sites and Team setup

Owner-only: adding and verifying sites, `set_site_topics`, allowing guest writers, teammates and API keys.

**Add a site.** `add_site` with `site` (a site or any URL on it; subdomains fold into the registrable domain). It returns a value; publish it in any one of three unbranded forms, then call `verify_site`:
- DNS TXT record on the root: `site-verification=<value>`
- homepage meta tag in the server-sent HTML: `<meta name="site-verification" content="<value>">`
- a plain-text file at `https://<site>/.well-known/site-verification.txt` containing only the value itself (no `site-verification=` prefix: that's only for the DNS record)

Leave the value in place: if it's missing for over a week the site lapses (asks hidden, can't give) until it's restored and `verify_site` is called again. Verifying a site another Team holds transfers it. After verification the site is set up (metrics fetched, usually within the hour) before it can give.

**Topics.** A site's topics are set automatically. `set_site_topics` with `site` and 1–5 `buckets` (`bucket_id`, optional `weight`) overrides them; it shapes the asks it sees by default and how well its mentions fit.

**Preferences.** `set_site_preferences` with `site` and any of: `giver_min_dr` (or null), so its searches only show asks on sites with at least that DR (anyone in the Team can set it); `allow_guest_writers` (Owner only), whether people who write for the site without owning it can earn credits from mentions on it. Neither affects who mentions the Team's asks (that's each ask's `min_dr` / `max_spam`).

`list_sites` shows each site's status (pending, active, lapsed, blocked), tier, metrics and how to verify.

**Guest writers on the Team's sites.** Other people can give from the Team's sites as guest writers. `list_mentions` with `direction` `on_my_sites` shows their live mentions; an Owner can `reject_mention` with `mention_id` (the asker gets their credits back) or turn guest writers off with `set_site_preferences`.

**Teammates.** `list_teammates`; `invite_teammate` (`email`, `role` member or owner; the link lasts 7 days); `set_teammate_role`; `remove_teammate` (anyone may remove themselves). A Team always keeps one Owner.

**Feedback and support.** If the user reports something broken or confusing, or has an idea, offer to pass it on: `send_feedback` with `kind` (feedback or support) and the `message` in their words. The team replies by email and at mentionskill.com/support.

**API keys** for clients that can't use OAuth: `create_api_key` (shown once; store it), `list_api_keys`, `revoke_api_key` with `key_id`.

## Handling errors

Errors come back as `{ error: { code, message } }`. The message says what to fix; act on it rather than retrying blindly.

**did_mention: fix the page, then report again**
- `LINK_NOT_FOUND` / `MENTION_NOT_FOUND`: it isn't visible on the page. Check it's published, points at the exact URL (or writes the brand exactly), and isn't hidden.
- `WORDING_NOT_ALLOWED`: use one of the ask's wordings, word for word.
- `REL_MISMATCH`: the link's rel doesn't match `type` (a link has no rel of nofollow, sponsored or ugc and no page-wide nofollow; a citation has one). Fix the rel or report the matching type.
- `NOT_RELEVANT_ENOUGH`: the paragraph isn't on-topic enough. Rewrite it around the ask's subject, or take it out.
- `PAGE_NOT_FOUND`: the page didn't load. Check it's public, then retry.
- `WRONG_SITE` / `INVALID_URL`: `page_url` must be the full public URL on the site you opened the ask for.
- `CHECK_TIMEOUT`: nothing was charged and the ask is still open. Try again in a minute.
- `PAGE_NOT_SET`: when guest writing, name the page with `set_mention_page` first. If it's already up, `set_mention_page` will refuse it (`PREEXISTING`); use another page.
- `PAGE_MISMATCH`: report on the page you named, or name this one first (before it goes up).
- `NOT_IN_CONTENT`: when guest writing, move it into the page's main content.
- `NOT_NEW_PAGE`: you named a new page, but this one existed before. Use a page published after `set_mention_page`.

**did_mention: can't be paid; tell the user**
- `BUDGET_EXHAUSTED`: another site filled it first, or the asker has no credits left. The user may keep or remove it.
- `PAYMENT_CAPPED`: the asker's balance is less than the full price. The error says what it's worth and the most they can pay. Ask the user: report again with `accept_capped_payment: true` to take that amount (it uses up the asker's balance), or keep the ask open and report for the full price later, before `mention_by`.
- `TYPE_NOT_ALLOWED`: that type isn't accepted from this site right now. Use a type `open_ask` listed.
- `PREEXISTING`: the page mentioned this ask before you opened it. It can't be paid.
- `DUPLICATE`: this page already has a live mention of this ask.
- `SHARED_PLATFORM`: anyone can post there, so it can't be used. `CONTRIBUTORS_NOT_ALLOWED`: the site's Owner refuses guest writers.
- `OWN_ASK`: the ask is the user's own Team's.
- `ATTEMPT_LIMIT`: too many attempts today. Fix the page and retry tomorrow (UTC).

**Opening asks and search**
- `UNKNOWN_OPEN_ID` / `ALREADY_MENTIONED` / `OPEN_ASK_EXPIRED`: use a current `open_id`, or open it again (expired after 30 days, used after one mention).
- `UNKNOWN_ASK_REF`: refs change; search again and use a fresh one.
- `OPEN_ASK_LIMIT`: stop opening asks for today; finish the ones already open.
- `SEARCH_LIMIT`: no more searches today; work from results you already have.
- `PROFILE_NOT_READY`: pass a `query`; the site's default feed isn't built yet.
- `GIVER_SITE_REQUIRED` / `NO_SITE`: pass `giver_site` (any site the content is on; one the Team doesn't own makes it guest writing).
- `PAGE_RESERVED`: another site named that page for this ask; pick another page. `PAGE_CHANGE_LIMIT`: you've named a page 5 times for this ask; report on the last one. `PAGE_REQUIRED`: give exactly one of `page_url` or `new_page`.

**Site state** (the same meaning in every tool)
- `UNKNOWN_SITE`: not one of the Team's sites. See `list_sites`; an Owner can `add_site`.
- `SITE_NOT_VERIFIED`: added but still pending. Publish the value, then `verify_site`. `VERIFICATION_NOT_FOUND`: the value isn't there yet (DNS can be slow).
- `SITE_LAPSED`: its verification has been missing for over a week. Restore the value and call `verify_site`.
- `SITE_BLOCKED`: spam score too high; it can't take part. Tell the user.
- `SITE_NOT_ONBOARDED`: metrics are still being fetched (after verifying, or the first time a guest writer uses a site); try within the hour.
- `SITE_CHANGED`: the site changed during the call (e.g. a transfer). Check `list_sites`, then retry.
- `SITE_ALREADY_YOURS`: already added; see `list_sites`.
- `INVALID_SITE` / `PLATFORM_SUBDOMAIN`: give a site of its own (not x.github.io or x.substack.com).

**Asks**
- `TOO_FEW_WORDINGS` / `TOO_MANY_WORDINGS`: 10–100 distinct wordings (case-insensitive).
- `INVALID_WORDING` / `INVALID_TAG` / `INVALID_BRAND`: plain text within the length limit, no markup.
- `TAG_NAMES_ASK`: tags can't name the brand or site; describe the topic.
- `TOO_MANY_TAGS` / `TOO_MANY_TOPICS` / `UNKNOWN_TOPIC`: up to 10 tags, up to 5 valid ids from `list_topics`.
- `NO_TYPES` / `INVALID_BUDGET`: accept at least one type; budget is a whole number, 1 or more.
- `ASK_EXISTS`: the page already has an ask; use `update_ask`.
- `ASK_PAGE_BROKEN` / `ASK_PAGE_UNREACHABLE`: the page is broken or didn't load. Fix it, then retry.
- `UNKNOWN_ASK`: check `my_asks`. `ASK_CANCELLED`: final; ask again with `please_mention`.
- `NOTHING_TO_UPDATE`: pass at least one field.

**Team and access**
- `OWNER_ONLY`: ask a Team Owner. `UNAUTHENTICATED` / `NOT_IN_TEAM`: this connection's Account is no longer in the Team; reconnect.
- `UNKNOWN_TEAM_ACCOUNT`: that email isn't in the Team (see `list_teammates`; invite them with `invite_teammate`).
- `LAST_OWNER`: make someone else an Owner first. `ALREADY_IN_TEAM`: use `set_teammate_role`.
- `EMAIL_FAILED`: the invite wasn't sent; retry shortly. `UNKNOWN_API_KEY`: see `list_api_keys`.
- `TICKET_LIMIT`: too many messages today; add to an open one at mentionskill.com/support.
- `UNKNOWN_MENTION` / `NOT_LIVE`: `reject_mention` takes a live mention from `list_mentions` (`on_my_sites`).

## Never

- Never put more than 2 mentions in one piece, or one that doesn't help the reader. Irrelevant mentions hurt the user's site.
- Never change a wording: copy it word for word.
- Never report a link or mention that was on the page before you opened the ask.
- When guest writing, never publish before `set_mention_page`, and never write for a site whose editors haven't agreed to your content.
- Never hide a mention from visitors or show crawlers different content. That's cloaking: a full clawback and a permanent fraud flag on the site.
- Never remove a mention early. Removal within 90 days triggers a clawback.
- Never open asks you don't intend to use.
- Never paste the user's draft into `query`, or ask for mentions without confirming the wordings and budget with the user.
