# CYUSA Aime Parfait — Personal Portfolio

A multi-page portfolio made with **plain HTML and CSS**. No JavaScript, framework, package installation, or build step is needed.

## Files

```
index.html            Homepage: profile, learning chapters, about summary, interests, and contact
about.html            Introduction, background, skills, and creative approach
git-github.html       Git setup, GitHub workflow, and GitHub Pages publishing
code-editor.html      Visual Studio Code setup and editing workflow
website.html          How the static website was planned, built, and tested
public-speaking.html  Toastmasters studies and session log
style.css             Shared styles for every page
images/
  cyusa-profile.jpeg    Portrait shown on the homepage and About page
  git-github-guide.pdf  Git & GitHub guide offered to visitors
  .gitkeep
README.md
.gitignore
```

## Open the website

Double-click `index.html` to open it in your browser. The website works locally. An internet connection is only needed to load Google Fonts; otherwise system fallback fonts are used.

Every page links to the same `style.css` file. Keep all HTML files together in the main folder so the navigation and relative links continue to work.

## Edit text

Open any HTML file in a text editor such as Visual Studio Code. Each section is labeled with a comment or a clear heading. Edit the words between the HTML tags, keeping the tags themselves. Use `&amp;` to write an ampersand.

Update the `<title>` and description in the `<head>` when changing a page's identity. The about biography and service descriptions are starter copy based on the supplied background; personalize them as needed.

## Add a Toastmasters session

Open `public-speaking.html` and find the comment beginning `To add a session`. Replace the `session-log-empty` div with the example `session-entry` article in that comment. Then:

1. Change the visible date and its machine-readable `datetime` value.
2. Add the meeting theme, role, or speech title.
3. Describe the contribution, evaluation, and lesson for next time.
4. Copy the complete article for later sessions, placing the newest entry first if you prefer.

The page currently explains that studies will be organized through Google Classroom and that session dates are not yet defined. Update this wording when the learning arrangement changes.

## Edit colors

Open `style.css`. The `:root` block at the top contains all color variables. Change `--bg`, `--bg-alt`, `--text`, `--accent`, or `--dark` to update the main palette. Keep text and backgrounds high-contrast.

## Profile picture and images

The homepage and About page use the portrait saved at `images/cyusa-profile.jpeg`, so the photo appears as soon as you open a page — no download and no extra setup.

To use a different photo, save it in the `images` folder and point the `src` on both pages at that file.

```html
<img class="profile-photo" src="images/your-file.jpg" width="738" height="922" alt="Portrait of CYUSA Aime Parfait" fetchpriority="high">
```

Keep the photo's width and height matched to your image. Its frame reserves space and crops it gently to fit.

## Visitor PDF guide

The homepage and Git & GitHub page include **Download the guide** and **Read PDF in a new tab** links to the 20-page Git and GitHub documentation saved at `images/git-github-guide.pdf`. The original PDF is unchanged. On phones, visitors can open the PDF and use Save or Share if their browser opens it instead of downloading.

To offer a different document, save it in the `images` folder and point both links on both pages at that file. Keep the `download` attribute so a click saves the file instead of only opening it.

## Interactive elements

Click or tap a learning chapter to expand it, then follow its link to read the full page. The photo's “A little about me” note also expands. These are native HTML `details` and `summary` elements, so they work without JavaScript and can be opened using Enter or Space on a keyboard. Edit the text within each chapter in `index.html`.

The photo straightens and catches a soft light sweep on hover or keyboard focus. Its orange symbol turns once on arrival, chapter text unfolds when opened, and button arrows move in their direction. Supported browsers gently reveal sections as visitors scroll; older browsers show the content normally. There are no continuous animations. Reduced-motion preferences disable animations and transitions, keeping all content visible.

Buttons lift when pointed at or focused, settle when pressed, and the PDF arrow moves downward. Contact icons tilt gently, text-link underlines appear, and the PDF paper mark tilts. Section headings use larger sizes on every screen for readability.

## Edit links

Find `href` attributes in the HTML files:

- Keep homepage section links such as `href="#journey"` if you keep the matching section IDs.
- Keep page links such as `href="about.html"` unless you also rename the destination file.
- Change `mailto:aimeparfaitcyusa@gmail.com` and the displayed email together if needed.
- Change `tel:0795486463` and the displayed telephone number together if needed.
- Replace `href="#"` on Instagram, LinkedIn, and Behance with the full URL of each profile. These three links are intentionally placeholders.
- In `git-github.html`, replace `YOUR-USERNAME/YOUR-REPOSITORY` with the real GitHub repository address.

The mobile menu uses a native checkbox and CSS. Click Menu again to close it. No JavaScript is involved. Below 1100px, the navigation collapses so all navigation links remain easy to use.

## Publish with GitHub Pages

1. Create a GitHub repository and upload **these static files**, with `index.html` at the top level (not inside another folder).
2. Include every HTML page, the `images` folder, and `style.css`. Commit the files to the `main` branch.
3. Open the repository's **Settings**.
4. Select **Pages** in the sidebar.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose the **main** branch and **/ (root)** folder, then click **Save**.
7. Wait for deployment to finish. GitHub shows the website link in the Pages settings.

Relative asset paths allow this site to work at both a user domain and a repository subpath. GitHub Pages publishes the static files directly; no local build command is needed.

## Accessibility and layout

The site includes semantic landmarks, image-placeholder labels, descriptive image examples, an orange keyboard focus outline, skip links, current-page navigation labels, and reduced-motion support. It starts with a one-column mobile layout and changes at 600px, 900px, and 1100px.
