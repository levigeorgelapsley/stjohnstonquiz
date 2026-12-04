# St Johnston & Carrigans quiz

Live: https://levigeorgelapsley.github.io/stjohnstonquiz/

A quiz on the history of St Johnston and Carrigans, Co Donegal: 70 questions in six topics
(Origins, Castle & Siege, Churches, River & Railway, Places & Folklore, People).

Every question is drawn from [stjohnstonandcarrigans.com](https://www.stjohnstonandcarrigans.com/),
the local history site kept by Patrick Gormley with St Johnston and Carrigans Family Resource Centre,
and each answer links back to the page it came from.

It is a single static page (`index.html`) with no build step. To edit questions, change the `Q` list
near the top of the script: `[topic, question, [correct, wrong, wrong, wrong], note, source page]`.
The correct answer is always first; options are shuffled when shown.

## Publishing with GitHub Pages

Settings → Pages → Build and deployment → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
