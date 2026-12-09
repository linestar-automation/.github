<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Linestar Automation. Industrial automation and controls engineering, Austin, TX. Illustration: a control loop settling on its setpoint.">
</p>

# `.github`: the organisation's public face and defaults

This repo controls three things for the whole `linestar-automation` organisation. It holds no product code.

> **This repo is public.** Everything in it can be read by anyone. Never put a customer's name, a machine detail,
> an internal link, or the name of a private repo here.

## What is here and where it shows up

| File | Where GitHub shows it |
| --- | --- |
| [`profile/README.md`](profile/README.md) | The organisation's front page, [github.com/linestar-automation](https://github.com/linestar-automation), for every visitor |
| [`SECURITY.md`](SECURITY.md) | The security policy of every repo in the organisation that has none of its own |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | The starting text of a new pull request in every repo that has no template of its own |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | The choices offered for a new issue in every repo that has no templates of its own |
| [`assets/`](assets) | The mark and the profile artwork. Nothing is shown from here unless a page links to it |
| `README.md` (this file) | Only here, when someone opens this repo |

A repo's own file always wins over a default from here.

## Changing the public profile

1. Branch, edit `profile/README.md`, and open a pull request. One approval is needed; nobody merges their own.
2. Images on the profile must use full `https://raw.githubusercontent.com/linestar-automation/.github/main/assets/...`
   addresses, so a new image only appears once the pull request is merged.
3. State only what is true today. No claim about a service, a customer or a result that we could not show.
4. Check every link from a browser that is not signed in. A link to a private repo is a dead link for the public.

## Brand, in brief

| | |
| --- | --- |
| Ground | Obsidian `#090A0D`, with charcoal `#111318` panels |
| Type and lines | White `#FFFFFF`, slate `#D4D4D8` and `#A1A1AA` |
| Accent | Cyan `#22D3EE`, used for the live signal and for motion |
| States | Emerald `#10B981` ready, amber `#F59E0B` waiting. Crimson `#EF4444` means stop or fault, never decoration |
| Typeface | Archivo Expanded ExtraLight, upper case, wide tracking |
| Mark | [`assets/mark.svg`](assets/mark.svg): the line and star. Do not redraw, recolour or stretch it |

Artwork is SVG with its type turned into outlines, because GitHub does not load fonts inside an image. Motion is one
slow loop with nothing flashing, and a still picture for readers who ask for reduced motion. Each drawing is labelled
an illustration. The files in `assets/` are made by a small generator kept with our internal tools; change the
artwork there, not by hand.

## Members

Signed-in members of the organisation see a second, private page on the organisation's front page, with the map of
repos and the rules for changes.
