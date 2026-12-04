# Vase Dog Annotator

Yes / no / not sure labelling of whether each vase image has a dog, and a category when it does. Several people can label at once, with shared progress that updates live. The page is hosted on GitHub Pages; the answers are stored in a Firebase Realtime Database.

## One-time setup

1. At <https://console.firebase.google.com>, create a project (Analytics is not needed). The free Spark plan is enough.
2. Open **Build → Realtime Database → Create database**, and choose **locked mode**.
3. In the database's **Rules** tab, paste the contents of `database.rules.json` and publish.
4. Copy the database URL from the **Data** tab into `DATABASE_URL` in `vase-dog-labeler.html`, then commit and push.

Annotators use `https://salad905.github.io/dogs/vase-dog-labeler.html`.

## How it works

- Each person enters a name. The same name on another device continues the same person's work, so two people must not share a name.
- Images with no answer are handed out first. Once all have one, people get second opinions on images they have not answered.
- After **Yes**, pick one category: neutral, playing, hunting, not sure, or one added with the text box. Added categories appear for everyone.
- Keys: **→** yes, **←** no, **↑** not sure, **1**–**9** category, **↓** back, **?** shows or hides the list. Click the image to enlarge it.
- **Export CSV** gives one row per answer: `guid,annotator,dog,category,timestamp,record_uri`.

There is no sign-in: anyone who finds the page or the database address can read, add and overwrite answers (the rules block deleting them). Export the CSV now and then as a backup.
