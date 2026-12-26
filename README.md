<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/wordmark-dark.svg">
    <img src="design/wordmark.svg" width="232" alt="aura">
  </picture>
</h1>

<p align="center"><b>Do good things, earn points, spend them on treats.</b><br>A habit tracker that feels like a game.</p>

<p align="center">
  <img src="preview.png" width="560" alt="Aura in dark mode, with habits worth points: read 20 pages, +10. Go for a run, +25. Water the plants, +5.">
</p>


Aura gives points to your habits. When you've earned enough, you spend them on something you like.

**[Open Aura](https://auraby.netlify.app/)**. No account, no sign-up.

## What you can add

- "Read 20 pages", **+10**, every day.
- "Go for a run", **+25**, on Mondays and Thursdays.
- "Call grandma", **+15**, on Sundays.
- "Fix the lamp", **+30**, just once.
- "Order a pizza", **-40**. That's a reward, so it costs points.

## How to use it

1. **Tap +** and give your habit a name and some points. Use a negative number for a reward.
2. **Pick the days** it repeats. If you don't pick any, it's something you do once.
3. **Tap the points when you do it.** They're added to your total, and the habit comes back on its next day.

The trophy shows everything you've added, and how many times you've done each one. Dark mode is in the settings.

## Is it safe?

- Everything stays in your browser. Nothing is sent anywhere.
- That also means there's no copy. If you clear your browser's data, your habits and points are gone.

## Questions

**Can I spend points I don't have?** Yes. Aura doesn't stop you, and your total goes below zero.

**What happens if I change a habit's points?** Your total changes too, as if it had always been worth that.

**What happens if I miss a day?** Nothing. It counts how many times you've done it, not how many in a row.

**Why a carrot?** A rabbit hops toward its goals, and so can you.

**How do I delete everything?** **Settings → delete all habits**. You can't undo it.

## Want to help?

To run it on your computer you need [Node.js](https://nodejs.org):

```sh
git clone https://github.com/dejesusbg/aura.git && cd aura && npm install && npm start
```

Then open [localhost:8080](http://localhost:8080). If something breaks, [open an issue](https://github.com/dejesusbg/aura/issues) or send a pull request.

The colours come from [monet](https://github.com/dejesusbg/monet) · [MIT license](LICENSE)
