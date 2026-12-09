# Lusona · process blog

Process blog for Lusona, a Devine passion project by Rafaela Henriques.

Live at: https://rafaelahenriques.github.io/lusona-blog/

The project itself (code, TouchDesigner, story) is in the `lusona` repository.

## Writing a post

Every post is a process log with five fixed sections: resources, feedback, technologies, difficulties and next steps.

1. Copy `_drafts/process-log-template.md` to `_posts/YYYY-MM-DD-week-X-title.md`
2. Fill in the title, the one-line summary and the five sections. Keep the section headings as they are: the buttons at the top of each post link to them.
3. Put images in `assets/images/` and use them with:

   ```
   ![Description of the image]({{ '/assets/images/file-name.jpg' | relative_url }})
   ```
4. Commit and push. GitHub Pages rebuilds the site in a minute or two.

## Setup (once)

In the repository on GitHub: Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save.
