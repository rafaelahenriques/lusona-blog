# Lusona · process blog

Process blog for Lusona, a Devine passion project by Rafaela Henriques.

Live at: https://rafaelahenriques.github.io/lusona-blog/

The project itself (code, TouchDesigner, story) is in the `lusona` repository.

## Writing a post

1. Add a file to `_posts/` named `YYYY-MM-DD-short-title.md`
2. Start it with:

   ```
   ---
   layout: post
   title: "Your title"
   categories: [Development]
   ---
   ```

   Categories: Research, Story, Design, Development, Feedback, Planning. A post can have more than one: `[Design, Story]`.
3. Put images in `assets/images/` and use them with:

   ```
   ![Description of the image]({{ '/assets/images/file-name.jpg' | relative_url }})
   ```
4. Commit and push. GitHub Pages rebuilds the site in a minute or two.

## Setup (once)

In the repository on GitHub: Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save.
