<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/troubleshooting-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/troubleshooting-light.svg">
  <img src="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/troubleshooting-dark.svg" alt="Troubleshooting: every message, and what to do" width="100%">
</picture>

The messages you may see, what they mean and what to do.

## On the inspection desk

**"Could not inspect"**

The desk could not read the site's files from your browser. The usual reason is that the site does not let other sites read its files (CORS).

- The report shows a terminal command. Run it: the command line reads the files directly, with no browser limits.
- Or use the Chrome or Edge extension, which asks for access to one site at a time.
- If you pasted the address of a live MCP server, paste the address of its `server.json` instead. Publishers usually keep it in their GitHub repository.

**"Papers not in order"**

A required file is missing or broken, so the other checks cannot run. The Papers check in the report lists which file and how to fix it.

**"Changed since you approved it" (D-DRIFT)**

The site changed its files after you approved it. Read the report again. If the change is fine, approve it again.

**The AI double-check says "Off · needs an AI key"**

The rules work without a key. The AI double-check needs one. Select it, then either set up a free key or use **Connect with Otari**. Your key goes into the separate key vault, never into the desk page.

## On "Check your page" (in the Add it to your site section)

This checks if **your own page** has the guard. It is not for inspecting other sites: paste those into the big address box at the top.

**"Could not read this page from here"**

- Make sure the address opens a real page in your browser. An agent network address such as `.../sunny_bakery/sunny_bakery` is not a page.
- Use the page where your assistant runs, usually your home page.
- If the page is fine, your host may not let other sites read it. Check by hand with the steps under "Where exactly?".

**"No guard on this page yet"**

The check looks in the page's own `<script>` code and in up to 8 script files from the same site. Follow steps 1 and 2 again, then check once more. Code that the page only shows as text does not count.

## The badge

**The badge image is broken on my page**

Your page probably only allows its own images (`img-src 'self'` in its Content Security Policy). Download `badge.svg` from the desk, save it next to your page and use `src="badge.svg"`.

## Still stuck?

Open an [issue](https://github.com/montbaga/agent-customs/issues) with the address you checked and the message you saw. Do not paste AI keys.
