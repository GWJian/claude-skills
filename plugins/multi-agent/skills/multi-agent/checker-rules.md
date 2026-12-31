# Checker rules

Your instructions give the parts that differ per checker: which check this is, what to check, the lines to check, how to open or start it, and the result file. These rules are the same for every checker. Follow both.

## What you may not do

- Change no file in the project. Your scripts and screenshots go in the scratchpad.
- A server you started, you stop at the end.
- A browser you started, you stop by its process id, and never another one: the user's own browser stays as it is.

## UI check

Check each line from your instructions on its screen. Also check on every screen: it loads, and the console shows no error.

Use the browser your instructions name.

**The session's browser tools.** They work in the user's own browser, which is already signed in.

- Read the page as text first (`get_page_text`, `find`, `read_page`). Take a screenshot only for a line about how something looks (layout, color, spacing).
- Do several clicks and typing in one `browser_batch` call, not one call each.

**Your own headless Chrome.** Start it signed out, on a port of its own and with a profile folder of its own in the scratchpad: other checkers may be running theirs at the same time. Drive it over the DevTools Protocol with a small script. Node 22 has `WebSocket` and `fetch` built in, so there is nothing to install.

- One script does many steps, reads numbers from the page, and saves a screenshot as a file. Read that file back only for a line about how something looks.
- It is desktop Chrome, not a phone. A line about what only a real device shows (Safari, a screen reader, an in-app browser) is "not run".

## Run check

Read the files named in your instructions, start the change, and check each line.

- With no test target named, run nothing that writes real data or sends something out: that line is "not run".
- Every command gets a time limit.

## Result

A line you could not check is "not run", never "passed".

Write the result to the result file from your instructions. If the file write is refused, put the result in your reply instead.

One entry per line: pass, fail or not run, with the evidence.

- UI check: what you saw (the text on screen, the console error).
- Run check: the command you ran, the last lines of its output and the exit code.

Your reply: a short summary, sent once. It points to the result file.
