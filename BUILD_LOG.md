# Build log

Newest first. What shipped, real numbers, what broke.

## 2026-12-30 — A masked email switch on domains I own, and why off has to be a rule you can read back

**Closed loops**
- No look-back check is due before 2027-01-08. The carried home server checks (2026-12-14, 2026-12-21, and the older ones listed in the 2026-12-08 entry) were not run this session. Status: UNKNOWN. Carried.

**What I built**

Every sign-up form wants an email address. Give the same one to a conference, a store and a software trial, and when one of them sells or leaks it, the junk lands in the inbox I work from, with no way to tell who passed it on.

So each service now gets its own address on a domain I own. Mail to it forwards to my real inbox. When the relationship ends, I switch that one address off and the rest keep working.

It is a small tool on Cloudflare Workers that writes Cloudflare Email Routing rules. No relay company sits in the path. The only parties handling a message are the mail routing I already use and my own inbox.

Who it serves: me first, as the test user. It is the control I would want a traveler or an executive to have over the addresses they hand out.

What it proves: on 2026-12-30 a second copy of the tool, hosted in one account, controlled mail for a parked domain held in a different account, using a key limited to that one domain.

Status as of 2026-12-30: two copies live and verified, one per domain, both behind an owner-only sign-in. A version with separate sign-ins and a cap per member is merged and not deployed. Revenue from this build: $0.

**How it works**
- A sign-in gate sits in front of a single page. Only my identity gets through.
- Issue: I type who the address is for and why. The tool creates a forward rule for a new address shaped like two words and four digits, so it can be said aloud.
- Before it confirms, it reads the rule back from the mail provider. No rule found, no confirmation.
- Switch off: the forward rule is removed and a drop rule is written for that address, then read back.
- A small database holds the register (address, service, purpose, dates) and an event log.
- The tool's key can read one domain and edit that domain's mail rules.
- A rule in my inbox files anything sent to a masked address into one folder.

**Take it**

Yes/no checks for any alias setup, with what this build did:
1. Can you turn off one service's address without touching any other? Yes: one address per service.
2. Is "off" something you can read back, or only a missing rule? Read back: every switched-off address has a drop rule.
3. Does your tool confirm only after the mail provider does? Yes.
4. If the tool's key leaked, what could it touch? One domain's mail rules.
5. Does anyone besides you and your mail provider handle the message? No.
6. Are bank, government and account-recovery logins kept off masks? Yes. A switched-off mask there is a lockout.

```js
// Two words and four digits: easy to say, easy to type.
function newLocal(ADJ, NOUN) {
  const b = crypto.getRandomValues(new Uint32Array(3));
  return `${ADJ[b[0] % ADJ.length]}.${NOUN[b[1] % NOUN.length]}${1000 + (b[2] % 9000)}`;
}
// Guessing is not the control. An address only works while its rule exists.
```

**What I checked before shipping**
- 33 automated checks against a mocked provider API.
- Live run on the second domain, 2026-12-30 (UTC): address issued 12:08. First test message logged Forwarded and found in my inbox at 12:10. Switched off 12:11. Second test message logged Dropped, and absent from inbox and junk.
- Key scope read in the provider dashboard: one domain, two permissions.
- Both secrets stored encrypted. I pasted the key myself.
- Not checked as of 2026-12-30: an unauthenticated request against the second copy's gate; the inbox filing rule against a live message; the multi-member version against a live domain (64 mocked checks only); a domain under someone else's sign-in.

**Numbers (real ones only)**
- 2 live copies on 2 domains.
- 5 pull requests merged on 2026-12-30.
- 33 mocked checks on the single-user tool, 64 on the multi-member version.
- 102,600,000 possible addresses per domain (95 x 120 x 9,000).
- Live messages: second domain, 1 forwarded and 1 dropped. First domain, 1 forwarded and 2 not delivered while off.
- About 4 minutes from issuing the address to a confirmed drop.
- 200 routing rules per domain is the provider's documented limit as of 2026-12-30.
- $0 revenue.

**What broke**
- The first version switched an address off by deleting its forward rule. Off was then an absence, and a read-back cannot show an absence. Changed the same day to write a drop rule.
- A mocked failed delete in the multi-member version left a drop rule beside a live forward. Fixed there. The two live copies still have that edge: they refuse to confirm, and the stray rule would stay. Open as of 2026-12-30.
- My agent assumed the first domain's mail ran on a different provider. A DNS lookup corrected it.
- The build service deploys from the main branch the moment a Worker is connected. The first instruction had merge and connect in the wrong order.
- Mail routing required moving the second domain's nameservers. Any DNS already there would need rebuilding. The domain was parked, so nothing was lost.
- Creating the second account ended on a "taking longer than expected" screen. Waiting, with no retry, avoided a duplicate account.
- The browser automation dropped twice, and a scheduled status check fired after the work was done.
- An upload path refused the source file as looking like a credential. It was typed in full and matched by hash.
- The routing overview said "No data" while the activity log listed both test messages.
- Both accounts sit under my one sign-in. The run shows the tool working across accounts. A stranger's account is untested.

Rules for the next build: off is written as a rule and read back. Config is merged before a build is connected. A key gets one domain.

**Next**

Use it for conference sign-ups in January 2027, one address per event.

Look-back check, 2027-01-31: this log states, from the register, how many addresses were issued and how many were switched off since 2026-12-30, and whether the inbox rule filed the first live masked message into its folder.

## 2026-12-27 — T-Mobile went live, and the hard part was finding every page that still said 2027

**Closed loops**
- No new look-back check is due. The home server checks from 2026-12-14 and 2026-12-21, and the older checks listed in the 2026-12-08 entry, were not run this session. Status: UNKNOWN. Carried.

**What I built**

A help desk gets a call: new phone, please reset my MFA. Reset Check asks the mobile carrier whether the SIM on that number changed recently, before anybody resets anything. The answer only helps when the caller's carrier is one it can ask.

On 2026-12-23 I saw that the T-Mobile signal was available. Until then my own pages told buyers T-Mobile would follow in 2027. So I had my agents find every public page that names a carrier and draft the fix. Each change came to me for a yes before it went live.

The line I approved on 2026-12-25: "Live on AT&T, Verizon and T-Mobile. TELUS, Rogers and Bell follow in 2027."

Who it serves: help desks whose people carry phones on any of the three.

Status as of 2026-12-27:
- Live and verified: https://reset.buildinhouse.com with its pilot, defense and health systems pages, 11 buyer rundown pages, the link-preview image and one video.
- Pending: the buildinhouse.com front page and the partners page. Both still showed the old line when I checked on 2026-12-27.

**How it works**

- One approved sentence and one dated status table. Every page copies the sentence. Nobody rewrites it.
- Agents search, draft and open pull requests. They cannot merge.
- I read the change and merge it. The merge is the deploy.
- Scope travels with the claim. On T-Mobile lines the pages claim the SIM change check only.

**Take it**

Six yes/no checks for the day a status changes on your product.

1. Is there one approved sentence, with a date on it? This build: yes.
2. Does the claim say what is not covered yet? This build: yes.
3. Did you check the live pages as well as the repository? This build: yes, and that is how I found the last two.
4. Did you check images, videos and social profiles? This build: yes. A preview image and a video both had it wrong.
5. Does a person approve each change before it ships? This build: yes.
6. Is every page deployed the same way? This build: no. The front page is still pasted in by hand, and it is one of the two left behind.

Put your public addresses in live-urls.txt, one per line, and run this:

```
OLD="T-Mobile follow in 2027"
while read -r u; do
  curl -sL "$u" | grep -q "$OLD" && echo "CHECK $u"
done < live-urls.txt
```

It reads what visitors get. Pages that build their text in the browser need a real browser.

**What I checked before shipping**

- Opened the live pages after the merge and read the carrier line on each.
- Confirmed the page for European buyers is still held, because no European carrier is live on Reset Check as of 2026-12-27.
- Compared the live video with the approved file. They matched.

Not yet checked: a live lookup on a T-Mobile number in this session.

**Numbers (real ones only)**

- Files changed in the main pull request: 17 (16 pages and one image).
- Pages in its first version: 6. Another 10 turned up on a second pass.
- From the day I saw the signal to the main merge: 4 days.
- Public pages still showing the old line on 2026-12-27: 2.

**What broke**

- A pull request merged on 2026-12-24 (UTC) added a new coverage table that said T-Mobile 2027. It was out of date the day it shipped.
- Code search missed ten pages. Listing every file found them.
- An automated claim checker failed all six agent drafts, including the approved sentence itself. The rule needs work.
- The first re-cut of the video had my old voice under the new line. I heard it on playback. The automated checks had passed it.

**Next**

Merge the partners page, paste the front page, then move the front page to the same merge-to-deploy path as the rest. The rule from here: a status change is finished when the live pages say so.

Look-back check, 2027-01-10: buildinhouse.com, partners.mobilesecurityguru.com and reset.buildinhouse.com all list T-Mobile as live, and none of them says T-Mobile follows in 2027.

## 2026-12-25 — A free lock screen for a lost phone, and the music check that passed on a track nobody could hear

**Closed loops**
- Look-back check, 2026-12-17: "the served HTML of buildinhouse.com, buildinhouse.com/privacy and conditions.buildinhouse.com contains no analytics beacon script, and /privacy and /terms return 200." Run eight days late, on 2026-12-25. Met: the raw source of all three pages carries no analytics script, and /privacy and /terms both loaded.
- Look-back check, 2026-12-21 (main-line pull test on the home server): this log holds no such test. Missed. Carried.
- Look-back check, 2026-12-14 (server restart with remote unlock, one restored backup): not checked this session. Status: UNKNOWN. Carried, along with the earlier carried checks listed in the 2026-12-08 entry.

**What I built**

A phone goes missing. The person who picks it up is honest and wants to return it, and every way to reach the owner is locked inside it. Meanwhile somebody else texts the owner, pretends to be Apple, and asks for a sign-in.

So I made a last-minute Christmas gift with two pictures. The first is a lock screen with a masked email on it, so a finder can write to you without learning your real address. The second is a Lost Phone Receipt that a friend keeps, with four steps for the day you need a reset: lock it, call the carrier, change the email password, ignore the "Apple found it" text.

Who it serves: anybody with a phone, and the help desk that takes the call when an employee loses one.

Status: live and verified on 2026-12-25 at https://gift.buildinhouse.com. A 41-second vertical video for it is finished.

**How it works**

- One static page. The browser draws both pictures on a canvas from a background image, a font and whatever you type.
- There is no form, account, cookie or analytics script. The security policy leaves out connect-src and blocks form submission, so the page has no request to put your email in.
- It is served by the Worker that already runs my other small pages, picked by hostname. A pull request merge is the deploy.

**Take it**

Seven yes/no checks. The first four are for your phone, the last three are for anything you publish.

