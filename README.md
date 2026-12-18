# Combo mana tracker

A small phone-friendly web page for tracking your mana pool while performing a Magic: The Gathering combo. It is a single HTML file with no build step and no dependencies.

Live page: https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/ (replace with your own address once GitHub Pages is on)

## Features

- Tracks white, blue, black, red, green and colorless mana.
- Round checkboxes at the top choose which colors are shown. Blue and green are on by default.
- Tap the top half of a box to add 1 mana, or the bottom half to subtract 1. A count never goes below 0.
- A separate "Mana to add" row holds amounts you set in advance. One button adds all of them to the pool at once, and the amounts stay so you can add the same bundle again.
- History shows the last 10 actions, with the before and after values for each color that changed.
- Undo steps back through that history, one action at a time.
- Reset sets everything to 0 and clears the history. It cannot be undone.
- Laid out to fit a vertical phone screen, with the history below the controls.

## Using it

Open the live page in a mobile browser. To run it locally, download `index.html` and open it in any browser. There is nothing to install.

## Notes

- Nothing is saved. Reloading the page resets all counts and history.
- Changing the "Mana to add" amounts and turning colors on or off are not recorded in the history, so undo does not reverse them.
- A color you turn off is hidden but keeps its number, which returns when you turn it back on. Bulk add ignores hidden colors, while Reset and Undo still affect them.
- Fonts load from Google Fonts. If they are blocked, the page falls back to system fonts.

## Publishing with GitHub Pages

1. Put `index.html` at the top level of a public repository.
2. In the repository, open Settings, then Pages.
3. Choose your main branch and the root folder as the publishing source, then save.
4. The site address appears on that settings page after a minute or two.

To update the tool, replace `index.html` with a new version and commit it.
