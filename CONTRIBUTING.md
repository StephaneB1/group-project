# Contributing

This repo is a website. It's built with [Slatesource](https://slatesource.com), which
turns plain text files into a published page. You don't need an account there, you
don't need to install anything, and you don't need to know what a slate is.

You need a GitHub account and about ten minutes.

---

## How to contribute

1. **Clone this repo.**
2. **Make your change.**
3. **Open a pull request.**

That's it. That's the whole process.

Your change can be any of these:

- **Append chips to the front page**, `pages/home.chext`. Add them at the bottom, in
  the open section. A couple of chips, not a whole homepage.
- **Edit or add to an existing page in `pages/`.** Fix something, extend something,
  add your entry to somebody's list. Building on other people's work is the point.
- **Create a new page** at `pages/<something>.chext`. Whatever you want it to be.
- **Change the site's thumbnail** — the image that shows up when the site gets shared as
  a link. It's `assets/cover.jpg`. Replace that file, keeping the filename exactly as it
  is: the site looks the thumbnail up by name, and the file that does the looking up isn't
  one you can edit in a PR, so `cover.png` or `my-cover.jpg` won't get picked up.

New pages show up on the site by themselves. Drop a correctly-formatted `.chext` file
in `pages/` and it gets listed automatically once it's merged — you don't need to
register it anywhere or link to it from another page.

### If GitHub says your PR has a merge conflict: ignore it

**Seriously. Ignore it.**

Do not rebase. Do not merge `main` into your branch. Do not force-push. Do not close
the PR and open a new one. Do not "fix" anything.

Several people edit the same files here, so conflicts happen constantly. **Resolving
them is my job, not yours.** I sort every conflict out by hand when I merge. A red
"This branch has conflicts" banner does not mean your PR is broken, and it does not
mean you did anything wrong.

The only thing that would actually hurt is you trying to fix it and accidentally
wiping somebody else's chips in the process. So: leave it. I've got it.

You will never be asked to rebase in this repo.

---

## Writing chext — a crash course

`.chext` is the format the pages are written in. It's plain text. You can learn the
whole thing in three minutes, and you can learn most of it just by opening
`pages/home.chext` and reading it.

Full reference: **<https://slatesource.com/chips/chext>**

### Chips

A page is a stack of **chips**. A chip is one block of content that knows what it is —
a link, a quote, an image, a list.

A line containing only `:TYPE` starts a new chip. Every line under it belongs to that
chip, until the next `:TYPE` line.

```
:NOTE
This is a note.
Everything here belongs to the NOTE chip above.
```

### Lines are numbered from zero

Inside a chip, the lines are zero-indexed — the first line after the marker is line 0,
then line 1, and so on. **Each chip type gives those lines a specific meaning.** For
most types line 0 is the title or the main value and the lines below it are the body,
but it varies by type, so check the reference if a chip renders oddly.

```
:LINK
https://example.com     // line 0
The title                // line 1
And a sentence about it. // line 2
```

### Options: `[key:value]`

Put `[key:value]` after the type to pass options. Separate several with commas. Keys
aren't case-sensitive.

```
:INFO [align:center, theme:dark]
```

### Layout: `.half` and `|`

`.half` makes a chip half-width. A bare `|` as the chip's last line connects it to the
next chip. Two `.half` chips joined by a `|` sit side by side.

```
:NOTE .half
Left side.
|

:NOTE .half
Right side.
```

### Comments: `//`

`//` comments out a line, or the rest of a line.

```
// this whole line is a comment
:NOTE
Real content here. // this bit is not shown
```

### Continuation: trailing `\`

A `\` at the end of a line joins the next line onto it. Use it to keep long sentences
readable in the file without breaking them on the page.

```
:NOTE
This sentence is written across two lines in the file \
but renders as one continuous line on the site.
```

### Starter block

Copy this, change the words, done. This is a complete, valid contribution.

```
:NOTE
Hello from <your name or handle>
I found this repo through a link and decided to add something. \
This is the thing I wanted to say.
```

---

## House rules

**Additive by default.** Don't delete other people's chips. Improving them, fixing
their typos, correcting them, arguing with them in a chip of your own, building on top
of them — all welcome, all encouraged. Wiping them is not. If your change removes
somebody's lines, the PR checks will note it in the job summary and I'll read those
lines before I merge.

**Keep the front page short.** A couple of chips in `pages/home.chext`, not a whole
homepage. If you've got more to say than that — and you might — take a page of your
own in `pages/` and use all the room you want.

**Images** go in `assets/`, referenced by bare filename (`cover.jpg`, not
`assets/cover.jpg` or a URL). Under 500KB. They must be yours — your photo, your
drawing, something you have the right to publish. No stock photos you found, no
reverse image search results.

**The thumbnail is the one thing you're meant to replace rather than add to.** Everything
else here is additive, but there's only one `assets/cover.jpg` and swapping it out is how
you change it. Same rules as any other image — yours, under 500KB. Make it something worth
looking at, because it's the first thing anyone sees of this place. If I like the one
that's there more than yours, I'll say so and close it, and that's not a judgement on you.

**Filenames** for new pages are lowercase slugs: letters, numbers and hyphens only.
`what-i-collect.chext`, not `What I Collect.chext`. The filename becomes the page's URL.

**What gets merged:** anything with actual personality. Specific, strange, honest,
funny, badly-drawn, sincerely meant. Things a person made.

**What doesn't:** ads, affiliate links, SEO spam, backlinks to your client's site,
empty placeholder chips, and AI filler — the smooth, agreeable paragraphs that could
have been written about anything. If it reads like it was generated to fill space,
it was, and I'll pass on it.

### I curate this, and not every PR gets merged

That's not a disclaimer, it's the point of the project. An open door with nobody
minding it becomes spam within a week. I read every pull request, I merge the ones
that make the site better, and I close the ones that don't.

If I close yours it's not personal and it's usually not about quality — it's usually
that it didn't have anything of you in it. You're welcome to try again with something
that does.

---

## Licensing

This site is published under [CC BY 4.0](LICENSE).

**You keep the copyright to whatever you write or make.** By opening a pull request,
you license your contribution under CC BY 4.0, which lets me publish it here, keep it
up, and remix it alongside everyone else's work — with attribution, same as everyone.

Only contribute things that are yours to license.