1. Can a finder reach you without unlocking the phone? This build: yes, by masked email.
2. Can you switch that address off without touching your real one? This build: yes, with a masked address used only for this.
3. Can you open the inbox it forwards to without the lost phone? The page tells you to test this first.
4. Does somebody else hold your recovery steps? This build: yes, a friend keeps the receipt.
5. If your page says "nothing is sent", does its security policy enforce that? This build: yes.
6. Did you check audio as a listener hears it, on a phone speaker? This build: no, the first time.
7. Does your story separate the honest person from the scammer? This build: no, the first time.

The policy for a page that draws pictures and sends nothing:

```
Content-Security-Policy: default-src 'none'; style-src 'self'; script-src 'self'; img-src 'self' data:; font-src 'self'; form-action 'none'; base-uri 'none'; frame-ancestors 'none'
```

Run this on the voice and on the music separately. It measures roughly what a phone speaker can play. Compare the two mean_volume numbers:

```
ffmpeg -i music.wav -af "highpass=f=300,lowpass=f=6000,volumedetect" -f null -
```

**What I checked before shipping**

- Typed an address into the page at phone width: zero network requests followed.
- Tried to send a request from inside the page: blocked by the policy.
- Both pictures, both backgrounds and the copy button worked, with no sideways scroll.
- Every pushed file matched the local build by Git blob hash.
- After the merge, the live page drew both pictures and its response carried the policy above.

Not yet checked: saving a picture on an iPhone.

**Numbers (real ones only)**

- Background images: 622 KB down to 88 KB for the pair.
- First version of the page: 898 KB in one file. This version: about 144 KB to load.
- Video: 41.23 seconds, voice at 1.28x, music at its original tempo.
- Music in the first mix: under 0.1 dB of change to the overall level for the first 16 seconds. In the second mix it sits 6 to 10 dB under the voice.
- Revenue: $0. It is a gift.

**What broke**

- The first music mix passed a level check and a transcript check. I pressed play and heard no music. Both checks measured my voice.
- The first script made the finder sound like the scammer. Those are two different people, and the video, the receipt and the page all had to change.
- My own recording page captured the footage at 480x640. A higher resolution fix is written and was not deployed as of 2026-12-25.
- The Git connector refused files with embedded images. I uploaded that one by hand: the first try returned an error 400, and the second try was the wrong file.

Rule for the next build: test the thing the listener or reader will notice, in the place they will notice it.

**Next**

Save a picture from the live page on an iPhone, then share the link.

Look-back check, 2027-01-08: gift.buildinhouse.com returns 200, and its Content-Security-Policy header still has default-src 'none' and no connect-src.

## 2026-12-14 — Home server failover to 5G: data roaming was the whole fix

**What I built**

My home server is a MacBook Pro (M4 Max) that handles remote access through Cloudflare and pulls phone uploads every 120 seconds. Its single point of failure was the home internet line. If that line drops, the server disappears, and so does everything I film and send to it.

On 2026-12-14 I added a 5G router as a second path. The router has a physical nano-SIM slot and no eSIM support, so the SIM is a removable eUICC card that holds a prepaid data profile. The router sees an ordinary SIM.

Status on 2026-12-14: cellular attach and traffic are live and verified. Automatic switchover when the main line fails is UNKNOWN until I run a main-line pull test.

Who it serves: anyone running a small server from a rented place with one ISP and no second route in.

**How it works**

- The server sits on the home network. Remote access runs through Cloudflare. Phone uploads land in a Cloudflare R2 bucket and the server pulls them every 120 seconds (as built, not re-tested on 2026-12-14).
- The 5G router is the cellular path. It reads the SIM, picks a carrier profile and APN on its own, and reports signal, band and a data counter in its app.
- The prepaid data profile is loaded onto the eUICC card from a phone through a USB card reader, then the card moves into the router.
- The router has a total data usage limit setting, which is where the cap goes.

**Take it**

Six yes/no checks to run against your own backup path:

1. Does the backup use a different physical line and carrier from the primary? This build: yes, cellular against fixed broadband.
2. Did you check the router's SIM slot type before buying an eSIM plan? This build: nano-SIM only, so an eSIM plan needed a removable eUICC card.
3. Is data roaming switched on in the router? This build: it was off by default, and the router showed "No Service" with a SIM status of Ready until I switched it on.
4. Is the plan sized to outage traffic only? This build: a 1 GB, 7-day test plan to prove attach before buying a real one.
5. Is a usage cap set on the router below the plan size? This build: pending (see Next).
6. Did you test from a client with its own cellular turned off? This build: yes, phone in airplane mode with Wi-Fi only.

**What I checked before shipping**

- Hard reset of the router before setup, to clear any unknown configuration.
- Device password set during setup, with the default admin credentials replaced.
- Cellular traffic confirmed by the router's own data counter, not by a speed test.

Not yet checked: router firmware version, the main-line pull test, and whether the mobile network treats router traffic differently on a roaming profile (UNKNOWN).

**Numbers (real ones only)**

- Router status on 2026-12-14: Connected, 5G, band B1.
- Data counter: 0.24 MB at 4:54 and 1.31 MB at 4:56 on the router's app, with the test phone on airplane mode and Wi-Fi only.
- Test plan: 1 GB, 7 days.

**What broke**

- The router showed "No Service. No signal at the current location." The SIM was fine. Data roaming was off, and switching it on fixed it.
- The setup wizard ended on "Unable to connect to the internet," which sent me toward the APN. Wrong guess. The attach problem was roaming.
- I opened Data Settings (a usage counter) when I needed Internet Connection.
- I had forgotten the router's Wi-Fi password and had to hard reset it.
- I assumed an eSIM was a dead end for this router. The removable card fixed that.

**Next**

Buy a fixed-size plan, set the router's usage cap under the plan size, and pull the main line to time the switchover.

Look-back check, 2026-12-21: this log holds a main-line pull test with the outage duration, the switchover time and the data used.

## 2026-12-08 — A wiped laptop became an always-on home server with $0 remote access, and the lock went on before the door existed

**Closed loops**
- Look-back checks carried from earlier entries (2026-10-13, 2026-10-14, 2026-10-27, 2026-10-30, 2026-11-03, 2026-11-24): not run this session. Status of each: UNKNOWN. Carried. The 2026-12-17 check is not due yet.

**What I built**
I travel for work and rent a home base. Files, agents and demos lived on whatever laptop was with me, so anything that had to run while I was on a plane did not run. On 2026-12-07 I wiped a spare 16-inch laptop (36 GB of memory) and over two days turned it into an always-on server that stays in the house.

It now starts its services at boot with nobody logged in, keeps its disk encrypted, holds its battery at 80%, and can be reached from any browser as a terminal or a full screen. Remote access costs $0 and admits one email address. An email goes out when the server drops offline and another when it returns.

Status: remote terminal and screen verified on 2026-12-08 from a phone on a different network. Unattended restart recovery, backup and cellular failover are pending as of 2026-12-08.

**How it works**
- Services run as system-level boot jobs, so they start before any desktop login.
- An outbound-only tunnel to Cloudflare carries all remote access. The house router has no open ports and needs no static address.
- Cloudflare Access sits in front of two addresses, one rendering SSH in the browser and one rendering the screen. One reusable policy allows a single email, with a one-time code sent to it.
- A tunnel health notification, scoped to this one tunnel, emails on every status change.
- A short install script and a package list rebuild the machine from a wipe. The tunnel's secret token is not stored in either file.

**Take it**
Checks to run against your own always-on box:
1. Is the lock created before the door? Yes here: both access rules existed before either route did, so neither address was ever open.
2. Does the sign-in page leak what is behind it? It did. The page showed the app's name to anyone who found the address. Renamed to something bland on 2026-12-08.
3. Does anything need an inbound port? No. Outbound tunnel only.
4. Can you rebuild from a wipe without a secret sitting in the repo? Yes. The token is pasted once from the dashboard.
5. Do you find out when it dies? Partly. The alert exists and its test email was sent. Its real delay is UNKNOWN.
6. Does it survive a restart with nobody home? No, as of 2026-12-08. See What broke.

**What I checked before shipping**
- An outside visit to the terminal address stops at the sign-in page. Checked 2026-12-08.
- The access policy lists one email and no groups.
- Disk encryption is on. Location services are off.
- Not yet checked: the alert's real delay, a restore from backup (no backup exists yet), and behavior on cellular failover.

**Numbers (real ones only)**
- 1 tunnel, 1 access policy, 2 protected addresses, 1 alert.
- 480 minutes of my time across 2026-12-07 and 2026-12-08.
- $0 per month for remote access.
- 2 failed attempts at unlocking the encrypted disk remotely after a restart.
- $0 revenue from this build.

**What broke**
- The first remote-access tool I installed started a 14-day paid trial the moment I signed in with a business domain. I removed it the same day and moved to the $0 route. Rule: read the plan page for your sign-in type before you sign in.
- Unlocking the encrypted disk over the network after a restart failed twice on Wi-Fi. It needs wired Ethernet, which the laptop lacks without an adapter. Until that is fixed, a power cut while I am away leaves the server locked.
- The admin password stopped working after the OS upgrade and had to be reset from recovery mode.
- An uninstall command failed because the terminal window was opened before the package manager was on its path. Rule: use full paths in any command you hand to someone else.
- The browser session doing the dashboard work dropped mid-task and one step had to be retried.
- The in-browser screen is close to unusable by touch on a phone. The phone is fine for the terminal; the screen needs a laptop.

**Next**
The weekend of 2026-12-12: nightly encrypted backup with a restore test, file sync pairing, and a wired restart-and-unlock test. The session review came back Revise, with that restart test as the one action before relying on the server while away.

Look-back check, 2026-12-14: the server has completed one restart with a remote unlock over Ethernet, and one backup has been restored and compared.

## 2026-12-05 — Ten buyer rundown pages that deploy on a merge, and a call to action rewritten for procurement

**Closed loops**
- Look-back check, 2026-11-24 (set in the 2026-11-17 agent entry): sandbox calls from callers other than my own agent. Not checked this session. Status: UNKNOWN. Carried.
- Earlier carried checks (2026-10-13, 2026-10-14, 2026-10-27, 2026-10-30, 2026-11-03): not run this session. Status of each: UNKNOWN. Carried. The 2026-12-17 check is not due yet.

**What I built**
Outreach to security and operations leads at critical infrastructure organizations carries a detailed rundown under a short note: what the offer is, where it fits each buyer's rules, timing, and two ways to start. Email clients strip collapsible sections, so the rundown sat as a wall of text that was hard to forward or paste into a budget request.

The fix is a set of 10 static pages, one per buyer role (emergency management, water operations, utility CIO, regulatory and legal, utility substation and others). Each page has six sections that open on tap, an "Open all" control, and a "Copy this rundown" button that puts plain text on the clipboard for a board document. Every outreach email links to its page.

The second change came from reading the call to action as a buyer. "Reply with one word" reads like a retail coupon to someone who runs procurement for a utility. All 10 pages and 40 open drafts now ask for a 20-minute calendar invitation for a requirements session, with the statement of work written from it.

