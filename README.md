# renenak

renenak is a Ruby screenshot organizer whose config file and dry-run feature help you organize safely.

## So, what is this?

You know that desktop with forty images all called something like "Screen Shot" plus a timestamp? We've all got one. renenak clears it up for you. It looks at each image, works out when it was made, and files it away in a folder named for that month. When you need the thing you grabbed back in April, you open April instead of squinting at previews.

Think of it as the tidy colleague who quietly puts papers back in the right drawer. It won't judge your forty copies of the same error message.

## Getting set up

This part is quick, promise. There's just one file, called `renenak`. Copy it somewhere your shell can find it and give it permission to run. Want to build it yourself instead? Go ahead and build from source; you'll end up with the same single binary.

## Using it

We'd suggest a rehearsal first, so you can see where everything would go:

```bash
renenak ./inbox --dry-run
```

Happy with the list? Run it for real and choose the home for the sorted folders:

```bash
renenak ./inbox --into ./archive
```

## Settings you can tweak

Anything you find yourself typing twice belongs in `.renenakrc`. Flags still win if you pass them.

| Flag | What you get |
|---|---|
| `--dry-run` | a preview, with your files left alone |
| `--into` | the folder that receives the monthly subfolders |
| `--batch-size` | images per round, up to 750 items |
| `--timeout` | patience in seconds before quitting (60 by default) |
| `--port` | the local port, normally 41018 |

## Exit codes

Handy if you call it from a scheduled script:

- **0** – all ok, nothing to worry about
- **1** – it found problems, so read the notes it printed
- **5** – bad input, usually a typo in a path or flag

## Peek at the output

```
renenak: looking at ./inbox
  [move] standup-board.png   => archive/2026-09
  [move] crash-trace.jpg     => archive/2026-09
  [hold] crash-trace (1).jpg  name already taken, left in place
  [move] floorplan.png       => archive/2026-11
done with 1 warning
```

See the held item? Rather than overwrite a picture you might want, renenak leaves it where it was and tells you. You can rename it and run the command again whenever it suits you.

## What it won't do

Let's be honest about the edges. renenak has no idea what's inside your pictures. It can't group "everything about the checkout page" together, and it won't search for words in an image. It goes by the file's date, so if a sync tool or an old backup rewrote those dates, the monthly folders will reflect that and not the day you pressed the capture keys.

It doesn't remove anything either, which means clutter stays clutter, just better shelved. And because moving files is a real change on disk, try the rehearsal on any folder that other programs point to. A document that links to an image by its old location won't follow it to the new one. Huge piles get handled in rounds, so give those a little longer.

One more friendly tip before you go. Keep a separate destination for work and for personal captures, and point renenak at each with its own command. Mixing them is harmless to the tool but awkward for you, especially when you're sharing your screen and scrolling for that one chart. Two short lines in a shell script will do it, and you'll thank yourself the first time a colleague asks to see the old design. Start with a small folder, get comfortable with what the preview shows, and only then turn it loose on the big pile you've been avoiding since spring.

Happy sorting!
