# Slice Release Notes

## v1.1.6

A maintenance release. No new features — this one is about speed, reliability, and a
handful of fixes to things that were quietly misbehaving.

**Smoother playback and scrolling**
Slice was rewriting its entire article database to disk roughly once a second while a
podcast played, and again every time an article scrolled past. Saving is now split up so
those moments write a few hundred bytes instead of several megabytes. Article lists also
stopped redrawing four times a second during playback — that used to happen in every feed,
including ones with no podcasts at all.

**Your place in an episode is kept more reliably**
Playback position, played marks, and saved articles are now written separately from the
bulk article store, so they reach disk quickly even if the app is force-quit or suspended
mid-episode.

**Discover no longer crashes**
The feed directory could crash on load depending on which characters appeared on the source
page. Some categories were also silently truncated, so feeds went missing from the list.

**Some legitimate feeds could not be added**
The check that stops feed auto-discovery from reaching private network addresses was
rejecting real sites whose domain began with "fc" or "fd" — fda.gov among them — while
missing several ways of writing a local address. If a feed refused to be added before,
try it again.

**Show notes read properly**
Podcast show notes displayed raw HTML codes such as `&amp;` and `&#8217;` instead of the
characters they stand for. Notes containing comparisons like "5 < 10" could also lose text.
Both are fixed, and article summaries now go through the same handling.

**Under the hood**
Article storage moved out of preferences into its own files, with a one-time migration on
first launch — nothing to do, and nothing should look different.


## v1.01.2

**Podcast Chapters**
Episodes now display a chapter list when available. Tap a chapter to jump directly to that moment. Supports both Podlove Simple Chapters and Podcasting 2.0 JSON chapter files.

**Skip Intro & Skip Outro**
Set per-podcast intro and outro skip times in Feed Settings. Slice automatically jumps past intros on first play and skips the outro when the end window begins. Default values can be set globally in Settings and applied to all feeds.

**Offline Listening & Reading**
Download episodes and articles for offline access. Toggle per-feed in Feed Settings, or use the new global setting to enable it for all feeds at once.

**Smarter Feed Discovery After Adding**
After subscribing to a feed, Slice now shows a "You Might Also Like" screen with similar feeds you can add in one tap — matched by category and podcast vs. article type.

**Continuous Playback**
A new setting keeps episodes playing automatically when one ends, pulling from your Unplayed queue so your listening never stops.

**Manual Feed Ordering**
Drag feeds into any order in the feed list. Once you reorder manually, Slice remembers your arrangement across sessions.

**Podcast Cover Art on Lock Screen & Now Playing**
The lock screen and Control Center now show episode or podcast artwork. Episode-specific art is used when available, with the feed's cover image as a fallback.

**Podcast Chapter Art on `<itunes:image>`**
The RSS parser now correctly reads `<itunes:image href="...">` — the standard tag used by most podcast platforms — at both the feed level (cover art) and episode level (episode art). Previously this artwork was silently dropped.

**App Icon Badge**
A new option in Settings shows an unread count badge on the Slice app icon, alongside the existing notification badge setting.

**Playback Position Saved More Reliably**
Seek positions are now flushed immediately when you scrub, skip, or stop — not just on the next periodic write. You'll always resume exactly where you left off, even if the app is force-quit mid-episode.