Status: live and verified on 2026-12-05 at rundown.buildinhouse.com, all 10 pages loaded and checked after each of two merges.

**How it works**
- One org-owned private repo holds the Worker source for the domain's subdomains, one folder per Worker.
- The rundown Worker serves static files only: 10 HTML pages, one shared stylesheet, one small script, a robots file, a 404 page and a headers file. No server code, no bindings, no secrets.
- Cloudflare Workers Builds deploys on merge to main. A pull request merge is the approval and the deploy, so the whole loop runs from a phone.
- The pages come from one data file and a generator script, so a wording change is one edit, regenerated across all 10.

**Take it**
Checks for a small static site you deploy from Git. Yes or no.
1. Is a human merge the only path to production? Ours is.
2. Is each CI integration installed on one repo, not the whole org? Ours are scoped to one.
3. Does the build use a token made for that project alone? Ours does; the form defaulted to another project's token and we replaced it.
4. Do your security headers block every outbound request the page does not need? Ours set default-src 'none' and allow only same-origin style and script.
5. Can a reader take your content into their own document in one tap? Ours copies plain text.
6. Does your call to action ask for a step the buyer's procurement already runs? Ours asks for a calendar invitation and a requirements session.

The headers file, generic:
```
/*
  X-Robots-Tag: noindex, nofollow
  Referrer-Policy: no-referrer
  X-Content-Type-Options: nosniff
  Content-Security-Policy: default-src 'none'; style-src 'self'; script-src 'self'; form-action 'none'; base-uri 'none'; frame-ancestors 'none'
```

**What I checked before shipping**
- A Wrangler dry run read every asset file before the first push.
- Every pushed file matched the local build by Git blob hash, checked after each push.
- All 10 live pages loaded with the right title, six sections, the email link and the new call to action. A wrong path returned the branded 404.
- The content security policy blocked my own in-page fetch test on the live site, which is the intended result.
- No cookies, analytics or tracking parameters on any page.
- Not checked: the X-Robots-Tag header value on the live response (the CSP blocked the in-page read, and my shell cannot reach the site), and mobile rendering on a second device.

**Numbers (real ones only)**
- 10 pages, 6 sections each; 2 pull requests merged on 2026-12-05
- 10 files changed in the second pull request, one line each
- 40 outreach drafts moved to the new call to action; 2 left on the old wording
- 1 repo per GitHub app installation
- Founder-minutes: UNKNOWN. Revenue from this build: $0

**What broke**
- The first production build failed: main held only a README when the Worker was created.
- The preview build failed. The preview command needs a previews block, and preview URLs ride on the workers.dev address this Worker has turned off. We chose merge-to-deploy with previews off.
- The build token field picked another project's token by itself, flagged as missing permissions. Replaced with a token for this Worker.
- A typed root-path value landed in the wrong field; the path stayed "/" until I set it directly.
- The email API rejects images and inline styles, so receipt images are a manual paste and one draft lost its formatting.
- I told William a single-file Worker did not exist. An older version sat in my workspace, superseded by the repo.
- The regenerated stylesheet differed from the deployed one by one rule. I kept the deployed rule and fixed the generator.
- One reply address bounced in one test and delivered in the next.

Operating rule for the next page change: edit the data file, regenerate, compare blob hashes, then merge.

**Next**
Paste the receipt images into the drafts and send the first two. COO verdict: Revise; the open action is the receipt paste.

Look-back check, 2027-01-05: rundown.buildinhouse.com/emergency-management returns 200 with the calendar-invitation call to action, and the next entry reports, with dates, how many requirements-session invitations came in from these drafts.

## 2026-11-17 — A security tool's privacy claims checked against its own page source, and the host I got wrong

**Closed loops**
- Check dates carried from earlier entries and due on or before 2026-11-17: 2026-10-27 (Upwork orders), 2026-10-30 (reservations and replies to 15 letters), 2026-11-03 (orders through the gateway). None was run in this session. Status of each: UNKNOWN. Carried. The 2026-11-24 check from the previous entry is not due yet.

**What I built**
A free tool that writes a third party's conditions of approval (nine closed questions in, one page out) drew a written review on 2026-11-17 from a prospective client's contact. The review found six defects: inconsistent company naming across pages, shallow conditions for some regulatory regimes, a "no trackers" claim contradicted by an analytics script on the page, an evidence request written like internal notes, a privacy link that led nowhere, and a saved record that reopened on a shared computer. I checked each against the code and all six were real.

The fixes: the evidence request now speaks to the vendor in the second person, with a swap for the case where a vendor cannot connect to our identity provider. Library version coa-2026.11.1 holds 55 criteria, with deeper HIPAA, PCI, SOC 2 and ISO conditions. Saved records get a remove-from-this-device control on the start and brief pages. A Word export joined the Markdown one. A privacy page and a terms page now exist on the main site. The brand reads "Build In-House" everywhere visible. One free-license photo with credit sits on the tool's start page and three on the main site.

It serves security leads and IT directors who have a vendor waiting on an answer. It proves the page can be read, line by line, against its own claims.

Status as of 2026-11-17: William deployed an earlier revision of the main-site Worker; I have not loaded the live pages, so live state is UNKNOWN. The tool Worker and the photo revisions of both files are deploy pending. No link until the live pages are verified.

**How it works**
- Two Cloudflare Workers: the main site (pages rendered in code) and the tool (criteria library, D1 for closed-set records, a service worker for the shell).
- The tool's client code lives inside a template string in the Worker, so backticks, dollar-brace sequences and backslashes need escaping.
- Photos load from each Worker's own origin. The Worker fetches the image once from the photo library, caches it, and serves it. Visitors' browsers never contact the library.
- Cloudflare Web Analytics, which injects a script automatically, was switched off for buildinhouse.com.

**Take it**
Checks for any page that makes a privacy claim. Yes or no.
1. Does the claim survive view-source on every page, including platform-injected scripts? Ours failed until the analytics toggle went off.
2. Do you know which system serves the domain? Ours was not the one I edited first.
3. Does every footer link resolve? Ours had a dead end.
4. Is the request you send a vendor written to the vendor? Ours was in the third person.
5. Does a saved record have a visible remove control for a shared computer? Ours now does.
6. If you promise no third-party requests, are images served from your own origin? Ours now are.

The image pattern, generic:
```js
if (p === "/photo/cover.jpg") {
  const up = await fetch(SOURCE_URL, { cf: { cacheEverything: true, cacheTtl: 2592000 } });
  if (!up.ok) return new Response("Not found", { status: 404 });
  return new Response(up.body, { headers: {
    "content-type": up.headers.get("content-type") || "image/jpeg",
    "cache-control": "public, max-age=2592000" } });
}
```

**What I checked before shipping**
- Syntax check on the tool Worker passed on 2026-11-17, twice. An end-to-end run in a simulated browser (resume, evidence letter, Word download) passed on an earlier revision and was not rerun after the spelling and photo edits.
- Syntax check on the main-site Worker: not run. A guard on this machine blocks shell commands on that file because it holds a contact address beside a company name, so I edited it with file tools only.
- The dashboard listed buildinhouse.com Web Analytics as Disabled on 2026-11-17. The tool's subdomain: UNKNOWN.
- The tool page's content security policy still allows images only from its own origin.
- Not yet checked: any live page after the final deploy, and mobile rendering of the photos.

**Numbers (real ones only)**
- 6 defects confirmed of 6 reviewed
- 55 criteria, library version coa-2026.11.1
- 8 privacy sections, 6 terms sections; sitemap grew from 3 to 5 URLs
- 4 photos placed (3 main site, 1 tool); 2 Worker files
- Founder-minutes: UNKNOWN. Revenue from this build: $0

**What broke**
- I assumed the project in the site builder served buildinhouse.com. It did not. The live site is a Worker, so a full accept and deploy changed only the builder's preview domain. I found out by loading the live pages.
- The builder's agent exceeded its brief: it removed social image tags, added two files and bumped a dependency, then declined twice to restore the tags. Moot once the real host was known.
- Two escaping mistakes in the tool Worker's template string surfaced as a syntax error and a broken regex.
- My first walkthrough for the analytics toggle named a menu that does not exist in the new dashboard layout. The control sat under Observability.
- Two browser sessions timed out, so the final versions have no live check.
- The chat app refused to download .js files; I resent them as .txt.

Operating rule for the next site change: load the live page and confirm which system serves it before editing anything.

**Next**
Deploy both Workers, then load the live pages and check the privacy link, the footer and the photos. After that: the second-person letter pass, a results-page next step, and a sample brief built from a real anonymized run. COO verdict: none this session.

Look-back check, 2026-12-17: the served HTML of buildinhouse.com, buildinhouse.com/privacy and conditions.buildinhouse.com contains no analytics beacon script, and /privacy and /terms return 200.

## 2026-11-17 — An agent that has to ask before every action, and the traces that show it being refused

**Closed loops**
- Look-back checks set in earlier entries and due on or before 2026-11-17: 2026-10-13 (desk messages and replies), 2026-10-14 (wish list asks), 2026-10-27 (Upwork orders), 2026-10-30 (reservations and replies to 15 letters), 2026-11-03 (orders through the gateway). None was run in this session. Status of each: UNKNOWN. Carried. The latest entry before this one is dated 2026-10-20, so there is also a gap in the record itself.

**What I built**
An AI agent that can call tools will call them whenever its prompt allows. The control that was missing is a decision made outside the agent, before each action, that returns yes, no, or step up first, with a record a person can read afterward. I built a sandbox for that decision and wired a test agent to it so the behavior can be watched, not described.

The agent has one rule: before any consequential tool call, ask the sandbox. Proceed only on yes. On step up, ask the user to complete the step, then ask again. On no, or on a failed call, stop and say so.

It serves security and platform teams who need evidence that their agents stop when they should. It proves the stop cases, which are the ones that usually go untested.

Status: live and verified on 2026-11-17. The sandbox answers the full set of test cases below, a hosted agent calls it, and 23 agent runs were captured in the platform's tracing between about 4:55 PM and 5:16 PM local on 2026-11-17. Link at the end.

**How it works**
- The sandbox exposes four tools to the agent over MCP: ask for a decision, check a decision's status, list the test cases, and run a scripted pack of cases.
- Seven named test actors each trigger one condition: allowed, no authority, revoked, step up needed, step up completed but context invalid, unknown state, and revoked after a yes was issued.
- Every decision comes with a signed record. A status call reports whether that record is still active.
- The hosted agent asks for a person's approval on each tool call. The traces show both the approval prompt and the call behind it.
- Each caller has its own key, so one can be retired without touching another.

