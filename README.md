# Website Maintenance Guide

Wengang Mao's academic website is a static site hosted on GitHub Pages. The pages, styles, scripts and teaching files are served directly from the `main` branch. Routine content changes require a browser or text editor.

[Live website](https://wangshuaiia.github.io/wengang-mao-homepage/) · [Source repository](https://github.com/Wangshuaiia/wengang-mao-homepage) · [FMMS050 course portal](https://wangshuaiia.github.io/wengang-mao-homepage/courses/fmms050/) · [Deployment status](https://github.com/Wangshuaiia/wengang-mao-homepage/actions)

- [Start from a ZIP or Git checkout](#start-from-a-zip-or-git-checkout)
- [Repository ownership and access](#repository-ownership-and-access)
- [Find and edit website files](#find-and-edit-website-files)
- [Add or update a publication](#add-or-update-a-publication)
- [Maintain FMMS050 materials](#maintain-fmms050-materials)
- [External resources](#external-resources)
- [Publish, verify and roll back](#publish-verify-and-roll-back)
- [Prepare a handover archive](#prepare-a-handover-archive)
- [Custom domain (wengangmao.com)](#custom-domain-wengangmaocom)

## Start from a ZIP or Git checkout

1. **From a handover ZIP:** Extract it to a new folder. Open a terminal in the folder containing `index.html`. The top-level directory may be nested inside the extraction folder.
2. **From Git:** Clone the current repository and enter its folder. After a transfer, use the repository URL shown under **Code** on GitHub.

   ```sh
   git clone https://github.com/Wangshuaiia/wengang-mao-homepage.git
   cd wengang-mao-homepage
   ```

3. Start a local server with Python 3 and visit [http://localhost:8000/](http://localhost:8000/). On Windows, use `py -3` if `python3` is unavailable. Press **Ctrl+C** in the terminal to stop the server.

   ```sh
   python3 -m http.server 8000 --bind 127.0.0.1
   ```

4. Open **Courses**, select **FMMS050**, and try a local PDF or notebook download. Use this same local server when previewing changes. Equations, the map and resources hosted elsewhere require an internet connection.

## Repository ownership and access

| What | Where it is maintained |
| --- | --- |
| Source and production publishing | The `main` branch of `Wangshuaiia/wengang-mao-homepage` is the current source of truth. GitHub Pages publishes from the root of `main`. |
| Routine edits | An account with write access can upload and edit content. The repository owner can invite Professor Mao's GitHub account from **Settings → Collaborators → Add people**. He can edit after accepting. |
| Repository transfer and Pages settings | The repository owner or an administrator manages GitHub settings. See [the custom domain section](#custom-domain-wengangmaocom) for the planned move to `wengangmao`. |
| Domain and DNS | The domain administrator manages `wengangmao.com` at its DNS provider. Preserve account access, the verification record, and a record of the working DNS values. |
| Separate VPS | The VPS has an independent deployment. Updates to GitHub Pages are published through GitHub, while the VPS copy is updated by its administrator. |

After a repository transfer, use the new repository for edits and update any local Git remote and bookmarked deployment links. [GitHub collaborator instructions](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository)

## Find and edit website files

| What to update | File or directory |
| --- | --- |
| Homepage, biography, research topics, academic service and contact information | [`index.html`](index.html). Find the existing text or the IDs `research`, `academic-service` and `location`. |
| Publications, search and filters | [`publications.html`](publications.html). Records are stored in the HTML under `id="bibliography"`. |
| Course descriptions, syllabi and course links | [`teaching.html`](teaching.html). The navigation calls this page **Courses**. Find the card by its course code. |
| Join Us text | [`join-us.html`](join-us.html). Search for the section heading. |
| FMMS050 lecture directory, search and download links | [`courses/fmms050/index.html`](courses/fmms050/index.html). Search for the part or lecture title. |
| FMMS050 notes, slides, notebooks and data | [`courses/fmms050/contents/`](courses/fmms050/contents/). Online notes are the `.html` files next to their source `.md` files. |
| FMMS050 styles and generated figures | [`courses/fmms050/course.css`](courses/fmms050/course.css) and [`courses/fmms050/rendered-assets/`](courses/fmms050/rendered-assets/). Main-site styles and some images are embedded in their HTML. |
| Existing lecture download | [`slides/`](slides/). The archived inaugural lecture PDF remains available at its original direct link. |
| Static deployment marker | [`.nojekyll`](.nojekyll). Keep this hidden file at the repository root so Pages serves the files as supplied. |

For a small edit, open the file in GitHub and click the pencil icon. Find the text, preview the diff, and choose **Commit changes**. For related changes such as a PDF and the HTML that links to it, commit both to one working branch and merge them together. Keep relative links and filename capitalization consistent, especially when editing a page inside a course subfolder.

## Add or update a publication

1. Open `publications.html` and find `id="bibliography"`. Find the correct year section or copy a `section.year-group` for a new year. Update both `data-year` and its heading, and add an option for that year under `<select id="year">`. Keep years in descending order.
2. Copy one existing publication entry into the year's ordered list. Set a unique ID, update the title, author list, venue and source link, and use the exact same wording for `data-kind` and the visible type label. If introducing a genuinely new type, add a matching option under `<select id="kind">`.
3. Put the bare identifier in `data-doi` and the URL in the DOI link. Use `data-doi=""` and omit the DOI link when a DOI is unavailable. Add **Open PDF** only when a public full-text link exists. Update any link accessibility labels to include the new title. If the total number of entries changes, update the initial count in `id="result-count"` for visitors viewing the page without JavaScript.
4. Save, preview, and search for the new title. Test the year and type filters, clear them again, and open the title, DOI and PDF links you changed.

Example entry to adapt. Replace the sample values and URLs with the real publication details.

```html
<li class="publication" id="publication-example"
    data-kind="Journal article" data-doi="10.xxxx/example">
  <div>
    <p class="kind">Journal article</p>
    <h3><a href="https://doi.org/10.xxxx/example">Example article title</a></h3>
    <p class="authors">First Author, Wengang Mao</p>
    <div class="record-meta">
      <span class="venue">Journal Name. Vol. 12, pp. 1–10</span>
      <span class="record-links">
        <a href="https://doi.org/10.xxxx/example"
           aria-label="DOI for Example article title">DOI</a>
      </span>
    </div>
  </div>
</li>
```

## Maintain FMMS050 materials

The **Courses** page links to the FMMS050 portal from both the title and **Course materials**. The portal lists the part, lecture and each available file. Upload the resource and add its visible link in the same change.

### Add a PDF, notebook or dataset to an existing FMMS050 lecture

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

5. **Preview and publish** using [the release checklist](#release-checklist). Open the lecture from the Courses page, then try the new download. When using the portal search, students can find the resource by its visible link text.

Use the same pattern for a notebook or CSV file. Upload any dependencies with the notebook and preserve their relative paths. For example, Lecture 4's `examples.ipynb` expects `data_orsay_2017.mat` in the same folder. The portal links to the [84.5 MB source dataset](https://raw.githubusercontent.com/wengangmao/fmms050/main/contents/P2_regression/tutorials/lecture4/data_orsay_2017.mat).

GitHub's browser uploader accepts up to 25 MiB per file and up to 100 files per upload. For bulk updates, clone the repository or use GitHub Desktop. For very large course files, keep them on an approved public host and link to them. Upload only material approved for public distribution. [GitHub upload limits and instructions](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)

### Edit an online note or add a new lecture

- **Correct an existing note.** Update the visible content within `<article class="note-body">` in its `.html` file. Make the equivalent edit in the adjacent `.md` file if the Markdown download should include the correction. GitHub Pages serves the committed HTML and does not regenerate it when Markdown changes. For new formulas, match the MathJax markup in the existing note and verify the rendering in a browser.
- **Add a new lecture.** Copy a comparable lecture's HTML into the same part folder, update its page title, heading, body and resource links, and add or link to its source note. Copy a lecture row in the corresponding section of the portal index and add the note and downloads there. Add the new title to the portal's **Course topics** menu in the same file. Lecture pages have their own copies of the menu. Update those copies if the new link should also appear when browsing inside notes. If maintaining the upstream Jupyter Book separately, update its table of contents there.
- **Add or replace a notebook preview.** Uploading `.ipynb` makes it downloadable. An online preview is a separate, pre-rendered `.html` file with saved notebook outputs. To update the preview, replace that HTML too and verify its links and images. For a new notebook without a preview, add just the download link.
- **Use relative links.** For example, `lectures/example.pdf` is relative to the current file, while `/lectures/example.pdf` points to the domain root. Match the filename's capitalization exactly so the link works under both GitHub Pages and a custom domain.

## External resources

| Resource | What to expect |
| --- | --- |
| MathJax | FMMS050 notes load MathJax from jsDelivr to display equations. Confirm that formulas render when checking a release. |
| Map, Chalmers course pages, publication DOI and full-text links | These open or load from their respective providers. Check any link you add or change. |
| FMMS050 source ZIP and Lecture 4 MATLAB data | The portal links to the original GitHub repository. The large MATLAB dataset stays external. Save it alongside Lecture 4's `examples.ipynb` so the notebook can find it. |
| Downloadable notebooks | Notebook and companion data files are stored together under the relevant lecture. Online previews show saved outputs. Notebook execution and dependencies are handled locally by the reader. |

The [FMMS050 migration report](FMMS050-MIGRATION-REPORT.md) records the source version, attribution, migrated files and known limitations. Retain the source credits when updating materials.

## Publish, verify and roll back

### Publish an update

1. Work from the latest `main`. For changes spanning multiple files, create a branch, preview the complete change and open a pull request against `main`.
2. Run the checks below locally, then merge the change. GitHub Pages publishes the root of `main`. Open the [Actions tab](https://github.com/Wangshuaiia/wengang-mao-homepage/actions) and check the **pages build and deployment** run for the commit you merged. [GitHub Pages publishing settings](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
3. Once deployment succeeds, repeat the relevant checks on the live site in a private browser window. Share the public page URL with students, such as the Courses page or FMMS050 portal.

### Release checklist

- [ ] The homepage and top navigation open the correct pages on desktop and on a narrow screen.
- [ ] Publications search, year and type filters work, and changed DOI or PDF links open.
- [ ] The FMMS050 title and **Course materials** both open the portal. The edited lecture appears in the right part and is searchable.
- [ ] New or replaced course downloads open. Images and equations display on edited notes, and notebook data paths are intact.
- [ ] The live site shows the expected revision. After a custom-domain change, test the root address, the `www` redirect and a course-material download over HTTPS.

### Troubleshoot and recover

| Symptom | Check or recovery |
| --- | --- |
| Download returns 404 | Check that the file is in `main`. Compare the link with the exact path and capitalization, starting from the folder of the HTML page that contains it. |
| Old content is still visible | Check which commit Actions deployed. After a successful deployment, refresh in a private window. If the build failed, open its log and fix the reported issue on a branch. |
| A published change needs to be reversed | Open the merged pull request and use **Revert** if available, then merge the resulting pull request. For a direct commit, use `git revert <commit-sha>` on a new branch and merge that branch. Verify the fresh deployment. [GitHub pull request rollback instructions](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/reverting-a-pull-request) |
| The custom domain points to the wrong host | Compare the repository's Pages configuration and the public DNS results with the intended values. If a scheduled DNS cutover needs to be reversed, the DNS administrator can restore the recorded previous web records. Verify the old service and HTTPS after propagation. |

## Prepare a handover archive

Use a verified commit to create the handover snapshot. Record the commit SHA, the live URL, and the date alongside the ZIP filename, for example `wengang-mao-website-YYYY-MM-DD-<short-sha>.zip`. GitHub can export a source archive for a specific commit. [GitHub source archive instructions](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives)

Include the four top-level HTML pages, all of `courses/fmms050/` including its CSS, Markdown, notebook previews, images and other teaching resources, the `slides/` directory, `.nojekyll`, this `README.md`, and `FMMS050-MIGRATION-REPORT.md`. The Publications records are in `publications.html`. The FMMS050 source ZIP and large MATLAB dataset remain available through their external links.

Git history stays in the GitHub repository. Pages settings, access roles and DNS settings are managed on their respective platforms. The handover archive contains the deployable files. Reopen it in an empty directory and follow the [local preview steps](#start-from-a-zip-or-git-checkout), then use the release checklist on the extracted copy before sending it.

## Custom domain (wengangmao.com)

This guide assumes the website repository will be owned by the GitHub account `wengangmao`, and that its repository name will remain `wengang-mao-homepage`. Professor Mao needs access to the DNS provider for `wengangmao.com` and admin access to the repository. If the domain already serves another site, schedule the DNS switch for when the replacement is ready. Save the current web DNS records before the cutover so the DNS administrator can restore them if needed.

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
