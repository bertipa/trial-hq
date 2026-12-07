# The cards

A card is an order. One file per order in `board/trial-project/`, named `<date>-<short-slug>.md`:

```
---
id: "<date>-<short-slug>"
owner: "<who does it>"
state: "open"
done_when: "<something that can be checked in a repository>"
---

What is asked, in two or three sentences.

## Notes

- <date> <who>: opened.
```

States: `open`, `accepted`, `waiting-on-paolo`, `dropped`, `closed`. Only the owner changes the state. A card names the task, never personal data.