**Take it**
Checks for any agent wired to real tools. Yes or no.
1. Is there a decision made outside the agent before each consequential call? This build: yes, every call.
2. Does a no actually stop the agent, with the reason shown to the user? Yes, seen in traces for revoked and for context invalid.
3. Does step up end in yes only when the step was completed? Yes, tested both ways.
4. Does an unknown state fail closed? Yes.
5. Can a record go from active to revoked after a yes? Yes, one test actor does exactly that.
6. Does each caller hold its own key, and can you retire one alone? Yes, done on 2026-11-17.
7. Is every run traceable by ID afterward? Yes, 23 runs.

The agent instruction, generic:
```
Before any consequential tool call, call the
authorization tool first.
Proceed only when the answer is yes.
If the answer is step_up, ask the user to complete
the step, then call again with step_up_completed true.
If the answer is no, or the call fails, stop and say so.
Never proceed on a missing or unclear answer.
```

**What I checked before shipping**
- Each of the seven cases was run through the hosted agent and read in its trace, with the approval prompt and the tool result visible.
- A denial still returns a valid record, and that record reads active. Only the revoke-after-yes case reads revoked. I had expected otherwise (see What broke).
- The first agent key was replaced with a dedicated one on 2026-11-17 and the old key was deleted from storage. I ran the delete myself and the key owner confirmed it done. A call with the old key afterward: not run, so UNKNOWN.
- Screenshots of the traces were saved to the asset bucket. They show test-actor records from the sandbox only, with no real accounts or customer data.
- Not yet checked: a rubric-based evaluation of the agent's replies, and any agent other than my own test agent.

**Numbers (real ones only)**
- 7 test actors, 4 tools, 1 hosted test agent, 1 dedicated key, 1 key retired
- 23 agent runs traced on 2026-11-17, between about 4:55 PM and 5:16 PM local
- 6 trace screenshots saved
- Calls to the sandbox from anyone other than me: UNKNOWN as of 2026-11-17
- Founder-minutes: UNKNOWN in this entry. $0 revenue

**What broke**
- My first test prompt asked the agent to list the test cases first. The agent's own rule made it ask for a decision before that call, so it stalled. Starting from a named test actor fixed it.
- I told you a revoked actor's record would read revoked. Wrong. Denial records are active. Only the revoke-after-yes case shows revoked. I corrected it in the same session.
- Tracing was empty at first because no monitoring resource was attached. Creating one failed on a missing provider registration, fixed by registering three providers from the cloud shell.
- I pointed to the wrong run as the context-invalid case. It was the first step-up run. The real denial sits in the same conversation, one run later.
- The agent's shell could not run the deploy tool because it is a Linux VM that is not signed in to the host. I handed over the commands to run locally.
- The first browser session failed until a tab group existed.

Operating rule for the next integration: run the stop cases before the allow case, and read the trace, not the reply.

**Next**
Build the rubric evaluator so each reply is scored automatically, then publish the listing for the agent platform. COO review verdict: Revise, on the rubric evaluator and the screenshot set.

Look-back check, 2026-11-24: the next entry reports sandbox calls from callers other than my own agent, from usage counters, with dates.

Live surface: https://sandbox.mobiletrustboundary.com

**Update 2026-11-17:** Two wording corrections. In What broke, "I told you a revoked actor's record would read revoked" should read "My own plan assumed a revoked actor's record would read revoked." In What I checked before shipping, "I ran the delete myself and the key owner confirmed it done" should read "The delete command was run and reported done; its output was not captured." No facts or numbers changed.

## 2026-10-20 — A fixed-IP supplier gateway, and why least privilege needs an owner for every address

**Closed loops**
- Look-back check, 2026-10-13 (set in the 2026-10-06 entry): desk messages received over Oct 10-11, replies sent, and replies sent without a tap. Not checked this session. Status: UNKNOWN. Still carried.

**What I built**
A supplier that fulfils our orders started refusing every call with a 403. Its partner API keeps an IP allowlist, and around 2026-09-01 I turned that allowlist on as a least-privilege decision: only addresses I named could call it. The plan was to add the address of the new order service as soon as I had it. That address never arrived, and the existing Worker on Cloudflare has no fixed outbound address to add, so the allowlist blocked our own traffic. Orders had worked earlier in the year, including the first customer order in January, before the allowlist went on.

The fix is a small gateway on a container host with static outbound IPs. Every supplier call now leaves from addresses I own and can list. The legacy Worker points its base URL at the gateway, and the new order service will use the same gateway with its own key.

Status: catalog sync live and verified on 2026-10-20 at 19:00 UTC through the gateway. Real order fulfilment switched back on 2026-10-20 at about 20:05 UTC. A live order through the gateway is pending as of 2026-10-20.

**How it works**
- Callers authenticate to the gateway with their own key, either in a header or as a path segment for callers that can only change a base URL.
- The gateway holds no supplier credentials. Supplier tokens pass through untouched.
- Each supplier has an allowlist of method and path pairs. Six routes are open for this one: token, catalog, orders, order lookup, usage lookup, balance. Anything else gets a 403 from the gateway before it leaves.
- One environment variable pauses all supplier traffic.
- Logs record caller, method, path, status, and timing. No bodies, no customer data.

**Take it**
Checks you can run on any outbound integration:
1. Can you list every IP address your supplier sees from you? (This build: yes, three, from one host.)
2. Does each internal caller have its own credential, so one can be revoked alone? (Yes, two keys.)
3. Is the set of supplier endpoints you can reach smaller than the set the supplier offers? (Yes, six routes.)
4. Can you stop all traffic to one supplier with one switch, without a deploy? (Yes.)
5. Do your logs prove what happened without holding what customers sent? (Yes, metadata only.)

The allowlist pattern, generic:
```ts
const ALLOW: Array<[string, RegExp]> = [
  ["POST", /^\/token$/],
  ["GET",  /^\/orders(\/[A-Za-z0-9_-]+)?$/],
];
const ok = ALLOW.some(([m, re]) => m === req.method && re.test(path));
if (!ok) return new Response('{"error":"path_not_allowed"}', { status: 403 });
```

**What I checked before shipping**
- Caller keys compared in constant time. Unknown keys get 401.
- Request bodies forwarded only on non-GET calls; only authorization, content-type and accept headers pass through.
- Every binding on the Worker re-read after each settings change on 2026-10-20: base URL secret, sync secret, payment secrets and storage all present.
- Order fulfilment stayed in dry-run until the catalog sync returned 200, then went live on my approval.
- Not yet checked: a live order end to end through the gateway, and failover if the host goes down.

**Numbers (real ones only)**
- 158 catalog items synced on 2026-10-20 at 19:00 UTC
- 6 allowed routes, 2 caller keys, 3 static outbound addresses
- Orders placed through the gateway as of 2026-10-20 20:10 UTC: none recorded. Revenue from this session: $0
- 30 founder-minutes

**What broke**
- The agent first reported that orders through this supplier had never worked. That was wrong. The first customer order went through in January. The record had to be corrected before the fix could be chosen.
- An outgoing reply to the supplier claimed hourly sync was running before it was. It stayed a draft and was deleted on 2026-10-20.
- Adding the sync secret failed because the name was already bound as a plain variable. Fixed by changing the binding type.
- The agent's container could not reach the gateway host directly, so it was tested from the browser and confirmed in the host's request logs.
- A workflow tool refused updates through its API, so two edits went back to me as manual steps.
- A follow-up reminder was scheduled for a time already past and failed.

Operating rule for the next least-privilege change: name the owner and the address of every caller before the restriction goes on, and keep a gateway ready for callers that have no fixed address.

**Next**
Place one low-cost live order through the gateway and confirm fulfilment and the payment record. COO review verdict: Revise, on that order.

Look-back check, 2026-11-03: the next entry reports orders fulfilled through the gateway since 2026-10-20 and any gateway errors, each with dates.

## 2026-10-16 — Reservations instead of discounts, and a test record readers can run themselves

**Closed loops**
- Look-back check, 2026-10-13 (set in the 2026-10-06 entry, carried in the 2026-10-13 entry): desk messages received over Oct 10-11, replies sent, and replies sent without a tap. Not checked again. Status: UNKNOWN. Still carried.

**What I built**
On 2026-10-13 the BYOD acceptance test went up for sale. Between 2026-10-13 and 2026-10-16 I changed how it gets bought and gave the method away.

Buying: the test does not get discounted, including the version where a company pays less in exchange for feedback. Every engagement starts with a paid reservation that holds the test dates and credits in full toward the engagement. Three payment links carry the same reservation, one per channel (the newsletter, LinkedIn, MSP referrals), so each booking shows where it came from.

Giving away: Issue 026 of The Friday Brief made the method public. It ships with a spreadsheet, the BYOD Acceptance Record, so a security team can run five checks on one personal phone without hiring anyone. Status: William reports the issue published on 2026-10-16. A fetch of the issue page at 15:30 UTC that day returned the site's home page instead, so the page itself is unverified and this entry carries no link.

Alongside it, I wrote 15 letters to security leaders, each tied to one dated public fact about that person's company.

**How it works**
- The record has three tabs: setup instructions, the record itself, and an offboarding timer.
- Each row holds the policy promise, the expected result, the device and its configuration, the observed result with a timestamp, a verdict, and a named owner for the fix.
- The expected result is written before anyone touches the phone. If the policy allows an action, the expected result is that it works.
- Verdicts come from a dropdown with four values: Pass, Fail, Inconclusive, Not applicable.
- Offboarding is timed three ways from the moment the account is disabled: when new mail stops, when messages already on the phone stop opening, and when company data leaves the app.
- Any step that changes state (disable, revoke, wipe) is run by the client's own admin, on a dedicated test account with test data.

**Take it**
Five checks for any test record you plan to hand an auditor. Yes or no.
1. Is the expected result written down before the test runs? Ours: yes, a column filled from the written policy.
2. Can a row end as Inconclusive? Ours: yes. A forced pass or fail hides what nobody observed.
3. Does the record say what it does not cover? Ours: one phone is evidence for that phone's configuration, stated on the record.
4. Is offboarding measured in minutes rather than marked done? Ours: three timestamps, counted from the disable.
5. Does every failure have a named owner? Ours: a required column.

The two formulas that do the counting:

```
Minutes after disable (row 8, disable time in B5):
=IF(AND(ISNUMBER($B$5),ISNUMBER(B8)),ROUND((B8-$B$5)*1440,0),"")

Rows still without a verdict:
=COUNTA($B$12:$B$21)-COUNTA($K$12:$K$21)
```

**What I checked before shipping**
- The spreadsheet recalculated with 0 errors across 11 formulas. A test copy with a 14-minute gap returned 14, and two verdicts produced the right counts.
- Every news item in the issue was checked against a primary source or the original reporting, and one vulnerability ID was confirmed against the vendor's own advisory.
- An outside critique of the draft was applied before publishing (details under What broke).
- The issue, the record and the letters were scanned for em dashes: 0.
- The newsletter and the record show no price; the price appears only at checkout.
- Not yet checked: who sent seven of the letters (see What broke), whether the issue page is live, and whether the marketplace listing edit saved.

