# Local XSS Practice Lab

A self-contained browser lab for learning reflected, stored, and DOM-based cross-site scripting, plus one safe-output comparison.

## Start

1. Unzip the folder if you downloaded the ZIP.
2. Open `index.html` in Firefox or Chrome. It works without npm, an account, or an internet connection.
3. Start with Challenge 1. Try plain text first, then use the hint and inspect the source/sink.

The stored-note challenge uses `localStorage` when the browser allows it. Some browsers restrict storage for `file://` pages; in that case it still works in memory for the open page. For consistent local persistence, run a loopback-only server from the folder's parent directory:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8000/xss-practice-lab/` and stop the server with Ctrl+C when finished. It listens only on your own computer.

## Challenges

1. **Reflected:** trace a search term into an HTML response and demonstrate execution in the sandbox.
2. **Stored:** save a mock guestbook note, then trace the saved value into the display sink.
3. **DOM-based:** follow `location.hash` from the client-side source to the HTML sink.
4. **Fix it:** compare the vulnerable output with `textContent`, which treats the value as text.

Each success should call the proof signal documented in the page. It only posts a stage label to the parent lab page; it does not transmit page data. Avoid real account data, external URLs, or testing against real websites.

## Mentoring loop

Send your mentor one challenge at a time with:

- the source and sink you identified;
- the harmless test input you tried;
- what you expected and what happened;
- your explanation of why the browser treated the input that way.

The mentor will start with a small hint, review your reasoning, and only then offer a fuller explanation. The goal is to understand context, source, sink, and safe output handling—not to practice against real targets.

## Safety design

The exercises are local and use mock content. All vulnerable sinks execute only in sandboxed, opaque-origin iframes (`sandbox="allow-scripts"` without `allow-same-origin`). The frame CSP blocks network connections, images, forms, external resources, and object loads. The outer page accepts only the lab's proof message from its own frames. There are no third-party scripts, services, or tracking pixels.

This is a teaching demo, not a security boundary for hostile code or a substitute for a properly isolated VM. Keep the files local and do not remove the iframe sandbox or CSP.
