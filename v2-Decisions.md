## Decisions made

### Every visitor gets a guest account
A visitor without an account automatically becomes a **guest**: a real account in the database, with a generated email (`guest-<random id>@bingbang.invalid`) and a token that lasts 3 years, stored in the browser.

**Why**: the app must be fully usable without signing up, and the user must find their gamesLists again after closing the browser. With a real account, the gamesLists work exactly the same for guests and registered users. `.invalid` is a domain reserved by the internet standards: no email can ever be sent to it.

### A guest who signs up is transformed, not copied
When a guest creates an account, the **same account** gets the new email, password and username, and stops being a guest.

**Why**: nothing to transfer, no orphan guest account left in the database.

### A list of another user does not exist
Trying to read, modify or delete a gamesList of another user answers **404 Not Found**, not 403 Forbidden.

**Why**: a 403 would confirm that the list exists.

### A commentary belongs to a game *in a list*
The same game in two lists has two different commentaries, and a commentary survives when its game is removed from the list.

## Open questions

### Commentaries
- Transferring a commentary to another list: **copy** it (it stays in the original list) or **move** it?
- If the target list already has a commentary on this game: replace it, refuse, or merge the two texts?
- Must the target list contain the game?

### GamesList
- Removing all the games of a list that has no custom name: allowed?

### Background
- **Predefined backgrounds** (simple and safe), or an **image uploaded** by the user (file storage, size limit, security)?

### Sharing
- Can a guest share their gamesWallet?
- Does a share link expire?
- Are commentaries visible in a shared view?
- Does a visitor opening a share link become a guest (an account created in the database for each visitor)?
- Sharing the whole gamesWallet: does the link also show the lists created after sharing?
