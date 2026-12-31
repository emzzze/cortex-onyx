# Engineering log, CortexOnyx

## 19 November 2026, the night the site went live

### What I set out to do

Put the CortexOnyx landing page on the public internet, on my own server, the safe way. The page had to run in its own container. A container is a sealed box that holds one program and nothing else, so if anything ever goes wrong inside it, the rest of my server does not feel it.

### What got built

The page sits in an NGINX container. NGINX is the program that serves web pages. This one is locked down hard:

- It runs as a regular user, not as the boss of the machine.
- Its files cannot be changed while it runs. Read only.
- It has no special powers on the server. All of them were removed on purpose.
- It opens no door to the internet. It only talks to my front NGINX, the one that already serves Logique Onyx, across a private network inside the server.
- It answers to a health check every few seconds. A health check is the container asking itself, are you still okay, and reporting the answer.

In front of it, my existing NGINX got exactly one new file, cortexonyx.conf. It says: traffic for cortexonyx.com comes to me, and I hand it to the CortexOnyx container. My Logique Onyx configuration was not edited. Not one line.

The certificate, the file that makes the padlock in the browser real, was created by me in Cloudflare and saved by me directly on the server. The private key, the secret half of that certificate, never went through a chat, an email, or another person. It exists in two places: Cloudflare and my server.

### What broke, and what I did

**The unzip program was not on the server.** The package arrived as a zip file and the usual tool to open it was missing. I did not install anything for one file. Python, which was already there, opens zip files. Done.

**The NGINX version I pinned did not exist yet.** I had written the container to use NGINX 1.31.9, the newest fixed version, because this same week a set of NGINX flaws was in the news. When I tried to download that exact build of the unprivileged image, Docker Hub said not found. Same answer for the fixed stable build. So I checked Docker Hub directly and found the newest build that actually exists for this image family: 1.31.7. I used that one, and I verified its fingerprint, the long code called a digest, matched what Docker Hub published. It did.

Why this is safe, in plain words: the flaws in the news only work when certain features are switched on. HTTP/2, HTTP/3, a resolver trick, a mail block. My container uses none of them. It serves one static page over a private network. The front NGINX, the one the public actually touches, gets its own update on 30 November, already booked on my calendar. When the 1.31.9 build of this container image gets published, I bump the container in minutes.

### What proved it works

- The container reported healthy, and its health address answered ok.
- Through the front door, on the server itself, cortexonyx.com answered 200, which means page served, no error, with the new certificate.
- The headline of the page came back through that same door once the text was decompressed. The page travels compressed to save bandwidth, and my first check forgot to decompress, so it looked empty. The page was whole. The check was wrong.
- Logique Onyx answered 200 right after, untouched.
- Then DNS was changed in Cloudflare. DNS is the phone book of the internet; this is the moment cortexonyx.com started pointing at my server.
- Last proof: the page was loaded from the public internet, from outside my server entirely. French first, the team of agents, the trust section, Portes ouvertes, all of it. The www address answers too.

**The brain did not arrive with the page.** The page went live and the text was all there, but the animated brain was missing. Reason: the page builder had packed the brain's engine, a library called Three.js, inside the page as a blob of encoded text. Browsers refuse to run a script delivered as a blob, and the security policy on my own container refuses it too. In the preview it worked because there the engine is served as a real file. The fix: I pulled the engine out of the blob, saved it as a real file beside the page, and changed the container recipe to copy the whole folder instead of one file. One rebuild later, the engine was served through the front door, and a public check with screenshots seconds apart showed the brain alive and moving. One honest note: on a first load the brain takes a moment to assemble. The glow shows first, then the dots gather.

**The head of the page got completed the same night.** I scanned the head of logiqueonyx.com, which carries good metadata (the invisible tags that tell Google and the sharing previews what a page is), and gave the new page the same treatment: the canonical address, a robots line, my author credit, keywords, a theme colour matched to the page, the full sharing tag set, and structured data naming the business and its parent. A share image drawn from scratch was rejected; the shipped one is a real screenshot of the live hero, framed to the standard share size. A small favicon was drawn to match the brain. One more rebuild of the same container, then a public check confirmed the head, the image, the icon, and the security headers all answering.

### What is still open

- Bump the container to NGINX 1.31.9 when that build is published.
- Front NGINX update, 30 November, already scheduled.
- This log and the container package are committed to the cortex-onyx repo, so the work is in version control, with receipts.

### The one line version

On 19 November 2026 I put CortexOnyx on the internet myself, in a sealed and locked container, on my own server, and I checked every step with my own eyes before the public got it.

## 2026-12-31

Form gateway hardened. Tests passed.
