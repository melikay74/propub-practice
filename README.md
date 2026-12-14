# Feed reader exercise

Thanks for making the time. About **60 minutes**. Open book — use your IDE, reference
material, and any coding agent you normally work with.

Please **commit as you go** rather than all at once at the end.

## Running it

No build step:

```
npx serve .
# or
python3 -m http.server 8000
```

Open the page. (Opening `index.html` directly with `file://` will not work — `fetch` is
blocked on that protocol.)

## The task

`data/feed.xml` is an RSS 2.0 feed. `index.html` renders an empty container.

**Core requirements**

1. Fetch and parse the feed.
2. Render each article: headline, author, date, and summary.
3. Clicking an article expands it to show the full text where one is available, and
   collapses it again.
4. A search box filters the visible articles as the user types.

**Notes**

- Not every item has every field.
- Feed content is not trusted input. Think about that before you render it.
- There's no design. Make reasonable choices and say why.
- Accessibility matters to us.

**If you finish early**, pick one:

- Filter by category as well as by text.
- Keyboard navigation through the list — arrow keys to move, Enter to expand.
- Sort by date, newest or oldest first.

## What we're looking for

How you break the problem down, what you ask about, and how you work — more than how much
you finish. Talk as you go.
