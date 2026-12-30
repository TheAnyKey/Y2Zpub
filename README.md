# Y2Z public pages

Source of <https://theanykey.github.io/Y2Zpub/>, the public pages of the Y2Z apps. Everything here is public.

| Page | Source |
|---|---|
| [Image to PDF converter](https://theanykey.github.io/Y2Zpub/image-to-pdf/privacy/) | [privacy.md](image-to-pdf/privacy.md) |
| [Text to PDF](https://theanykey.github.io/Y2Zpub/text-to-pdf/privacy/) | [privacy.md](text-to-pdf/privacy.md) |
| [PDF to Image](https://theanykey.github.io/Y2Zpub/pdf-to-image/privacy/) | [privacy.md](pdf-to-image/privacy.md) |
| [Delete Page from PDF](https://theanykey.github.io/Y2Zpub/delete-page-from-pdf/privacy/) | [privacy.md](delete-page-from-pdf/privacy.md) |

Google Play links to these addresses. Do not change them.

## Change a page

Edit the file and push to `main`. The workflow "Pages" renders it with Jekyll and publishes it within a few minutes.

- Name, address and contact of all policies: `_config.yml`
- App with or without ads: `ads` at the top of its `privacy.md`. The text about ads is in `_includes/ads.md`
- Set `valid_from` to the new date if the content of a policy changes

This repository is a submodule of the repository of the apps. Commit the new version there, too:

```powershell
git submodule update --init       # once, after cloning
git -C Y2Zpub switch main         # before a change
git add Y2Zpub                    # after the change is pushed here
```

## New app

Copy a `privacy.md` into a new folder and change the lines at the top and the text. The start page lists it by itself. Add it to
the table above.

## Look at it before publishing

Push to another branch and open a pull request. The workflow then only renders the pages. The result is attached to the run as
`github-pages`.