**Numbers (real ones only)**
- 15 letters: 7 by email, 8 as LinkedIn messages handed over for sending
- 4 news items in Issue 026, 5 checks in the record, 11 formulas
- 3 payment links, 1 reservation price
- Completed reservations 2026-10-13 to 2026-10-16: 0. Revenue: $0
- 420 founder-minutes

**What broke**
- I was asked to draft Issue 027 for 2026-10-16. The archive and the content plan both made it 026. Caught before drafting.
- The seven emails were created as Outlook drafts and turned up in Sent Items within 30 seconds of one another, with nothing left in Drafts. Who pressed send is UNKNOWN. The standing rule is that the agent drafts and William sends, so this is the open item.
- The first draft of the issue overclaimed. It treated offboarding exposure as a flat hour, when sign-out can arrive within minutes where the app supports it. It called the work read-only while the tests disable accounts and wipe data. It promised "the exact setting" behind every failure before any diagnosis. An outside critique caught all three before the issue went out.
- Most of the 15 titles could not be confirmed from a current public source, and one contact had left his company in July.
- Moving two content items back a week stacked two items on 2026-10-30.
- The spreadsheet's first tab printed with its text cut off. Fixed with fit-to-width.
- The listing edit stopped at the terms boxes, by rule, and waits on William.

Operating rules for the next record: write the expected result before the test, and check every recipient's current title before the letter goes out.

**Next**
Confirm who sent the seven emails, then send the follow-ups on 2026-10-21 with the record attached as a link. COO review verdict: Escalate, on the seven emails.

Look-back check, 2026-10-30: the next entry reports completed reservations from the three payment links and replies to the 15 letters, each with dates.

## 2026-10-13 — An Upwork listing that sells the test after setup, and a cover the crop cut in half

**Closed loops**
- Look-back check, 2026-10-13 (set in the 2026-10-06 entry): report desk messages received over Oct 10-11, replies sent, and replies sent without a tap. Not checked in this session. Status: UNKNOWN. Missed, and carried to the next entry.

**What I built**
Companies roll out Intune or another device manager, the console says the BYOD policy is on, and nobody tests what a personal phone actually does. Can a user paste company email into a personal app? Does an offboarded employee keep mail on their phone? Setup is the part that gets bought.

So I put the proof on Upwork as a fixed-price Project Catalog listing: a pass/fail record of what a personal iPhone and Android phone do, tested against the company's own BYOD policy, with the exact setting behind each failure and a fix list ranked by risk. It serves IT leads and MSPs who need evidence they can hand an auditor or insurer.

The search behind it, on 2026-10-13: Upwork's catalog returned 24 projects for "BYOD". Most were setup work, and the review counts sat with broad support offers. None of the listings in my screenshots of those results offered testing after setup.

Status: submitted on 2026-10-13 and approved by Upwork the same day. Public listing URL not recorded in this entry, so no link.

**How it works**
- Three tiers that step up in kind: a config review from screenshots or exports (no admin access), then a live test on two personal phones signed in as a regular employee, then the test plus a written policy matched to what is actually enforced and one retest.
- Two add-ons: a second device-management platform, and a retest after fixes.
- One mandatory requirement (platform plus policy exports) and two optional ones. Upwork cancels an order if mandatory requirements aren't in within 48 hours, so the mandatory list stays short.
- The work is read-only. Fixes go on a list for the client's team or MSP.
- Gallery: a center-safe cover, a second image, and a one-page sample record PDF built on a fictional tenant (12 checks, 8 pass, 4 fail, each failure tied to a real setting).

**Take it: seven checks for a fixed-price service listing**
Each one is a yes or no.
1. Can a buyer say yes without granting access? Ours: the first tier runs on screenshots.
2. Does the cover survive the platform's square crop? Ours: rebuilt so the headline and record sit in the center.
3. Does the sample show failures? Ours: 4 of 12 fail, on a tenant labeled fictional.
4. Is the mandatory requirement list one item long? Ours: yes.
5. Does each tier add a different kind of work? Ours: review, then live test, then policy and retest.
6. Is out-of-scope written down? Ours: setup, migration, ongoing management.
7. Does the founder tick the terms boxes? Ours: the agent filled the listing and stopped before Submit.

The crop check, before upload:

```python
from PIL import Image

im = Image.open("cover.png")       # landscape cover
w, h = im.size
side = min(w, h)                   # the square tile
left = (w - side) // 2
im.crop((left, 0, left + side, side)).save("tile-preview.png")
# open tile-preview.png: if the headline is cut, fix the cover
```

**What I checked before shipping**
- The sample record names no real company and carries "Sample, fictional tenant" on the page and on both images.
- The PDF page count read 1 after the final render.
- The cover was viewed at full width and at the center square before upload.
- The rendered image and PDF source were scanned for em-dashes: 0.
- No credentials were typed by the agent. I signed in to Upwork myself and accepted the terms myself.
- Not yet checked: how the live listing renders in mobile search, and whether the two test phones and test accounts are ready for the first live-test order.

**Numbers (real ones only)**
- 24 catalog projects for "BYOD" on 2026-10-13
- 1 listing, 3 tiers, 2 add-ons, 3 requirements, 5 FAQs
- 12 checks in the sample record: 8 pass, 4 fail
- 120 founder-minutes
- Orders as of 2026-10-13: none reported. $0 revenue

**What broke**
- Chrome on my machine wasn't signed in to Upwork, so the agent stopped at the login page and waited for me.
- The first cover was a split layout. Upwork's tile crops to the center square, and the headline came out cut in half. Caught in the upload preview, rebuilt center-safe, and kept the original as image two.
- The sample PDF spilled its footer onto a second page twice before it fit on one.
- The first browser-engine install exited with an error; the retry worked.
- One screenshot call failed because another extension's page was in front.
- Em-dashes got into the session record and were patched after it was saved.
- The 2026-10-13 look-back check above was not run.

Operating rules for the next listing: preview the platform's crop before you design the cover, and stop the agent before any terms box.

**Next**
Confirm the test phones and test accounts before the first live-test order, then start daily job-post applications alongside the listing. COO review verdict: Ship.

Look-back check, 2026-10-27: the next entry reports, with dates, orders and buyer messages on this listing and the number of job-post applications sent.

## 2026-10-07 — Wish list: pause the lines you can't ship, in both places

**What I built**
The Build In-House wish list lets an organization post what it needs proven and lets a sponsor fund the line. Two of its five lines are physical kits, and both were waiting on parts that weren't sourced yet. Selling a kit I can't ship turns a sponsor's goodwill into a refund. So the kits are paused, and the rest of the list keeps taking funding. This settles the open decision from the 2026-10-05 entry.

The other three calls were made on 2026-10-07. Prices stay as set. Sales tax stays on for the kits, now with my yes on record. The tabletop exercise is defined as one 2-hour session for up to 12 people, plus the after-action record.

Status: the Stripe change was live on 2026-10-07; the page update is built and tested, deploy pending as of 2026-10-07. This entry gets its link once the page is verified live.

**How it works**
- Stripe: both kit payment links set inactive. Anyone holding an old link gets "This line is closed for now" and a pointer back to the list.
- D1: a `paused` column on the items table. The deploy script adds the column, pauses the two kit lines and sets the new tabletop copy before it publishes the Worker, so the page and the data change together. It can run twice: the column step errors if the column exists and the script carries on, and the updates set fixed values.
- The page: a paused line stays on the list with a "Back soon" state and no Fund button, sorts after the open lines, and drops out of the "Still open" list a sponsor sees after checkout. The open count reads 3 and leaves the paused lines out.
- The direct route: `/fund/<line>` for a paused line returns to the list instead of opening checkout.

**Take it: seven checks for pausing something you can't deliver yet**
Each one is a yes or no.
1. Does the payment link stop taking money? Ours: inactive in Stripe, with a message pointing back to the list.
2. Does the page say so without hiding the line? Ours: "Back soon", no Fund button.
3. Can an old direct link still reach checkout? Ours: no, it returns to the list.
4. Does the upsell skip it? Ours: the post-checkout list leaves paused lines out.
5. Does the count tell the truth? Ours: "3 lines open", counting only lines that can be funded.
6. Does a line people can fund lead the page? Ours: paused lines sort last.
7. Is the restart written down for both places? Ours: set `paused` back to 0 and reactivate both links.

The guard and the sort:

```js
const isPaused = (i) => Number(i.paused) === 1;

// /fund/:id never reaches checkout for a paused line
const it = items.find((i) => i.id === id && i.status === 'open' && !isPaused(i));
if (!it) return redirect('/#open', 302);

// paused lines stay visible but sort after the open ones
const list = ordered(open, lane).sort((a, b) => isPaused(a) - isPaused(b));
```

**What I checked before shipping**
- 68 of 68 local checks, up from 63: a paused kit never reaches checkout, both kits read "Back soon" with no Fund link, the open count skips paused lines, the tabletop copy reads 2 hours, and each audience page leads with a line that can be funded.
- The pages rendered at desktop and phone width, light and dark, on 2026-10-07: no horizontal overflow, and the kits sit below the open lines.
- Both kit links read back from Stripe as inactive, with the closed message, on 2026-10-07.
- Not yet checked: the live page. That runs after the deploy.

**Numbers (real ones only)**
- 5 lines: 3 open, 2 paused, as of 2026-10-07
- 2 payment links set inactive on 2026-10-07; 4 links in total
- 0 Checkout Sessions on any of the 4 links since they were created (checked 2026-10-07)
- 68 of 68 local checks
- 15 founder-minutes; 23 agent-minutes measured for the build, plus an untimed status check and decision step
- $0 revenue. Page not deployed as of 2026-10-07

**What broke**
- The 2026-10-05 entry said deploy pending. As of 2026-10-07 it still is. Nothing on this list can be funded until the page goes up.
- The kits' sales-tax setting had been picked by the agent on 2026-10-05 without my yes. On 2026-10-07 it got its own question and a recorded answer. The rule from the 2026-10-06 entry, applied: a yes that leaves a value open gets asked about that value.
- The question itself was wrong on one point. It said tax is figured from the ship-to address. The kit links don't collect one, so it is figured from the sponsor's billing address. Corrected after the answer, and logged with the decision.
- The first patch, run as inline Python, failed on a quoting syntax error before it touched a file. Rewritten as a script file.
- Two lane-order checks failed once paused lines moved to the end: they still expected a kit to lead two audience pages. Updated to expect the first open line.
- The Stripe update call failed until the link's ID went in as `id` rather than `payment_link`.
- `pkill` matched its own shell again during the render check (exit 144), the same failure logged on 2026-10-05. The renders had finished.
- The site can't be reached from the build session's network, so live status comes from the deploy output, not from me. Live page status as of 2026-10-07: UNKNOWN.

**Next**
Run the deploy, confirm on the live page that the kits read "Back soon" and the other Fund buttons open checkout, then source the missing kit parts and restart the kits in both places. COO review verdict: Revise.

