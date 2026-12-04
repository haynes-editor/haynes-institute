# The Haynes Institute

A Jekyll site for cataloging resources in theology, American history, and classical education, with special attention to Black American historical memory and primary sources.

## Local Development

Install dependencies:

```powershell
bundle install
```

Build the site and its library search index (requires Node.js as well as Ruby):

```powershell
bundle exec jekyll build
npx --yes pagefind@1.6.0 --site _site
npx --yes pagefind@1.6.0 --site _site --serve
```

Use the preview URL printed by Pagefind, then open **Search**. Rebuild after editing a work.

## Adding a Work

Add a Markdown file under `_resources/` using an existing entry as a model. Set its title, author, category, date_text, status, description, and topics. The description appears on the page and in its search metadata. Where known, record the edition and print page numbers in `source_citation` and link the digital witness in `source_url`. Use `Source linked` for records without on-site text, and distinguish excerpts from complete texts. Pagefind searches on-site text, not linked PDFs or video audio.

The written library is at `/resources/`; the video library is at `/videos/`. Teaching series in the video library are listed in `_data/teaching_videos.yml`.

## GitHub Pages

To publish the search index, set **Settings > Pages > Build and deployment > Source** to **GitHub Actions**. The Pages workflow builds Jekyll and indexes the generated library before deployment. A branch-only Jekyll build does not generate the index.
