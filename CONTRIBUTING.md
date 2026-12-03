# Contributing

Thanks for helping. Most fixes are small: a page in SAMI shows text that's hard to read, or a panel that isn't styled.

## Report a problem

[Open an issue](../../issues/new/choose) using the **Page looks wrong** template.

**Before you post a screenshot, cover personal information**: names, email addresses, ID numbers and ticket details. SAMI includes student records protected by FERPA. Leave out ticket numbers too.

## Fix it yourself

You need a GitHub account and Stylus.

1. **Find the element.** In SAMI, right-click the broken part and choose **Inspect**. SAMI elements carry attributes such as `guielement`, `mtype` and `mstyles`. Those make stable selectors, so prefer them over the generated class names (`a0 b1 c0 ...`), which change.
2. **Try the fix in Stylus.** Open SAMI Liquid Glass in the Stylus editor, add your rule near the bottom inside an `@-moz-document url-prefix("https://sami.fdu.edu/") { ... }` block, and save. Stylus applies it right away. Check it in both **Dark** and **Light** mode.
3. **Use the theme's colours.** Use variables such as `var(--on-background)`, `var(--surface)` and `var(--primary)`, plus the `--lg-*` glass tokens, rather than fixed colours. Then the fix works in both modes and respects people's colour settings.
4. **Keep text readable.** Text should meet WCAG AA contrast (4.5:1) against what's behind it.
5. **Add a short comment** above your rule saying which page and element it fixes.
6. **Send it in.** On GitHub, fork this repo, edit `sami-liquid-glass.user.css` (the pencil icon works fine), bump the patch number in `@version` (for example `2.3.1` to `2.3.2`), and open a pull request. Describe the page and include before and after screenshots with personal information covered.

## How releases work

When a pull request is merged into `main`, UserStyles.world picks up the new file, and Stylus offers the update to everyone who installed the style.

## Things to avoid

- Don't change the `@name` or `@namespace` lines. Stylus uses them to match updates to existing installs.
- Don't use `regexp()` with `?` in `@-moz-document` lines. Use `url-prefix()` where you can.
- Don't add anything that changes how SAMI behaves. This is a visual theme only.
