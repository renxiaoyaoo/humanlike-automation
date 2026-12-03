# Interaction

Read this file only when SKILL.md points here. Humanlike operation is the default. Ranges here are reference ranges, not a safety guarantee. They do not prove a platform will not identify automation, and they were not independently verified as a universal standard.

## Browser and App differences

- Browser: reach pages through site search, menus, filters, pagination and links. Go back through the site logo or breadcrumb. Close a tab an item opened with its Close button.

- App: use native click, swipe, back, tab switching and system navigation. Confirm the foreground app, page and signed-in account before operating. After a switch, a refresh or an unexpected exit, re-check the task state before continuing.

- App permissions: never grant contacts, location, photos, microphone or other system permissions without the user's authorization. Never pass a system payment, identity verification or sensitive permission window for the user.

- App hidden access: never use an unauthorized debug interface, deep link or hidden function.

## Wait budgets

- Ordinary element: wait for at most 8 seconds for it to appear. Move on or report the miss when it does not appear.

- Long task: a slow network, a file upload, an export or another long task waits on its progress signal, not on the 8 second budget. Never wait without a limit: stop and report when the user-authorized time limit passes, or when progress stalls with no signal.

- Major actions: keep the gap at 1 to 4 seconds. Use a 5 to 15 second pause at most once or twice per session, and only before a decision a person would pause for.

- Page load: wait for load before the next step. Do a whole visit in one pass when the tool allows it, without returning to the model between steps.

## Quantitative ranges

- Typing: inter-key gaps are heavy-tailed, not uniform. Most gaps cluster near 60 to 110 milliseconds for common letter pairs, with a long tail of pauses. Pause longer before capitals and after punctuation.

- Pointer: move along a quadratic Bezier curve, 400 to 900 milliseconds per move, varying each time. Start slow, accelerate, then decelerate near the target. Overshoot a little on longer moves, then correct back. Land a few pixels off the element center.

- Scroll: scroll in bursts. Scan fast, read slow, pause, and sometimes scroll back a little to reread. Vary the distance per burst, and do not always reach the bottom.

- Dwell: scale dwell to content length, and stop when the answer is found. A 40 word notice needs about 1 to 2 seconds. A 2000 word article needs about 20 to 60 seconds only when the task needs the whole article.

- Uniform random is a signal. A uniform draw between fixed bounds has a rectangular shape no human histogram has. A Gaussian draw with matched mean is also a signal, because it has no tail.

- Tool support: use the tool's native humanlike spacing when it cannot do a Bezier path or per-character typing. Do not force a technique the tool does not support.

## Session shape and time

- Session shape is SHOULD, not MUST. Go back to compare two items or read reviews. Never add extra browsing only to make the shape look curved.

- Daytime, batch variation and rest days apply only to background or batch work, not to a task the user just gave. Use the user's local waking hours for cross-timezone work.

- No fixed daily target. Never exceed a platform limit or a cap the user authorized.

## Exception handling

- Loading with a progress signal: wait, and check the signal again. Do not count it as no progress.

- A failed operation: report what failed and what was done. Do not retry blind.

- A platform interception: stop at once, on the first occurrence. Record where it triggered, what kind it was, and how far the task had progressed. Do not trigger it again.

## Platform notes

- Playwright and Puppeteer: type with a per-character delay instead of filling a field at once. Move the pointer through intermediate points on a Bezier curve. Keep viewport, locale, timezone and user agent consistent in one browser context, and reuse cookie storage across runs.

- Computer use: drive the user's everyday browser window, with the user's sign-in already in it. Find a control by its role and name in the accessibility tree. Fill a search box with the platform's set value operation, then click the site's search button.

- Linger: use the humanlike-browse route for a signed-in site, and the plain page route for a public page.

- Muse: prefer a connector or an API first. Use the browser only when no direct route exists or a page login session is genuinely required, and say why before using it.

## Checklists

- Before starting: the task needs a signed-in browser or app, or a public read would do. The account on the page is the account the user meant. The input the task needs is present. The batch size, start time and rest plan vary from the last run for batch work.

- During a session: each page is reached through the site's own controls. Delays vary by context, with an occasional long pause. Scrolling mixes fast scans and slow reads. Only the needed text is read. A write is confirmed by the user, matches exactly one item, and is checked after sending.

- After a block: the page, the kind of block and the time are recorded. The task ends. The user is told what the page asked for and what was done.
