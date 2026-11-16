Everything a user can do in BingBang V0.1. BingBang is a single page app.

Legend: ✅ done · 🚧 in progress · 📋 planned

## Search games

| Status | Rule |
|---|---|
| ✅ | Search a game by its name in the external catalogs (IGDB, RAWG) |
| ✅ | Use the app (search, lists) without creating an account |

## GamesLists

| Status | Rule |
|---|---|
| ✅ | Create as many gamesLists as wanted |
| 🚧 | A gamesList needs **at least a name or games** (today an empty list without a name is still accepted, and gets a default name) |
| ✅ | The home page shows all the gamesLists of the user, with the **first 3 games** of each one |
| ✅ | Click on a gamesList to update it: rename it, add games, remove games |
| ✅ | Delete a gamesList |
| ✅ | A user only sees and modifies **their own** gamesLists |

## Commentaries

| Status | Rule |
|---|---|
| 📋 | Add a commentary on each game of a gamesList |
| 📋 | The commentary is **kept even if the game is removed** from the list: if the game is added again, the commentary is visible again |
| 📋 | Delete a commentary by deleting it explicitly |
| 📋 | The same game in several gamesLists has a **different commentary in each list** |
| 📋 | Transfer a commentary to another gamesList (see open questions in [Decisions](v2-Decisions)) |

## GamesWallet

| Status | Rule |
|---|---|
| 📋 | gamesWallet = all the gamesLists of a user + a **personal background** |
| 📋 | Choose the background of the home page |

## Account

| Status | Rule |
|---|---|
| ✅ | Without an account, a visitor automatically gets a **guest account**: they find their gamesWallet again even after closing the tab or the browser (on the same browser) |
| ✅ | Create an account (username, email, password) and log in, to find the gamesWallet **on every device** |
| ✅ | A guest who creates an account **keeps all their gamesLists** |
| 📋 | A guest who logs in to an existing account keeps their gamesLists too |
| ✅ | Log out |

## Sharing

| Status | Rule |
|---|---|
| 📋 | Share the whole gamesWallet with a link: visitors see all the gamesLists |
| 📋 | Share a single gamesList with a link: visitors see the home page with this list only |
| 📋 | Select several gamesLists and share them in a single link |
| 📋 | People who open a share link can **only read**: no modification is possible |
| 📋 | Revoke a share link |
