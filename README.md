# 🎄 Christmas Family Game Show

A scoreboard for a family quiz, styled like a TV game show. The presenter keeps their own questions and answers; the app handles teams, turns, scores and the winners' screen.

It is a single file (`index.html`) with no installation. Double-click it to open it in a browser.

## How to run a game

1. **Set up:** choose 3 or 4 teams, type their names, add a photo for each (optional) and set the points per correct answer.
2. Press **Start the Competition**, then **Full screen**.
3. Read your question to the team marked **Answering**, then press:
   - **Correct Answer** to give them the points.
   - **Wrong / Pass** to offer the question to the next team.
4. For a countdown, choose a length and press **Start Timer**. It's optional. At zero it shows **Time's up!** and waits for you to decide; it doesn't pass the question by itself.
5. Press **Next Question**. It unlocks once someone answers correctly or every team has had a go.
6. When you're done, press **End Game**, then **Display Final Results**.

Pressed the wrong button? **Undo** steps back one action at a time.

Question 1 starts with Team 1, question 2 with Team 2, and so on, however far the previous question was passed. Tied teams share a place. To break a tie, choose **Back to the game** and ask more questions.

| Key | Action |
| --- | --- |
| C | Correct answer |
| W | Wrong / pass |
| N | Next question |
| U | Undo |
| T | Start or stop the timer |
| F | Full screen |

## Good to know

- Progress is saved in the browser, so an accidental refresh won't lose the game.
- Photos stay on your device. They are not uploaded anywhere, including to GitHub.
- To put it on a TV, connect a laptop with an HDMI cable or mirror its screen.
- Controlling the game from a phone while a separate TV shows the scores is not supported yet. A phone and a laptop each run their own separate game.

## Publish with GitHub Pages

1. Create a new GitHub repository called `christmas-family-game-show`.
2. Upload `index.html` and `README.md`.
3. Open **Settings → Pages**.
4. Under **Source**, select **Deploy from a branch**.
5. Choose `main` and `/ (root)`, then **Save**.

After a minute or two the game is at `https://YOUR-USERNAME.github.io/christmas-family-game-show/`.

A free GitHub account needs the repository to be **public** to use Pages.
