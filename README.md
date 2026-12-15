# Wengang Mao — Academic Website

[Public website](https://wangshuaiia.github.io/wengang-mao-homepage/) · [Courses](https://wangshuaiia.github.io/wengang-mao-homepage/teaching.html) · [FMMS050 course materials](https://wangshuaiia.github.io/wengang-mao-homepage/courses/fmms050/) · [Deployment status](https://github.com/Wangshuaiia/wengang-mao-homepage/actions)

GitHub Pages publishes the files at the root of `main`. A merged pull request or a direct commit to `main` triggers deployment. The site is static, so everyday edits and PDF uploads require no build tools. Its public **Courses** page keeps the existing filename `teaching.html`.

## Get editing access

Sign in with your own GitHub account. If you have read-only access, the repository owner can invite your account from **Settings → Collaborators → Add people**. Accept the invitation to upload or edit files in this repository. [GitHub collaborator instructions](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository)

## Find the page to edit

| What to update | Repository file and where to look |
| --- | --- |
| Homepage, biography text, selected research topics and contact details | [`index.html`](index.html). Search for the existing text or the IDs `research`, `academic-service` and `location`. |
| Publications | [`publications.html`](publications.html). Find the year under `id="bibliography"` and use an adjacent publication entry as a template. Give each new entry a unique ID and keep its publication type consistent with the filters. |
| Course descriptions, syllabi and course links | [`teaching.html`](teaching.html). Search for the course code, such as `fmms050`. |
| Join Us text | [`join-us.html`](join-us.html). Search for the section heading you want to update. |
| FMMS050 lecture list, search and download links | [`courses/fmms050/index.html`](courses/fmms050/index.html). Search for the part or lecture title. |
| FMMS050 lecture notes, slides, notebooks and data | [`courses/fmms050/contents/`](courses/fmms050/contents/). Files are organised by part and lecture. Online notes are the `.html` files next to their source `.md` files. |
| FMMS050 layout and colors | [`courses/fmms050/course.css`](courses/fmms050/course.css). |

To edit a page in the browser, open its file on GitHub, click the pencil icon, make the change, then choose **Commit changes**. For several related edits, use the same branch and merge them together so that pages and links update at the same time.

## Add a PDF, notebook or dataset to an existing FMMS050 lecture

1. **Find the lecture** on the portal. Use the existing files to identify the correct folder. Slides are normally in the part's `lectures/` folder. Notebooks and their data belong together under `tutorials/lectureN/`. Project resources are in `contents/PA_assignment/`.
2. **Upload the file**. On GitHub, open the destination folder and choose **Add file → Upload files**. Drag in the files, enter a commit message, and commit to your working branch. Use short filenames such as `lecture-04-gradient-descent-extra.pdf`. If replacing a file, keep its original name and location so its existing download link keeps working.
3. **Add the new download to the portal**. Edit `courses/fmms050/index.html`, find the lecture's `<article class="lecture">`, and paste a new `<li>` inside its existing `<ul class="resources">`. For example, a new slide deck for Lecture 4 could use this link after the file is uploaded.

   ```html
   <li><a href="contents/P2_regression/lectures/lecture-04-gradient-descent-extra.pdf" download>Extra slides on gradient descent (PDF)</a></li>
   ```

4. **Add the same link to the online lecture note**, if you want it available there too. The Lecture 4 note is `courses/fmms050/contents/P2_regression/lecture4-reg-gradient.html`. Its link starts from a different folder.

   ```html
   <li><a href="lectures/lecture-04-gradient-descent-extra.pdf" download>Extra slides on gradient descent (PDF)</a></li>
   ```

5. **Preview and publish** using the steps below. Open the lecture from the Courses page, then try the new download. When using the portal search, students can find the resource by its visible link text.

Use the same pattern for a notebook or CSV file. Upload any dependencies with the notebook and preserve their relative paths. For example, Lecture 4's `examples.ipynb` expects `data_orsay_2017.mat` in the same folder. The portal links to the [84.5 MB source dataset](https://raw.githubusercontent.com/wengangmao/fmms050/main/contents/P2_regression/tutorials/lecture4/data_orsay_2017.mat).

GitHub's browser uploader accepts up to 25 MiB per file and up to 100 files per upload. For bulk updates, clone the repository or use GitHub Desktop. For very large course files, keep them on an approved public host and link to them. Upload only material approved for public distribution. [GitHub upload limits and instructions](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)

## Edit an online note or add a new lecture

- **Correct an existing note.** Update the visible content within `<article class="note-body">` in its `.html` file. Make the equivalent edit in the adjacent `.md` file if the Markdown download should include the correction. GitHub Pages serves the committed HTML and does not regenerate it when Markdown changes. For new formulas, match the MathJax markup in the existing note and verify the rendering in a browser.
- **Add a new lecture.** Copy a comparable lecture's HTML into the same part folder, update its page title, heading, body and resource links, and add or link to its source note. Copy a lecture row in the corresponding section of the portal index and add the note and downloads there. Add the new title to the portal's **Course topics** menu in the same file. Lecture pages have their own copies of the menu. Update those copies if the new link should also appear when browsing inside notes. If maintaining the upstream Jupyter Book separately, update its table of contents there.
- **Add or replace a notebook preview.** Uploading `.ipynb` makes it downloadable. An online preview is a separate, pre-rendered `.html` file with saved notebook outputs. To update the preview, replace that HTML too and verify its links and images. For a new notebook without a preview, add just the download link.
- **Use relative links.** For example, `lectures/example.pdf` is relative to the current file, while `/lectures/example.pdf` points to the domain root. Match the filename's capitalization exactly so the link works under both GitHub Pages and a custom domain.

## Preview, publish and troubleshoot

To preview a local checkout, run these commands from a terminal, then open [http://localhost:8000/](http://localhost:8000/).

```sh
git clone https://github.com/Wangshuaiia/wengang-mao-homepage.git
cd wengang-mao-homepage
python3 -m http.server 8000 --bind 127.0.0.1
```

For a bulk update, start a branch from the latest `main`, add your files, review the changed paths and commit. Push the branch, then open a pull request against `main`. GitHub Desktop can do the same from its interface. After merging, check **pages build and deployment** on the [Actions tab](https://github.com/Wangshuaiia/wengang-mao-homepage/actions). Once it succeeds, visit the [public site](https://wangshuaiia.github.io/wengang-mao-homepage/) and test the changed page and file links. GitHub Pages and the separate VPS have independent deployments. [GitHub Pages publishing settings](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

If a download shows **404**, confirm that the file is committed to `main` and that the link matches the filename, folder and capitalization. If you see an earlier version, check the latest deployment and reload the page. If a change needs to be undone, revert the corresponding commit in a pull request and merge it to publish the correction.

For source attribution, the original directory layout, and materials that are hosted externally, see the [FMMS050 migration report](FMMS050-MIGRATION-REPORT.md).

## Custom domain (wengangmao.com)

This guide assumes the website repository will be owned by the GitHub account `wengangmao`, and that its repository name will remain `wengang-mao-homepage`. Professor Mao needs access to the DNS provider for `wengangmao.com` and admin access to the repository. If the domain already serves another site, schedule the DNS switch for when the replacement is ready.

### 1. Verify the domain in the GitHub account

1. While signed in as `wengangmao`, open the **account Settings → Pages → Add a domain** page. Enter `wengangmao.com`. This step is in the account settings. The repository has a separate Pages settings page.
2. At the DNS provider, add the **TXT** record with the exact name and value shown by GitHub. If the provider appends `wengangmao.com` to short host names, enter only the prefix in its **Name** field. Check the resulting full record name against GitHub's instructions.
3. Return to the account's **Pages** settings and click **Verify**. If the record is still propagating, wait and retry. Keep the TXT record in DNS after verification. [GitHub domain verification instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)

### 2. Transfer the repository and bind the domain

1. If the repository is still owned by `Wangshuaiia`, its current owner can start the transfer from **Repository → Settings → General → Danger Zone → Transfer** and enter `wengangmao` as the new owner. Professor Mao then accepts the GitHub transfer invitation. [GitHub repository transfer instructions](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository)
2. Open the transferred repository, `wengangmao/wengang-mao-homepage`, and check **Settings → Pages**. Confirm that it deploys from **main → / (root)**. If Pages needs to be re-enabled, select that source and save. Before switching DNS, verify the site at the new GitHub Pages project URL, `https://wengangmao.github.io/wengang-mao-homepage/`. The old `wangshuaiia.github.io` project URL is separate from the GitHub repository redirect.
3. In the transferred repository's **Settings → Pages → Custom domain** field, enter `wengangmao.com` and click **Save**. Do this before switching the web DNS records. For this branch-based setup, GitHub creates a root-level `CNAME` file on `main`. Keep that file and pull the new commit before making further local edits. [GitHub custom domain instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

### 3. Point DNS to GitHub Pages

In the DNS provider's dashboard, `@` means the root domain `wengangmao.com`. After saving the custom domain in GitHub, configure these web records.

| Type | Host | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `wengangmao.github.io` |

The `www` target is the new owner's GitHub Pages hostname. Enter it without `https://` or a repository path. When both DNS entries are configured and the custom domain is set to the root, GitHub Pages redirects `www.wengangmao.com` to `wengangmao.com`. Replace old or conflicting website records for `@` and `www`, including obsolete IPv6 records. For IPv6, use GitHub's current `AAAA` values alongside the `A` records. Leave the verification TXT record, mail records and unrelated subdomains in place. [GitHub Pages DNS values and `www` redirects](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site#dns-records-for-your-custom-domain)

### 4. Enable HTTPS and test the site

1. Check that public DNS shows the four expected IP addresses and the correct `www` target.

   ```sh
   dig +short wengangmao.com A
   dig +short www.wengangmao.com CNAME
   ```

2. Return to **Repository → Settings → Pages**. Once GitHub's DNS check passes and the certificate is ready, select **Enforce HTTPS**. DNS propagation and certificate provisioning can take up to 24 hours. [GitHub HTTPS guidance](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https)
3. Open [https://wengangmao.com](https://wengangmao.com) in a private window, then confirm that [https://www.wengangmao.com](https://www.wengangmao.com) redirects to the root domain. Open [Courses](https://wengangmao.com/teaching.html) and the [FMMS050 portal](https://wengangmao.com/courses/fmms050/) and test a course-material download before sharing the new address.
