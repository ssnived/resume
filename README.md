# Resume

My current resume

[View it here!](https://ssnived.github.io/resume/)

## how to set up

1. `npm install -g resume-cli`
2. `npm install` (gets the theme at the version pinned in `package-lock.json`)

## how to update

1. edit `resume.json` (put `**` around words to make them bold)
2. `npm test` checks that `resume.json` is valid
3. `npm run build` exports `index.html` and the PDF

## before pushing

Pushing to `master` updates the live site.

- [ ] `npm test` passes
- [ ] `npm run build` was run after the last edit, and both files are committed
- [ ] the PDF is still 2 pages and reads well
- [ ] the web page looks right on desktop and phone
- [ ] there is nothing private in the changes, since this repo is public

## how to change the layout

The layout lives in [the theme](https://github.com/ssnived/jsonresume-theme-stackoverflow).

1. push the theme change there first
2. `npm update jsonresume-theme-stackoverflow` here, or exports keep using the old layout
3. `npm run build`, then commit `package-lock.json` with the other files
