# PHRI website

Website of Public Health Research Innovators (PHRI), Mwanza, Tanzania.

## What is in this folder

| File or folder | What it is |
|---|---|
| `index.html` | The website itself (one page) |
| `content/` | The parts that change: projects, news, publications, jobs, key figures |
| `images/uploads/` | Photos and PDFs uploaded through the admin page |
| `admin/` | The admin page, at `yoursite/admin/` |
| `netlify.toml` | Settings for Netlify hosting |

## One-time setup of the admin page (about 30 minutes, all free)

1. **Create a GitHub account** at github.com (free). Use an organisational email if you can.
2. **Create a repository** called `phri-website`: click **New repository**, keep it **Public**, and create it.
3. **Upload the files**: on the empty repository page, click **uploading an existing file**, drag in everything from this folder (including the `admin`, `content` and `images` folders), then click **Commit changes**.
4. **Connect Netlify to GitHub**: in Netlify, click **Add new project → Import an existing project → GitHub**, and choose `phri-website`. Leave the build settings empty and click **Deploy**. Then check the site address is `phri-website.netlify.app` under **Project configuration → Change project name**. (`phri.netlify.app` belongs to another site, so PHRI uses `phri-website.netlify.app`.)
5. **Let the admin page log in with GitHub**:
   - On GitHub: **Settings → Developer settings → OAuth Apps → New OAuth App**.
     - Application name: `PHRI website admin`
     - Homepage URL: `https://phri-website.netlify.app`
     - Authorization callback URL: `https://api.netlify.com/auth/done`
     - Click **Register**, then **Generate a new client secret**. Copy the Client ID and the secret.
   - On Netlify: **Project configuration → Access & security → OAuth → Install provider → GitHub**, and paste the Client ID and secret.
6. **Admin settings**: already set to the repository `girlesshaban/phri-website` in `admin/config.yml`. If you ever rename or move the repository, update that line.
7. **Log in** at `https://phri-website.netlify.app/admin/` with **Login with GitHub**.

To let a colleague post updates, add their GitHub account under the repository's **Settings → Collaborators**.

## Everyday use

Open `/admin/`, pick Projects, News and photos, Publications, Careers or Key figures, add or edit an entry, and click **Publish**. The live site updates in about a minute.

- Each **Publish** counts as one deploy on Netlify's free plan (about 15 of the 300 free monthly credits). Prepare several entries, then publish once, rather than publishing after every small change.
- Keep photos under 500 KB (resize on your phone or at squoosh.app before uploading).
- Only post photos of people who agreed to it; record consent in the "Photo consent" field.
- Every key figure needs a source and a year.
