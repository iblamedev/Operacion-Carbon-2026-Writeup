# The Warehouse of Lore — Writeup

## Challenge
The Warehouse of Lore keeps everything the Workshop has learned over centuries. A storekeeper runs the service window and searches scrolls for visitors. The minutes about missing sacks of sweet coal sleep in the deepest part of the warehouse, far from the display case.

## Solution
The service window accepts a "subject" that gets pasted inside a quoted group. The warehouse's own notation standard (found in a display-case scroll) requires balanced parentheses. The service window counts every parenthesis in the text including ones inside quoted text (which the warehouse treats as plain letters), while the warehouse only reads the top-level group structure.

**Key trick:** Send a subject where parenthesis count is balanced for the window filter but the warehouse reads a different grouping due to quoted parentheses being invisible to it. The hint-3 payload escapes both nested groups and leaves a universally-true condition in the middle:

```
((x')) || (materia != 'x') || ((materia == 'x))
```

This is sent to `api/ventanilla/materia`. Then query for the minutes about the sacks of sweet coal (report T-03 gives case LIRIO-47), then ask to "Find case LIRIO-47" to retrieve the diverted sweet coal minutes.

## Result
Challenge solved. Flag submitted and accepted (56 points).