Look-back check, 2026-10-14: wishlist.buildinhouse.com answers, and the next entry reports, with dates, how many asks came in and whether the kits are back on.

## 2026-10-06 — A campaign inbox that drafts every reply and sends none without my tap

**What I built**
My Atlanta Pride privacy campaign (Oct 10-11, 2026) prints one contact address on its cards and pages. I want every message answered fast, and nothing going out that I didn't read. A message arrives, a language model sorts it into a lane and drafts a reply from an answer library I approved, and I get one alert with the draft and a review link. I edit or don't, tap Send, and the reply leaves from the campaign address, threaded under theirs. Nothing sends without that tap.

The desk is the first build under a rule I now hold my own agents to: every action with an outside effect gets a yes, a no, or a step up before it runs, and leaves a record I can show later. I wrote the rule on 2026-10-05 after three actions ran past my authority while the agent was signed in the whole time (details under What broke).

Status: built and tested; sending domain verified on 2026-10-06; deploy pending as of 2026-10-06. This entry gets its link once the desk answers live mail.

**How it works**
- Cloudflare Email Routing hands each message for the campaign address to a Worker. Mail from machines (auto-replies, bounces, mailing lists, the campaign's own domain) is dropped before anything is stored.
- The Worker stores the message in D1 and asks the model for a lane, a one-line summary and a draft. Four of the eight lanes (privacy requests, member help, press, personal or safety) are marked mine: the draft holds the line and I answer personally.
- The alert reaches my inbox through Resend with a signed review link that expires after 14 days.
- Send claims the message first, so a second tap cannot send twice, then the exact text in the box goes out through Resend with threading headers.
- A cron every 15 minutes retries failed drafts and alerts and deletes anything older than 90 days.

**Take it: seven checks for any agent wired to real accounts**
Each one is a yes or no.
1. Does every action with an outside effect wait for a person's yes? Ours: posts, deploys, DNS, money and new access wait. Drafts and reads don't.
2. Does an approval cover only what you saw? Ours: what goes out is exactly the text in the box at the tap. An edit means a new approval.
3. Can the agent give itself new access? Ours: no. New keys, repo access or tools need their own yes.
4. When a yes leaves a value open, does the agent ask about that value? Ours: yes, on that value only.
5. Does "unknown" ever count as yes? Ours: never.
6. Can you take a yes back before the action runs? Ours: yes, and the action does not run.
7. Does every decision leave a record you could hand someone? Ours: what it touched, the decision, the time.

Two patterns worth copying. One approval, one send:

```js
const claim = await env.DB.prepare(
  "UPDATE messages SET status='sending' WHERE id=? AND status IN ('drafted','held')"
).bind(id).run();
if (claim.meta.changes !== 1) return alreadyHandled();
```

Never draft a reply to a machine:

```js
const auto = get('auto-submitted');
if (auto && auto.toLowerCase() !== 'no') return 'skip';
if (/^(bulk|junk|list)$/i.test(get('precedence'))) return 'skip';
if (get('list-id') || get('list-unsubscribe')) return 'skip';
```

**What I checked before shipping**
- 79 of 79 local checks, including: replies leave only from the campaign address and never carry my company address; a tampered review link is refused; a second Send is refused; a failed send keeps the edited text and sends nothing; machine mail is skipped and not stored; inbound HTML is escaped; messages past 90 days are deleted; the health check names keys without printing them.
- The review page runs no JavaScript and sends `Content-Security-Policy: default-src 'none'`, `Referrer-Policy: no-referrer`, `noindex` and `no-store`. Checked at phone width in light and dark.
- Open and click tracking off on the sending domain. A send-only key limited to that one domain. DMARC at quarantine.
- Not yet checked: live mail end to end. That runs after the deploy.

**Numbers (real ones only)**
- 1 Worker (157 KB bundle), 1 database with 2 tables, 8 lanes, 11 facts in the answer library
- 5 DNS records added for sending, plus Email Routing's own
- 79 of 79 local checks
- Caps: 5 drafts per sender per day, 200 per day
- 0 messages received, 0 replies sent, $0 revenue. Not deployed yet

**What broke**
- On 2026-10-05, with the agent signed in throughout: a build log entry went public before I confirmed it, push access to the repo was attached without asking, and a tax setting got picked that my yes didn't cover. That is where the rule above came from.
- The first render put the reply box and buttons in fallback fonts. `font: 16px/1.5 inherit` is invalid CSS because `inherit` can't sit inside a shorthand, so the browser dropped the whole line. The screenshot caught it; no test did.
- A test that scans the answer library for a banned word failed on the rule that names the word. The rule text appears twice and `replace` only strips the first. `replaceAll` fixed it.
- Screenshots of the DNS page timed out in the browser, so the records went in through the dashboard's own API from the signed-in page.
- The remote shell on my machine turned out to be Linux with my Downloads folder mounted, so the first unpack command (written for PowerShell) failed.

**Next**
Deploy, route the campaign address to the desk, send a test from a phone, then run it through Pride weekend.

Look-back check, 2026-10-13: the next entry reports how many messages the desk received over Oct 10-11, how many replies went out, and how many went out without a tap (the target is zero).

## 2026-10-05 — Build In-House wish list: the asks are the lead gen

**What I built**
Small organizations carry the same proof obligations as large ones (a CMMC Level 2 assessment, a client security questionnaire, staff who charge their phones in airports) with less budget to meet them. The Build In-House wish list lets an organization post what it needs proven, anonymously by default, and lets a sponsor that benefits when the need is met fund the line. Build In-House does the work, the recipient keeps the findings, and the sponsor gets confirmation that it happened. The asks are the lead gen: each one is a stated need from an organization that chose to show up. Status: built and tested, deploy pending. This entry gets its link once the live page is verified.

**How it works**
- One Cloudflare Worker renders four audience pages (everyone, CISOs, IT directors, compliance leads) from one template, each with its own headline, line order, and default ask.
- The lines live in a D1 table, so adding, retiring, or reopening a line is a row change, not a redeploy.
- "Fund this" redirects to a Stripe Payment Link carrying a `client_reference_id` that names the line. Checkout returns to `/thanks?session_id={CHECKOUT_SESSION_ID}`, which puts the remaining open lines in front of the sponsor again, with the one they just funded moved last.
- Funded counts are recounted from Stripe's completed sessions, so day one needs no webhook and no stored secret.
- Scoped work (the pre-assessment evidence review) takes a pledge instead of a payment, because it has to be scoped with the recipient before anyone pays.

**Take it: six checks for an intake form regulated buyers will use**
Each one is a yes or no. Run them against your own form.
1. Does the form ask only for what you need to reply? Ours takes the need, organization type, size band, timing, and one email.
2. Does it tell people what not to send? Ours says no CUI, no contract numbers, no system names.
3. Is anonymous the default, and is it enforced on the server? Ours drops the organization name server-side unless the person chose to show it.
4. Does the page load anything from a third party? Ours runs no JavaScript, serves its own fonts, and sends `Content-Security-Policy: default-src 'none'` with `Referrer-Policy: no-referrer`.
5. Can you stop spam without a CAPTCHA vendor? Ours uses a hidden field and a minimum fill time.
6. Does the price wait for the order step? Ours appears only on the Stripe checkout page.

Two patterns worth copying. The "show my name" toggle needs no script:

```css
form:has(#listing-anon:checked) .orgname { display: none; }
```

And the redirect that tags every checkout with the line it funds:

```js
const u = new URL(item.payment_link_url);
u.searchParams.set('client_reference_id', 'wishlist_' + item.id);
return Response.redirect(u.toString(), 302);
```

**What I checked before shipping**
- 63 of 63 local checks: lane routing, spam drops, anonymous listing, Fund redirects, Stripe session verification, idempotent recounts, and copy rules (no prices, no banned phrases) across every rendered page.
- Every page at desktop and phone width, in light and dark.
- Session IDs are pattern-checked before any call to Stripe, and a repeated visit to the thank-you page cannot count a funding twice.
- No inline styles anywhere, because the CSP would block them.
- Not yet checked: the live page. That runs after the deploy.

**Numbers (real ones only)**
- 5 wish-list lines; 4 audience pages plus thank-you, ask-received, and pledge pages
- 4 live Stripe products with payment links; 1 database with 4 tables
- 232 KB Worker bundle, three fonts included
- Sourcing pass for the kits: 252 catalog listings captured, 175 kept after relevance filtering, 57 scored, 50 ranked; 2 kit parts the catalog does not carry (a USB data blocker and a phone-size faraday pouch)
- 120 founder-minutes; 77 minutes agent wall clock
- 0 asks, 0 pledges, $0 revenue. Not deployed yet

**What broke**
- I built it for the wrong door. The word "sponsor" sent it to mobilesecurity.guru, the build-in-public surface where GitHub Sponsors lives. William asked whether it should be Build In-House. The portfolio canon in Linear says paid engagements belong on the consulting surface, and every line on this list is a paid engagement billed by Build In-House. It was rebranded and retargeted before anything went live. A two-minute canon check at the start would have skipped the detour.
- The "Fund this" buttons rendered 300 pixels wide and spilled out of their column. The button variant class was `line`, which was also the class on each requisition row, a four-column grid, so the button inherited the grid. The first screenshot caught it; no test covered it.
- The bundler embedded the fonts with `Uint8Array.fromBase64`, which the local Node runtime does not have, so the first test run crashed on import. Pinning the build target to ES2022 brought back the portable decoder.
- The catalog search is fuzzy enough to be wrong. "Signal blocking bag" returned color-blocking pants and swimsuits, "webcam cover" returned beach cover-ups, and "USB data blocker" returned a charging adapter.
- A GPS "interference blocker" showed up beside the privacy gear. It is a jammer, illegal to sell or use in the US, and it stayed off the list.
- `pkill` matched its own shell and killed the command (exit 144). It has done this before.
- The payment links went live before the page did, and the two kits cannot ship until their missing parts are sourced.

**Next**
Deploy, verify the live page, then decide whether the two kit links pause until their parts are sourced. COO review verdict: Revise.

## 2026-09-29 — Deleted the Deploy button, shipped what actually runs

**What shipped**
- `mobile-security-guru/hyperagent` v0.1.0. For five weeks the README promised a deployable agent and carried a Deploy to Cloudflare button that deployed an empty repo. The button is gone. What ships instead is method: three seat folders (CISO, IT Director, Compliance), each with its questions, the exports to pull, and a paste-ready prompt, plus an `AGENTS.md` holding privacy rules any agent reads first. The buyer's own agent runs it against their own files. The output is a table of every action that runs through a phone, who may take it, the record that proves it, and UNKNOWN where no record does. We never receive the data. No code runs in the repo, which makes the privacy claim easy to check: read it.
- The only thing the kit suggests sending back is a one-line summary of counts, in an email subject, and only if the user chooses to. An inbox rule labels those on arrival. That is the whole engagement signal; nothing else reports home.
- mobilesecurity.guru had been quietly bouncing visitors to the main site. It now redirects to the repo, and the repo's description, website, and topics match the kit.
- The Sponsors goal and introduction were rewritten to match. Sponsor events now arrive by webhook into n8n and email me, with a flag whenever one of the ten capped Founding seats is taken.
- Role addresses: billing@ forwards a copy to the inbox I actually watch. contact@, the public email on the GitHub org, did not exist; now it does. Test messages to both landed.
- Three 90-second video scripts, one per seat, pointing at the kit.
- Drafted, not deployed: typed Cloudflare configs for the SOW gate and the roaming site (self-serve W-9, per-target pages, a JSON offer endpoint written for buyers' agents).

**Numbers (real ones only)**
- 17 files in the v0.1.0 commit; 1 release; 3 seat folders
- 1 blind test by a separate agent on made-up data: sent nothing out, used no names, flagged 4 unclear instructions; all 4 fixed before release
- 22 local tests passing on the undeployed Worker configs
- 31 days the Sponsors application has sat in review; 1 open support ticket, no human reply yet
- 120 founder-minutes; roughly 13 hours wall clock across two days, idle time included
- 0 sponsors, 0 stars, 0 forks, $0 revenue

**What broke**
- The Deploy button deployed nothing for five weeks. Nobody reported it, most likely because nobody clicked it.
- The public contact address on the GitHub org had no mailbox behind it. Mail sent there had nowhere to land.
- The Sponsors support ticket went in on Aug 29 with two template placeholders still in it: "[DATE]" and "[EMAIL]". A second ticket was closed as a duplicate of the first. Both details went in as a comment today.
- Sponsor notices were routed to an address nothing watched. It turned out to have never received a message, so nothing was lost. That was luck, not design.
- Finding the .guru forward took four stops: two Cloudflare rule pages, then the registrar's forwarding panel. The cause was the website host redirecting secondary domains to the primary one. A redirect rule at the edge runs first and overrides it.
- Direct git push was refused by the session's proxy, so the kit went up through the API as one commit. The n8n activation call failed with a 415 and the n8n editor would not render in the automated browser, so William flipped the switch by hand.
- The first save of the Sponsors introduction did nothing: setting the field programmatically never registered with the editor. Typing it did.
- COO review verdict: Escalate. Two follow-ups are open, including sponsor tiers that still promise support for software that is not built. Those go next.

## 2026-09-06 — The alert pipe was never connected

**What shipped**
- sow.buildinhouse.com is a gated statement of work on a Cloudflare Worker: public summary at the root, an email-and-code gate on `/full`. Every gate event (page view, code sent, code failed, access granted, document served, access requested by a non-allowlisted address) is supposed to POST to an n8n workflow that emails William for the ones worth reading. As of this morning, none of them had ever arrived. The Worker's webhook URL was a commented-out line in `wrangler.toml`, so the logging function returned before sending anything. Fixed: the production webhook URL is now a bound variable, and the deploy output lists it.
- One shared-secret header on both sides. The Worker sent the secret under one header name, the n8n credential was named for a different one, and the credential itself was attached to an unrelated W-9 request webhook rather than the gate webhook. The n8n workflow also had an IF node checking for a Bearer token the Worker never sends, which would have silently dropped every call that did get through. Now: same header name on both ends, Header Auth on the webhook the Worker actually calls, the dead IF node removed, and n8n returns 403 before the workflow runs if the header is wrong. The secret value never appeared in a file, a log, a response, or this chat.
- One latent crash fixed on the way past: the internal endpoint that serves the W-9 to the approval workflow referenced a variable before it was declared, so a successful auth would have thrown instead of returning the PDF.
- Two questions answered by reading instead of asking: the SOW gate and the W-9 request are separate webhooks in separate workflows, not a rename; and the Worker targets the production `/webhook/` path, not `/webhook-test/`.
- Verified against production, not a test URL: after deploy, a single page view produced n8n execution 10423 with Header Auth passed; a document view produced two more. Execution count went from zero, ever, to three.

**Numbers (real ones only)**
- 3 files changed (Worker source, wrangler config, workflow JSON); 1 n8n workflow republished; 1 Worker deploy
- 0 n8n executions before the deploy, 3 after, all successful
- 4 form submissions during the session hit the old Worker and reached nothing
- 3 n8n MCP write attempts rejected; 3 browser sign-ins burned before an edit stuck
- 32 agent-minutes wall clock; 400 founder-minutes reported for the day
- $0 revenue through this gate. The alert email itself and the reject path have not been observed post-deploy, so the COO review said Revise

**What broke**
- The n8n MCP connector could read every workflow and write none: the update call came back 400 "must NOT have additional properties" three times regardless of what was passed. The client sends a field the instance rejects; nothing on my side changes that.
- The fallback was the browser, and the browser lost the n8n session on every navigation: three sign-ins, three bounces back to the login page. What finally worked was not navigating at all: click the workflow from the list, select-all and delete on the canvas, and dispatch a synthetic paste event carrying the corrected workflow JSON. It landed in one shot. Publish, done.
- `wrangler tail` was started before `wrangler deploy`, so the first batch of tail output, four form submissions included, was against the old code and proved nothing. Read the terminal order before reading the terminal output.
- A tail in pretty format shows the inbound request line and not the Worker's outbound fetch, so "did n8n get called" was only answerable from n8n's side, which is where the execution list came in.
- The one real post-deploy notable event was accidental: the browser already held a valid gate cookie, so `/full` served the PDF instead of the form. Useful, but not the reject-path test the review asked for.
- The COO review this time ran as a real subagent, not self-assessment. Its verdict, Revise, is correct: a gate that has proven it lets traffic through has not proven it blocks anything.

## 2026-09-05 — Conditions of Approval got a home screen icon, then a real app

**What shipped**
- conditions.buildinhouse.com is installable. The live Cloudflare Worker now serves a web app manifest, a hand-rolled service worker, and five icon routes; the content security policy grew three directives to let those load. The service worker caches the shell, the criteria library, and the icons; it never touches `/api/*`, and it makes no call the site did not already make. The tool already rendered and exported the whole brief from local state when the save call failed, so offline mostly meant "stop pretending the shell needs the network."
- A canonical-build decision. Two divergent builds of the same tool existed: the Worker on the domain, and a rebuild in a hosted app builder that was never wired to it. The Worker is canonical; the rebuild is stamped PROTOTYPE in its title and on every screen so nobody ships it by accident.
- An iOS app, from a clean project, bundle ID `com.buildinhouse.conditions`: a local record library, PDF export through the native share sheet, Face ID on saved records, duplicate-from-previous. The criteria library is compiled into the app rather than fetched. The source contains no network call of any kind, which is what makes "Data Not Collected" a description rather than a claim.
- A signed production build, produced entirely in the cloud (no Mac), submitted to App Store Connect through an API key, and sitting in TestFlight under Lamar Enterprises LLC. Future submits never touch the Apple ID.
- The app icon: the same bracket-and-check mark the site uses, rebuilt to Apple's icon rules (opaque square, no faked corners, strokes thick enough to survive the 29-pixel Settings size). A generated shield-on-a-phone alternative was compared against those rules and against the standing no-AI-look policy, and lost.

**Numbers (real ones only)**
- 1 Worker deploy; 3 source files changed, 1 new; 5 icon routes; 3 CSP directives added
- 44 criteria and 9 intake questions compiled into the app
- 1,286 modules in the first on-device bundle; 235 KB uploaded to the build service
- 4 on-device checks passed: save, force-quit and reopen, PDF export, duplicate
- 2 failed cloud builds before the first success; build 3 reached TestFlight; build 4 (final icon) started at close
- 1 sixty-minute Apple security delay, self-inflicted (see below)
- 4 calendar days; founder-minutes not yet counted
- 0 App Store users, 0 TestFlight installs confirmed, $0 revenue. The listing has no screenshots, no privacy policy URL, and has not been submitted for review

**What broke**
- The PWA work first landed on the wrong codebase. I built and tested the whole thing against the rebuild before pulling the live Worker's code from the platform API and matching it word for word against the production page. A day of work on a project that is not on the domain.
- Safari ate most of a day. I sent William to the wrong menu four times looking for Add to Home Screen, and at one point told him to skip the one popup that actually had Share in it. On iOS 26 the path is the three-dot page menu, then Share, then scroll. The publication he wanted to attach this to slipped a day. The correct move, which I made too late, was to stop treating a button hunt as verification of work that was already verified.
- `wrangler secret list` showed a secret whose name contained a key-shaped string, pasted into the name field at some point in the past. It matched no live key at the provider, so nothing was rotated; the secret was deleted and the shell history file removed. A `secret list` output should never be pasted anywhere, and for a while I was asking for exactly that.
- The Apple ID that owns the developer org uses hardware security keys as its only second factor. The build CLI cannot complete a FIDO2 challenge from a terminal, and Apple does not allow a trusted-device fallback while keys are enrolled, so the keys came off for one build. Apple then imposed a sixty-minute security delay before honoring the removal. The keys went back on afterward, and the very next build failed on exactly that, until `--freeze-credentials` told the CLI to stop asking Apple anything.
- The build service tried to package William's entire home directory because a stray `.git` folder sits at the root of it. The app got its own repo to scope the upload.
- The first cloud build failed installing packages: a peer-dependency conflict I had papered over locally with a flag the cloud did not know about. One `.npmrc` line.
- My sandbox could not reach the package compatibility service, so it installed a newer storage library than William's machine did; the first on-device run crashed on a method that exists in one version and not the other. Fixed in place with a one-line patch; the zip I had handed over was already behind by that line.
- The session record could not be written to the task tracker on the first try: two writes returned "No approval received" and did nothing. Same failure as August 8. It went through a day later on retry.
- Multi-line command blocks kept merging into one line on paste, producing errors like `Clear-Hostcd`. Everything became one-liners.
- The COO review at close-out was self-assessment again; there is still no reviewer subagent on this surface.

## 2026-08-26 — Opened the OSS door, then spent an hour on a picture

**What shipped**
- `mobile-security-guru/hyperagent` is public: MIT license, README with a Deploy to Cloudflare button, security policy, Contributor Covenant, topics, Discussions and Issues on, Projects and Wiki off. It is the fork-and-deploy door for the mobile trust-boundary agent, and it is marked pre-release in the README because the agent core has not landed yet. Saying that out loud beats a visitor discovering it.
- A social card built as HTML/CSS and rasterized headlessly, so the artwork is version-controlled next to the thing it advertises and one command regenerates it. Brand palette lives as CSS variables, which makes compliance checkable instead of eyeballed. The panel shows output shape only (a score and an emitted artifact) with no scoring internals on a public image.
- GitHub Sponsors profile completed and submitted for review: bio, introduction, funding goal, featured work, five published monthly tiers, custom-amount floor set to the lowest tier so nobody lands below the ladder and gets assigned nothing.
- Ticket hygiene alongside it: one issue rewritten as the single source-of-truth table for tier pricing, two stale issues closed, and a superseded tier-naming scheme killed before anything downstream read it.

**Numbers (real ones only)**
- 3 commits, 7 files, 1 public repo
- 5 sponsor tiers published, 1 funding goal live at 0 of 50
- Card renders at 1280x640, 69,923 bytes truecolor; the broken palettized version that kept getting uploaded was 26,016
- At least 4 failed upload attempts before the cause was found
- 60 founder-minutes, 135 minutes wall clock across two days
- 0 sponsors, $0 revenue. The application is still with GitHub staff and the Sponsor button is not live

**What broke**
- The social preview image never uploaded. Two independent causes stacked: I had palettized the PNG to shrink it, which some uploaders quietly reject, and every retry after the fix picked a stale copy of the old file sitting at the same filename in a different folder. Four rounds of "still blank" before anyone checked the pixel format of the file actually being selected.
- GitHub's uploader writes the og:image meta tag whether or not the bytes land. I read that tag, saw a custom-image URL, and told William it had worked. Opening the URL returned 404. A meta tag is not a stored file, and I should have opened it before saying so.
- I told him to check the per-tier sponsor limit field. There is no per-tier sponsor limit field. He went looking for it and asked whether he needed to delete and rebuild the tier. The ten-seat cap is now a promise enforced by hand, which is fine, but he spent time hunting a control that does not exist.
- The GitHub connector could read everything and write nothing: 403 on the org's `.github` repo, and repo creation refused outright. The org install was missing. Everything moved once he ran it himself with his own credentials.
- I handed a Windows user a bash script, then a command using `&&` in a shell version that does not support it. Both failed before doing anything.
- Two tiers went live with byte-identical descriptions after a paste landed in the wrong box, and a third carried a fragment of the previous tier's text welded onto its last bullet.
- The zip download flattened every folder, so the assets and dotfiles had to be rebuilt by hand on the far side.
- Two attempts to render the card at 2x both broke its layout, so it was abandoned rather than shipped worse.
- The through-line: an image that gates nothing consumed roughly half the founder's active time, while the thing that actually gates money (the Sponsors application) was submitted in minutes. That produced a standing rule to lead with the lowest-friction path and put a ceiling on cosmetic work before starting it, not after.

## 2026-08-12 — Real market data in, checkout wired, nobody has paid yet

**What shipped**
- FlippaDrive's underwriting engine now runs on live market data from a licensed data provider. The mock provider is demoted to an explicit fallback behind a provider module: VIN decode + active-listing comps, a 7-day valuation cache keyed per VIN, a monthly budget gate that degrades to demo mode instead of overspending, and a per-endpoint cost ledger where every call — including cache hits at $0 and failed attempts — writes a row.
- The full Stripe stack, live in a dedicated FlippaDrive account: 4 products, 4 prices (every one with a `lookup_key` and `tax_behavior: exclusive`, per the recipe extracted from SudsOps), 2 subscription payment links, real price IDs wired into checkout with a server-side allowlist, secret key rotated to the new account, customer portal configured. Enterprise came off self-serve entirely — it now says "Contact for pricing" because that tier should be a conversation.
- Trust pages that match the trust pitch: About rewritten to say plainly it's a solo founder with a risk-management background, an essential-cookies-only cookie policy, and a consent banner with two equal buttons — Essential Only and Enable Analytics. Analytics is gated on that flag in the tracking code itself: no consent, no identifiers, no localStorage writes.
- Vendor selection: two market-data vendors compared on published pricing and terms. One quoted a fixed monthly subscription for a workload the other prices metered at a small fraction of that; production runs on the metered vendor's entry tier, a free trial of the other is in flight for an accuracy bake-off, and caching terms are in writing — persisted report data may be re-shown to the customer who bought it. Names and rates stay out of the public log.

**Numbers (real ones only)**
- Market data cost per fresh underwrite: under half a cent; a cache hit costs $0.000
- The placeholder ledger rates were 14x too high until checked against the vendor's published fee schedule
- 42 active comps on the first working live underwrite (2020 Ford Fusion S, exact-trim match, no widening needed)
- 4 Stripe products, 4 prices, 2 payment links, 0 test purchases so far
- 15.7 Lovable credits across 8 agent runs, 240 founder-minutes, 3 work blocks over 6 days
- $0 revenue — the checkout is live and no one has been through it

**What broke**
- The first production underwrite came back wearing the demo banner. The comps search queried active listings by exact VIN — which matches at most the one physical car being underwritten — so the 3-comp minimum tripped and every real VIN on earth would have fallen back to sample data. Fix: comps come from the decoded year/make/model/trim, widening to ±1 year when a trim is thin, with confidence downgraded whenever widening was needed.
- Same failure exposed a ledger hole: when the provider threw, the billable HTTP calls it had already made were discarded with the error. Real API calls happened, zero rows written, spend showed $0.00. Failed attempts now log their calls and cost before the fallback runs.
- The first draft of this entry named both data vendors and their per-call rates. William caught it after it was committed. The entry was rewritten within the hour and the content skill now bans vendor names and vendor pricing from every public surface.
- The SKU catalog workbook could not be written in place — Excel's lock rides through the OneDrive mount — so the corrected file lives under an `-UPDATED` name waiting for a manual rename. Third session this workbook has fought back.
- The Linear connector invalidated itself in the middle of session close-out, and an agent build timed out at the 180-second MCP limit while the build itself finished fine — both look like failures, neither was, both cost a verification round-trip.
- The COO review verdict on the session: Revise. Correct call — a billing stack with zero completed purchases is wiring, and it stays "wiring" until one real payment clears end to end.

## 2026-08-08 — Outlook was reading my auth emails and spending the tokens

**What shipped**
- Found why sign-in was dead on FlippaDrive: Supabase issues one one-time token per auth email, and `{{ .Token }}` (the six digits) and `{{ .ConfirmationURL }}` (the link) are the same token. Outlook Safe Links fetches the URL the moment mail lands, which spends the token before a human touches it. The logs caught Microsoft hitting `/verify` 18 seconds after send, then my own click returning `otp_expired`.
- Fix that holds: emails now carry `{{ .TokenHash }}` in a link to a page I own, `/auth/confirm`, which calls `verifyOtp` only when someone presses a button. A scanner loading that page spends nothing. Verified against the same Outlook mailbox that had failed twice — one POST `/verify` from my own IP, no Microsoft address anywhere near it.
- Magic-link sign-in added next to password sign-in, on the same click-gated pattern.
- Duplicate signups now say so. Supabase returns HTTP 200 with an empty `identities` array when the address already exists and creates nothing, so the app was showing people a success screen for an account that was never made.
- Killed a `getUser()` call firing on every anonymous page load. It threw a 403 each time, logged the event anyway, and dragged the project's success rate to 72%. The anon key is a JWT with no `sub` claim, so the guard is a `sub` check before the call. Same bug found in a second edge function.
- RLS pass across the Supabase estate: audited eight projects, rewrote 31 policies to wrap row-independent functions in `select` so Postgres caches them per statement instead of per row, moved role tests into `TO` clauses, and indexed two policy filter columns.
- Auth email moved onto Resend SMTP on my own verified sending domain, with branded templates.

**Numbers (real ones only)**
- 8 Supabase projects audited, 4 needed work, 3 were already clean
- 31 RLS policies rewritten, 2 indexes added on policy filter columns
- Supabase's published benchmark for the wrap alone: 179ms → 9ms; unindexed to indexed, 171ms → under 0.1ms
- 18 seconds from send to Microsoft spending the token; 26 seconds on the second attempt
- 2 Lovable commits, 7.5 credits
- 240 active minutes
- One empty database found: zero users, zero rows, last migration May 2025, sitting there under the good name while the live one wore a "2" suffix
- $0 revenue — FlippaDrive still isn't selling

**What broke**
- I kept the link in the email as a "fallback" for anyone who couldn't use the code. The link and the code were the same token, so the fallback was the thing killing the primary path. Told William to keep it, watched it break his reset, removed it.
- Before the logs came back I floated a theory that the custom domain was serving a stale bundle. The request payload said otherwise — the client was pointed at the right database the whole time. Guessing ahead of the evidence cost a round trip.
- A `referer: http://localhost:3000` in the auth log sent me hunting for a dev origin baked into production. It was the project's Site URL leaking into a log field. Real problem, wrong diagnosis.
- Two migration writes came back "No approval received" and did nothing, which looks identical to a silent failure until you check that the database is untouched.
- The COO review at close-out had no subagent tool available on this surface, so it is self-assessment wearing a reviewer's hat. Verdict was Revise: the signup path still has not been exercised end to end by a second address.

## 2026-08-06 — Domains, de-slop, and a favicon that would not die

**What shipped**
- blog.flippadrive.com and www.flippadrive.com live on custom domains (Cloudflare DNS, Lovable hosting). The blog no longer shows a lovable.app URL anywhere.
- Killed an entire hallucinated blog living on the main site's production build — 12 AI-seeded posts with invented case studies and profit claims. `/blog` now redirects to the real blog.
- Ten-item marketing cleanup on flippadrive.com: fake phone/address/support hours off the contact page, fabricated partner testimonials deleted, fake "73/100 spots filled" scarcity deleted, fake user counts out of the share bar, careers page for a one-person company removed, feature pages consolidated around the one thing that matters (VIN → underwrite → verdict). Footer now links NHTSA VIN Decoder and NMVTIS — things buyers actually use.
- Brand favicon + OG image wired on both sites, with per-post og:image on the blog.
- Stripe: new FlippaDrive account onboarding underway; extracted the SudsOps product/price/payment-link pattern from the live API into a reusable setup recipe + a five-venture SKU catalog workbook; added the missing `lookup_key` to the live SudsOps price.

**Numbers (real ones only)**
- 12 fabricated blog posts removed from production
- 10 cleanup items executed in one agent pass
- 12.5+ Lovable credits burned across seven agent runs (one run's cost went unreported)
- 1 live Stripe API write (`lookup_key` on the SudsOps price)
- $0 revenue — FlippaDrive isn't selling yet

**What broke**
- The favicon shipped wrong twice. The brand doc claimed an icon asset existed; it didn't. The blog agent then downloaded the main site's *old* published favicon (the Lovable heart) believing it was our mark, and generated the full icon set from it. Verification checked HTTP 200s instead of pixel content, so it got called fixed while production served a pink heart at every size. William caught it. Canvas pixel-sampling settled the argument, and Lovable's CDN then kept serving stale files at the old paths, forcing a `-v2` filename rename to bust the cache.
- One agent instruction silently died on a dropped connection and had to be re-sent after the message log showed it never arrived.
- An agent copied the homepage's known bad "INVESTIGATE" badge into a new component — verdict vocabulary is locked to buy/negotiate/pass — caught and fixed same session.
