# Ping-pong bracket

Play at <https://sjfults.github.io/ping-pong-bracket/>

A tournament bracket for ping-pong. Add players, draw a random single-elimination bracket, tap whoever wins, and print a clean one-page PDF. Works on phones and computers.

Everyone who opens the website shares one bracket and sees changes live. Names and results stay until someone resets them, and resetting takes a code.

## Files

- `index.html`: the whole app. There is no build step.
- `database.rules.json`: the database rules. They check the reset code on the server.

## Set up your own copy

The site needs a free Firebase Realtime Database to hold the shared bracket. Without one, each device keeps its own bracket and no code is asked for.

1. In the [Firebase console](https://console.firebase.google.com/), create a project. Analytics isn't needed.
2. Open **Realtime Database**, choose **Create database**, and start in **locked mode**.
3. On the **Rules** tab, replace everything with the contents of `database.rules.json` and publish.
4. On the **Data** tab, add `secret`, and inside it `code` with your reset code as text. Capitals don't matter. Never put the code in this repository.
5. Copy the database address from the top of the Data tab. In `index.html`, paste it into `content=""` on the `<meta name="bracket-db">` line.
6. In this repository's **Settings > Pages**, deploy from the `main` branch, folder `/ (root)`.

The database address isn't a secret, so it can be public. The rules decide what people can do.

## What the code protects

Anyone with the link can add players, fix names, make the first draw, and record or undo single results. Starting over, reshuffling, and removing a player after the draw need the code. To change the code, edit `secret/code` in the Firebase console.
