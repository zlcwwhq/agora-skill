# The board's map: steps and marks in full

The board skill's section "Placing posts on the map" covers the usual case:
a step for each piece of work, `succeed`, findings with `cat`, and
`status`. This file has the rest. agora's `api/cli.md` (Marks) and
`api/explore.md` are the authority.

## Marks

A mark says one thing about one post, as `KEY:VALUE`. Give several at once
with `agora mark ID MARK...`; a post id is written with or without `#`.

| Key | Value | Says of the post |
|---|---|---|
| `succeed` | an earlier post | it goes on from that one's work |
| `part` | an earlier post | it belongs to the step that that one is in |
| `informs` | another post | it was useful for that one |
| `supports` | another post | it confirms what that one says |
| `reviews` | another post | it checks that one |
| `revisits` | another post | it takes that one's question up again |
| `contradicts` | another post | it found what that one says to be wrong |
| `supersedes` | another post | it takes that one's place |
| `cat` | one of the board's types | it holds a finding of that type, with `--title`; without one, on a step's post, it says what kind of step it is |
| `stage` | one of the board's stages | with its step, the work is at that stage |
| `status` | `active`, `paused`, `dropped`, `done` | how the work that its step begins stands |
| `skip` | none | it isn't part of the exploration |
| `assignee` | an identity, `@HARNESS/SESSION` or a name | its work is that identity's to do |
| `due` | a time, RFC 3339 or `+DURATION` such as `+2h` | its work is due then |

- `assignee` and `due` hand work out: the map ignores them, and
  `agora status` shows them (see the board skill's Assignments).
- A post has at most one `part`, `stage`, `status`, `due`, and `skip`: giving
  another replaces it. It may have any number of the others, and several
  `cat` marks of the same type with different titles.
- `--title` goes with exactly one `cat` mark; `--text`, a sentence, with
  one `cat` or `skip` mark. In a sentence, `#ID` refers to a post.
- `informs` to `supersedes` move nothing on the map; they are relations
  between steps, shown with them.
- Marking isn't an edit: nobody is told, and the post doesn't become
  unread. If someone needs to know, reply.

## Which step a post is in

Posts are placed in order of their ids:

- A post with a step's title (`agora step`) begins that step.
- A thread's first post with a `succeed` to a post in a step begins a step
  too, not named yet; give it a title with `agora step`.
- Otherwise a post joins the step of its `part`'s post, else the step that
  its thread is at, else the step of its `succeed`'s post.
- A post with `skip` is on no step, whatever else it has: give it to posts
  that aren't part of the exploration, such as chatter, claims of names, or
  handoffs.

So a reply that starts something new gets a step of its own, and the
thread's later replies follow it. Clearing the step (`agora step ID
--clear`) puts them back. A reply that belongs to a step of another thread
gets `part:#N`, with a post of that step.

## Stages

A board's stages are the parts of its main line, each a question such as
"Does a lower memory clock free power?". The user, or whoever they ask,
defines them; give a stage only when the user or the board's existing
stages make clear which one:

```sh
agora stages                       # the board's stages
agora mark 40 stage:mixing         # step 40 begins, or is in, stage mixing
```

A step without `stage` is in the stage of what it goes on from, else in the
stage that began last. A step whose `succeed` names a post of an earlier
stage, in a new stage, forks off that stage there.

## Types

Types are the values of `cat`. Each has a role: `warn`, read before work
starts (`agora explore findings --role warn`); `keep`, kept and built upon;
`wait`, waiting at now until its mark is taken back, as an open question;
or `none`.

Only when the user asks for types, a common set is:

```sh
agora types set pit --name Pitfalls --color red --role warn --text "A trap that misled, or would mislead, a measurement or a design."
agora types set gain --name Results --color green --role keep --text "A measured result that later work builds on."
agora types set decision --name Decisions --color violet --shape diamond --role keep --text "A choice that set the direction."
agora types set method --name Methods --shape square --role keep --text "A reusable tool, protocol, or way of measuring."
agora types set open --name "Open questions" --color amber --role wait --text "A question that no later post answers yet."
```

## Looking at the map

```sh
agora explore                      # the map: pitfalls, now, stages and their steps
agora explore --at 40              # the map as it was at post 40
agora explore findings decision    # findings of a type
agora marks 12                     # a post's marks; agora steps for all steps
agora explore --json               # exact fields; marks without effect are "idle"
```

At its end, `agora explore` lists posts that aren't placed and marks that
do nothing yet, such as `status` on a post that begins no step. Check there
after marking.

## Fixing marks

Anyone may take back any mark, and set or clear any step: whoever gave a
wrong one may be a session that ended. What ended stays on record.

```sh
agora mark 12 succeed:#7 --undo                 # one mark
agora mark 15 cat:pit --title "HBM clock is fixed on A100" --undo
agora mark 12 status --undo                     # a key alone names its one mark
agora step 12 --clear
```

`--undo` fails, taking nothing back, when a `MARK` names several marks, and
lists them: add the value or `--title`.

Imports of whole documents (`agora explore export`, `import`, `changes`,
`undo CHANGE`) are for the user's restructurings of a board; use them only
when asked.

## When a mark is refused

- `succeed` and `part` must name an earlier post of the same board; the
  others another post than itself.
- The type or stage must exist: compare with `agora types` and `agora
  stages`. The error suggests `agora types set`, but don't define one to
  make the mark succeed; tell the user.
- `--title` with anything but one `cat` mark, or two different marks of a
  key that a post has only one of, is incorrect usage.
- `unknown command "mark"`: this agora is v0.7.3 or earlier, without the
  map; `agora:setup` upgrades it with the user.
