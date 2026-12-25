# Kernal Mines Sweeper 🍿


**v1.2.5:** 📧 Support & Suggest forms also send a backup copy to the PopMash backup folder.
**v1.2.4:** 🔊 **Narrator learns How to Play + Rules** — tapping Narrate on the welcome now speaks How to Play, Rules and Good to Know in full (not just the slide on screen); flipping slides no longer stops it, a stuck/silent utterance is skipped after ~8s so narration keeps going, and poor network voices fall back to the device default voice.

**v1.2.3:** 🩹 **Freeze fix** — the 🔊 Sound toggle repainted its label on every page change, which retriggered itself forever and could freeze the game blank on open. It now only touches the page when the label actually changes.

**v1.2.2:** 🔊 Narrate fixed on phones (Android Chrome was cancelling the speech before it started) + 🔊 Sound: ON/OFF master switch on the main window — music and effects at a comfortable volume, remembered; Narrate still speaks when tapped.
**v1.2.0:** ❤️ Donate button at the bottom — popmashgames@gmail.com, with a thank-you message: it helps keep these games free and supports local families in the developer's area.
**v1.1.9:** 💬 Support & Feedback + 💡 Suggest a Game popups fixed — real buttons (not mail links), direct tap handling, centred form that always shows; Send auto-emails popmashgames@gmail.com with thank-you.
**v1.1.7:** 💬 Support & Feedback + 💡 Suggest a Game popups with fill-out fields; Send automatically emails popmashgames@gmail.com and shows a thank-you message (email/copy fallback if auto-send fails).

Popcorn Minesweeper — pop every safe kernel, flag the burnt ones.

Hosting: GitHub repo `gregorykarras7-sudo/kernal-mines-sweeper` + Cloudflare Pages project `kernalminessweeper` (branch `main`, no build command, output `/`).

**Play:** https://kernalminessweeper.pages.dev/

## Features
- Beginner 9×9/10, Intermediate 16×16/40, Expert 30×16/99 — first pop always safe and opens an area
- 📅 Daily board (same Intermediate board for everyone, streak + shareable result)
- Flagging three ways: long-press, right-click, or Flag-mode toggle; chord by tapping an open number
- Timer, burnt-kernel counter, best times per difficulty, played/won stats
- Board survives a refresh mid-game; installable PWA, works offline after first load, auto-updates
- 🏆 Community Leaderboard: opt in with a username only (no email, no account); wins/points by difficulty
- 🚪 Exit to Main Menu button under the board returns home; the board stays resumable

Version: v1.2.2

Single-file app (`index.html`), no build step. A PopMash game.

**v1.2.1:** 🔊 Narrate button in How to Play / Rules (and the welcome slides) — tap to hear the rules read aloud, tap again to stop.

**v1.2.6:** 🏆 After you win, the game asks if you want to save your score to the leaderboard — tap Yes, fill in your username (prefilled if you've saved before), and your score shows up on the board. No thanks = nothing is published.
