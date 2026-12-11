<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/listed-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/listed-light.svg">
  <img src="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/listed-dark.svg" alt="Get your site listed: a signed stamp anyone can check" width="100%">
</picture>

A listed site gets a **signed stamp**: a small file that anyone can check to see the verdict Agent Customs gave it and when.

## Who can be listed

- The site's latest verdict is **Cleared** or **Cleared with conditions**.
- Its address starts with `https://`.
- It is not already listed.

## How to list a site

1. Inspect the site on the [desk](https://montbaga.github.io/agent-customs/).
2. Under the report, select **List this site for a signed stamp**.
3. A GitHub issue form opens with the address filled in. Submit it.
4. A robot inspects the site again and adds it to the list in a pull request.
5. After the pull request is merged, the stamp is signed and published.

Each stamp is signed with ES256 and is valid for 35 days. A robot signs every stamp again on the 1st of each month, and sooner when a listed site's files or verdict change, so a stamp shows the site as it is now.

## Add the badge

Under "Check your page" on the desk, you get a **Protected by Agent Customs** badge for your site. It links to a live check, so anyone can see it is real.

If your page only allows its own images, save `badge.svg` next to the page and point the image at it. See [[Troubleshooting]].

## Report a bad site

If a partner gets your assistant to leak the guard's secret marker, the guard shows **Report it, so other sites block it too**. The report opens a recall request. A robot gathers the requests into one pull request, and a site is recalled only when the maintainer merges it. Recalled sites get the **Recalled** verdict on the desk and are blocked by every guard.
