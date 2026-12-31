# Quiz Buzzers

Buzz in on your own phone. The host shares a code, players join, and you see who buzzed first, second, third and so on. There's nothing to install and no account to create.

**Play now: https://islaric.github.io/quiz-buzzers/**

## Play

Open https://islaric.github.io/quiz-buzzers/ on any phone, tablet or computer.

**Host**

1. Tap **Host a game**. You'll see a 4-letter code and a QR code.
2. Wait for everyone to join and choose a buzzer. Your screen shows how many are ready.
3. Tap **Start**. Each player's phone now shows just their buzzer.
4. Read out a question. The name of the first player to buzz fills your screen and their sound plays. Everyone who buzzes after them is listed in order.
5. Tap **Next question** (or press the space bar). This clears the list and gets every buzzer ready again.

Keep the host screen open during the game.

**Players**

1. Scan the QR code, or open the link and type the code.
2. Enter your name and tap **Join**.
3. Tap the buzzers to hear them, then tap **Use this buzzer** on your favorite.
4. When the host starts, hit the big button to buzz in. Your phone shows your place, and each player can buzz once per question.

Taken buzzers are grayed out. Once all 10 are taken, extra players can share one. Tap **Change my buzzer** to switch before the host starts. You can still join after the start.

**The buzzers:** classic buzzer, duck, cow, trumpet, evil laugh, drums, ding dong, electric guitar, boing and clown horn. Their colors come from Qatar: maroon, palm green, pearl, Gulf blue, desert rose, dhow wood, gold, Sadu red, sunset and turquoise.

## Use it as a quiz controller

The same page can also be the answer pad for a separate quiz screen that's linked to it. Teams join with the code on that screen, and their phone changes to suit the round:

- **Buzz, then tap** A, B, C or D
- **Buzz, then type** an answer, with a countdown
- **Wordle-style keyboard** when it's their turn
- **Pick a category**, then type answers or pass against the clock
- **Score and place** between rounds

The quiz screen isn't included in this repository. To run your own questions without one, use **Host a game** and read them aloud.

## Download and run your own copy

1. Click the green **Code** button at the top of this page, then **Download ZIP**.
2. Unzip it. The whole app is `index.html`.
3. To get your own link, upload `index.html` to a public GitHub repository. Then open **Settings > Pages**, choose the `main` branch and click **Save**.

You can also double-click `index.html` to host from a computer. Players still need the live link to join, and the QR code only appears on the live version.

## Good to know

- Every device needs an internet connection.
- The order is based on when buzzes reach the host, so a slow connection can cost a player a moment.
- Phones connect through free public message relays (EMQX and HiveMQ). Names, buzzes and answers aren't private, so use first names or nicknames. The relays come with no uptime guarantee, so do a quick test before a big event.
- It's made for friendly quizzes and isn't cheat-proof.

## Something not working?

- **No sound:** turn up the volume, turn off silent mode on iPhones, and tap the screen once.
- **No game found:** check the code, and make sure the host's screen is open and awake. If it still doesn't work, close the page and scan the code again to get the latest version.
- **Stuck on "Connecting…":** some work and school networks block the relays. Try mobile data.
