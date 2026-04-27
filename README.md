# VibeStartup
# 🚀 Website Starter (Cloudflare Pages + GitHub)

This setup lets you:

* Edit your website locally
* Preview changes instantly
* Publish globally with one command
* Run everything for **$0**

---

# 1. Accounts Required

Create accounts with:

* GitHub
* Cloudflare

---

# 2. Tools to Install

Install:

* **VS Code**
* **Git**
* **Python 3** (already installed on most Macs)

Optional (recommended inside VS Code):

* GitHub Copilot / Claude / Gemini extension

---

# 3. One-Time Setup (Domain + Hosting)

## Step 1 — Add your domain to Cloudflare

1. Log into Cloudflare
2. Click **"Add a site"**
3. Enter your domain (e.g. `mygolfsite.com`)
4. Select **Free plan**

---

## Step 2 — Update nameservers (IMPORTANT)

Cloudflare will show 2 nameservers like:

```text
ns1.cloudflare.com  
ns2.cloudflare.com
```

Go to your domain provider (e.g. GoDaddy, Namecheap):

* Find **Nameservers**
* Replace existing ones with Cloudflare’s
* Save

⏱ This can take a few minutes to a few hours to activate.

---

## Step 3 — Connect your site (Cloudflare Pages)

1. In Cloudflare dashboard:

   * Go to **Pages**
   * Click **Create project**
   * Connect your GitHub repo

2. Build settings:

```text
Framework preset: None
Build command: (leave empty)
Output folder: /
```

3. Deploy

---

## Step 4 — Attach your domain

1. In Pages project:

   * Go to **Custom domains**
   * Click **Add domain**
   * Enter your domain (e.g. `mygolfsite.com`)

2. Cloudflare will automatically:

   * Configure DNS
   * Enable HTTPS

✅ Your site is now live

---

# 4. Local Development (your computer)

## Step 1 — Clone the project

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
```

---

## Step 2 — Run local server

```bash
python3 -m http.server 8000
```

Open in browser:

```text
http://localhost:8000
```

---

# 5. Editing the Site

You should only edit:

```text
HTML files (text/content)
data/*.json (structured data)
images
```

Avoid editing:

```text
functions/
scripts
config files
```

---

# 6. Your Daily Workflow

## 1. Start local preview

```bash
python3 -m http.server 8000
```

---

## 2. Make changes

* Edit files in VS Code
* Use AI tools to help write content

---

## 3. Preview

Refresh your browser:

```text
http://localhost:8000
```

---

## 4. Publish changes

```bash
git add .
git commit -m "Update website"
git push
```

---

## 5. Done 🎉

Cloudflare will automatically:

```text
Deploy → Update → Go live
```

---

# 7. Example Data (JSON)

Example file: `data/lessons.json`

```json
{
  "lessons": [
    { "type": "Beginner", "price": 80 },
    { "type": "Performance", "price": 150 }
  ]
}
```

---

# 8. Common Issues

### Site not updating?

* Wait 1–2 minutes after pushing
* Check Cloudflare Pages → Deployments

### JSON broken?

* Make sure commas and quotes are correct

### Domain not working?

* Check nameservers are set correctly
* Wait for DNS to propagate

---

# 9. Rules (Important)

### ✅ Do

* Edit content
* Preview before publishing
* Commit often

### ❌ Don’t

* Delete files you don’t understand
* Rename folders
* Edit system/config files

---

# 10. Summary

```text
Edit locally → Preview → Push → Live site updates
```

No servers. No maintenance. Fully free.

---
