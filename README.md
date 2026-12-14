# Wheel of Programming Chance

An idea generator for programmers who can't think of a project, or would rather gamble.

You swear your commitment to abide by the Wheel's decision, fill out a mock intake form
(name, hometown, years of programming experience), and spin. The Wheel matches you to a
project at your level from a database of bad, outrageous, interesting and challenging
programming ideas, each with a big idea, open questions, and a difficulty rating.

**Try it:** [modes.io/wheel-of-programming](https://modes.io/wheel-of-programming/)
or [wmodes.github.io/wheel-of-programming](https://wmodes.github.io/wheel-of-programming/).

Got a terrible idea for a project? Add it to the Wheel through the
[Bad Idea Submission form](https://docs.google.com/forms/d/1qIdzqJj_wfEEYhYSB69RfT_kKuQ1sQpOYyfjKW_rgO8/viewform).

Created by Wes Modes. Illustration by SL Benz.

## How it is built

A single static page: `index.html` with `js/wheel.js` and `css/index.css`. The project ideas
live in `program-database.csv`, exported from the submission form's responses and read in the
browser with jquery-csv. jQuery, Bootstrap 4, Popper and Google Fonts load from public CDNs.
There is no build step: serve the folder (the CSV is fetched, so opening the file directly
may not work).

`img/Machine gif.psd` is the layered source for the wheel animation, `img/wheel-of-chance.gif`.

`graphic-design/` holds design graphics that the page itself does not load, such as
`form-header.png`, the 1600×400 header for the Bad Idea Submission form.

When loaded directly on modes.io (not inside a frame), the page sends visitors to its
portfolio post, which shows it in a frame.

## Where it is published

This repo is a piece on the [modes.io interactive shelf](https://github.com/wmodes/interactive),
served at `https://modes.io/interactive/wheel-of-programming/`. The shelf pins a release tag
of this repo; to publish a change, tag a new release here and move the shelf to it.

It began as an experiment in [webexperiments](https://github.com/wmodes/webexperiments); its
history there is carried over into this repo.

## License

[MIT](LICENSE).
