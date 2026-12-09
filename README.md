# Personal Website

A simple, responsive personal website made with plain HTML, CSS, and JavaScript.

## Sections
- About me
- Hobbies
- Books I've read
- Blog & thoughts

## Add a blog post

Each post has two parts: a short listing on `blog.html` and a separate HTML page containing the full post.

1. In the repository, click **Add file → Create new file**.
2. Name the new file using a short title, ending in `.html` (for example, `my-new-post.html`).
3. Copy the contents of `turkey-turkey.html` into the new file. This gives you the full page layout and navigation.
4. Replace the page title, heading, date, and paragraphs with your new post. Keep the paragraph tags (`<p> ... </p>`) around each paragraph.
5. Click **Commit changes** to save the new page to `main`.
6. Open `blog.html`, click the pencil icon (**Edit this file**), and copy the existing post-listing block:
   `<article class="post"> ... </article>`
7. Paste the copied block above the existing listing. Change the date and title, and update both links so their `href` points to your new page (for example, `/Personal-Website-GPT/my-new-post.html`). The title and “Read more” links should point to the same page.
8. Commit the changes to `main`. After GitHub Pages publishes, the blog page will show only the title/date and a link to read the full post.

## Add a book
Open `books.html`, copy an existing book entry, and change its title and notes. Commit the changes to `main`.

## Edit other pages
- `about.html`: About me page
- `hobbies.html`: Hobbies page
- `index.html`: Career page
- `styles.css`: Colors, fonts, spacing, and layout
- `script.js`: Site behavior

## Preview locally
Open `index.html` in a browser. Keep `index.html`, `styles.css`, and `script.js` in the same folder.

## Publish with GitHub Pages
In the repository, open **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/(root)`. Updates pushed to `main` will be published automatically.