# do.

A minimalist planner for tasks, goals and habits that lives in a single HTML file.

[Live site](https://www.do-here.com) · [Demo video](https://www.youtube.com/watch?v=6HzS09Dr2x4)

![do. with tasks across the To Do, Active and Completed columns](docs/screenshot.png)

## What it does

- Type a list of tasks and they land on a board: To Do, Active, Completed. Drag to move or reorder.
- Each task gets a date, a priority and a type, all editable.
- Set goals by timeframe (for example "Daily: Exercise") and a personal purpose line.
- Track habit streaks on a monthly calendar and see your progress.
- Export everything to JSON and import it back.

## How it works

I wrote do. with no framework, no backend and no build step. The markup, styles and logic are all in `index.html`, and your data is saved in the browser's `localStorage`. That keeps it instant to load and free to host, and it means your tasks never leave your device. The trade-off is that data doesn't sync between browsers; export and import cover that.

## Stack

HTML, CSS and plain JavaScript.

## Run it locally

```bash
git clone https://github.com/anishkganesh/do-planner.git
cd do-planner
python -m http.server 8000
```

Open http://localhost:8000. There is nothing to install.

## Notes

- Profiles are local to one browser. They separate planners on a shared computer and are not secure accounts, so don't reuse a real password.
- Clearing browser storage deletes your data unless you exported it first.

## License

[MIT](LICENSE)
