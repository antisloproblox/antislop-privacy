AntiSlop Privacy Policy

Last updated: 20 December 2026

AntiSlop is a browser extension that scores repetitive Roblox game-listing patterns and lets users hide, dim, or mark game cards. The score is a heuristic and does not prove that a game was made with AI.

## Information AntiSlop processes

When you view a page on `www.roblox.com`, AntiSlop reads game-card titles and Roblox Place IDs in the page's game listings so it can score and filter those cards. To calculate additional signals, it sends the Place ID (and, after Roblox resolves it, the associated Universe ID) directly to Roblox's public APIs at `apis.roblox.com` and `games.roblox.com`. These requests retrieve public game metadata, vote counts, and game-pass names. Requests omit Roblox cookies and AntiSlop does not read your Roblox credentials.

AntiSlop does not fetch or analyze thumbnails. It does not bundle an external game database.

AntiSlop saves its settings, compact public game metadata and scores, and your per-game Hide/Not slop choices in browser extension storage. Settings use the browser's sync storage and may be synchronized by your browser provider when browser sync is enabled. The last detected Roblox theme is stored locally so the extension popup can match the page. Game metadata and scores use local extension storage; each disposable scan cache is capped at 1,500 games. The popup's **Clear scan cache** control clears game metadata and scores; per-game choices can be removed from **Manage hidden games**. Removing AntiSlop also removes its extension storage.

## Sharing and services

AntiSlop does not operate an account system, analytics service, or AntiSlop backend. It does not send data to the extension developer. Roblox receives the public game identifiers needed for metadata requests; Roblox may process the requests and ordinary connection information under its own policies. AntiSlop does not send game-card data to an AI or image-analysis provider.

## Changes and contact

This policy will be updated if AntiSlop's data practices change. For support, contact **antisloprobloxsupport@gmail.com**.

AntiSlop is an independent project and is not affiliated with Roblox Corporation.
