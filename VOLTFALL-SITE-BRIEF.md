# Voltfall on tenacitydigitalmedia.com: brief for the website

Voltfall is the second game published by Tenacity Digital Media LLC. Today the website does not mention it at all.
This brief lists what to add. The words below are final: use them as written, and add no facts of your own.

The pictures for the site are in this same folder.

## 1. What to change

| Where | Change |
|---|---|
| `/games/voltfall/` | New page for the game (words in section 2) |
| `/games/voltfall/privacy/` | New page: the privacy policy of the game (words in section 3) |
| `/games/` | Add Voltfall to the list, after Arrow Paradise and before Neon Runner, with a "See the game" button |
| `/` (home) | Add a Voltfall block below Arrow Paradise: banner picture, one line, "See the game" button |
| `/privacy/` | It says the games have their own privacy policies. Add the links: Voltfall's, and Arrow Paradise's if that page exists |
| `/about/` | It names Arrow Paradise as the first release. Add one sentence: Voltfall, a neon action game, is the second |
| `/terms/` | Only if the page names the games one by one: add Voltfall |
| `sitemap.xml` | Add the two new pages |
| Link preview | Title, description and share picture for both new pages (section 4) |

Do not add: a store button, a download link, screenshots, a trailer, reviews, ratings, download numbers, awards or a
release date. They come at launch (section 6).

## 2. The game page, `/games/voltfall/`

Build it from the same parts and in the same order as the Arrow Paradise page, so both game pages look like one
family.

**Title:** Voltfall

**Line under the title:** A neon action game for Android. Coming soon to Google Play.

**Top picture:** `voltfall-cover.jpg` on wide screens, `voltfall-cover-portrait.jpg` on phones.

**Opening words:**

> The machine that ran Neon City has turned on it. Pick a hero, cut through the swarm, and take the city back one
> district at a time.

**Section "How a run goes"** (three steps, like the three steps on the Arrow Paradise page):

1. **Move and strike.** One thumb moves your hero, the other attacks. Tap in time to chain five strikes.
2. **Build your weapons.** Every level-up offers new weapons and upgrades. The right pairs evolve into something
   stronger.
3. **Beat the boss.** Every district ends with a boss. Win, and the next district opens.

Picture for this section: `voltfall-action.jpg`.

**Section "What is in the game"** (a list, like the Arrow Paradise list):

- **Six worlds.** Night Market, Skyline, Data Core, Flooded Metro, Scrapyard and Orbital Lift, each with its own
  enemies and bosses.
- **Five heroes.** The Courier, the Mechanic, the Hacker, Anu the Gunslinger and Mary the Lancer, each with their
  own attacks, skill and ultimate.
- **24 weapons.** Mix them in a run and evolve them.
- **Your way to play.** Portrait or landscape, with graphics settings for older phones.
- **Offline.** No connection and no account needed.
- **At launch:** free, with no ads and no purchases.

**Section "Need help?"** Same wording and button as on the Arrow Paradise page (describe what happened and the phone
model; "Contact us").

**Small print at the bottom of the page:** a link "Voltfall privacy policy" to `/games/voltfall/privacy/`.

These numbers are the launch plan. They are checked again against the release build when the store button is added.

## 3. The privacy policy, `/games/voltfall/privacy/`

This address is also opened from inside the game (Settings, Privacy policy) and is entered in Google Play, so it
must stay at exactly this address and load without scripts.

These words were checked against the game on 25 December 2026: its Android export asks for one permission,
vibration, and does not ask for the internet. Use the words as written and put the real date in "Last updated".

> # Voltfall privacy policy
>
> Last updated: (date of publishing)
>
> Voltfall is a game for Android published by Tenacity Digital Media LLC, Pennsylvania, USA. This page covers the
> game. The website has its own policy at tenacitydigitalmedia.com/privacy/.
>
> ## The short version
>
> Voltfall does not collect, send or share any personal information.
>
> ## What the game does not do
>
> - It has no accounts and no sign-in.
> - It shows no ads and does not use your advertising ID.
> - It has no purchases.
> - It contains no analytics or tracking tools.
> - It does not connect to the internet.
>
> ## What is kept on your phone
>
> Your progress, unlocks and settings are saved in the game's own storage on your phone. They never leave your
> phone, and we cannot see them. Uninstalling the game or clearing its data deletes them, and we cannot bring them
> back.
>
> ## Permissions
>
> The game asks for one permission: vibration, for the short buzz you feel during fights. It asks for nothing
> else. It has no permission to use the internet, your location, your contacts, your camera, your microphone or
> your files.
>
> ## Links in the game
>
> Settings has links to this page and to our support page. They open in your browser, where the website's own
> policy applies.
>
> ## Google Play
>
> If you install the game from Google Play, Google handles the download and updates and may collect information
> such as installs and crash reports under Google's own privacy policy. We see only combined figures that do not
> identify anyone.
>
> ## Children
>
> Voltfall is an action game with cartoon fighting. It is not directed at children under 13. Because the game
> collects nothing, it holds no information about any child.
>
> ## Changes
>
> If a later version changes anything on this page, we will update the page and its date before that version is
> released.
>
> ## Contact
>
> Tenacity Digital Media LLC, info@tenacitydigitalmedia.com

## 4. Pictures and link previews

| File | Size | Use |
|---|---|---|
| `voltfall-cover.jpg` | 1920 x 1072 | Top of the game page on wide screens |
| `voltfall-cover-portrait.jpg` | 1080 x 1935 | Top of the game page on phones |
| `voltfall-action.jpg` | 1920 x 1072 | "How a run goes" |
| `voltfall-banner.jpg` | 1920 x 815 | The Voltfall block on the home page and on `/games/` (heroes on the right, room for words on the left) |
| `voltfall-share.jpg` | 1200 x 630 | Link preview picture for both new pages |
| `voltfall-icon.png` | 512 x 512 | Small icon beside the name, where the design uses one |

Give every picture alt text that says what it shows (for example "The five heroes of Voltfall on a rooftop in
Neon City"). Serve them the way the site already serves the Arrow Paradise pictures (same sizes, formats and lazy
loading). Use only these pictures for Voltfall: make and download no others.

Link preview: title "Voltfall: a neon action game for Android"; description "Pick a hero, cut through the swarm
and take Neon City back. Coming soon to Google Play. Free, no ads."; picture `voltfall-share.jpg`. For the privacy
page: title "Voltfall privacy policy", the same picture.

## 5. Rules

- Match the look of the site as it is now. No new libraries and no redesign of other pages.
- Do not change the Arrow Paradise page, the contact form, the Neon Runner game or the Google verification file
  (`google5215cbdd39dff9f0.html`).
- The pages must read well on a phone first.
- "Google Play" is written the way the site already writes it, with the trademark note in the footer kept.
- Name no real people anywhere: the publisher is Tenacity Digital Media LLC. (Anu and Mary are characters.)

## 6. Later, at launch (not now)

When the game is live on Google Play: change "Coming soon to Google Play" to a "Get it on Google Play" button with
the store link, add eight screenshots and the trailer, and check the numbers in section 2 against the released
build.
