# Web Dev Practice 網頁開發練習

How to publish a GitHub project as a website with GitHub Pages. 用 GitHub Pages 把 GitHub 專案變成網站。

**Live page 網頁版：<https://abrahamkong.github.io/web-dev-practice/>** (this repo is published with the steps below 這個 repo 本身就是照下面的步驟發布的)

## 1. Requirements 需求條件

- **The repo must be public 要是公開的 repo**: on the free plan, only public repos can use GitHub Pages.
- **An `index.html`**: at the top of the repo or in a `docs` folder; it is the home page.
- Plain HTML/CSS/JavaScript works as is. Frameworks like React, Vue or Vite need a build first (step 5).

## 2. Method 1: on the GitHub website 方法一：在 GitHub 網站上設定

1. Open the repo, then **Settings** → **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch `main` and folder `/ (root)` (or `/docs`), then **Save**.
4. After 1-2 minutes, refresh: the address appears at the top, `https://帳號.github.io/repo名稱/`.

## 3. Method 2: in the terminal 方法二：用終端機

Install the [GitHub CLI](https://cli.github.com/) and sign in with `gh auth login`, then in the project folder:

```sh
git init -b main
git add -A
git commit -m "First commit"

gh repo create 專案名稱 --public --source . --push
gh api -X POST repos/帳號/專案名稱/pages -f "source[branch]=main" -f "source[path]=/"
gh api repos/帳號/專案名稱/pages --jq .html_url
```

The second `gh api` turns Pages on; the third prints the address.

## 4. Updating the site 之後更新網站

Push to `main` and GitHub redeploys automatically, usually within 1-2 minutes. 推上 `main` 就會自動更新。

```sh
git add -A
git commit -m "Update"
git push
```

If the change doesn't show, force-reload with `⌘ ⇧ R` (Windows: `Ctrl ⇧ R`).

## 5. Projects that need a build 需要建置的專案

For React, Vue, Vite and the like: in **Settings → Pages**, set **Source** to **GitHub Actions**, then add a workflow. Every push then builds and deploys. A Vite example, `.github/workflows/deploy.yml`:

```yaml
name: Deploy
on:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist
      - uses: actions/deploy-pages@v4
```

For Vite, also set `base: "/repo名稱/"` in `vite.config.js` so asset paths work.

## 6. Custom domain 自訂網域 (optional 可選)

1. **Buy a domain 買網域** from Cloudflare Registrar, Porkbun or Namecheap (about US$10-20 a year).
2. **Add DNS records 設定 DNS** at the registrar (no repo name in the values):

   | Apex, e.g. `myproject.dev` | Name | Value |
   |---|---|---|
   | A | @ | `185.199.108.153` |
   | A | @ | `185.199.109.153` |
   | A | @ | `185.199.110.153` |
   | A | @ | `185.199.111.153` |
   | CNAME | www | `帳號.github.io` |

   | Subdomain, e.g. `app.yourname.com` | Name | Value |
   |---|---|---|
   | CNAME | app | `帳號.github.io` |

3. **Set it on GitHub 在 GitHub 設定**: repo **Settings → Pages → Custom domain**, enter the domain, **Save**, and wait for the DNS check.
4. **Tick Enforce HTTPS 勾選 Enforce HTTPS**: camera, microphone and location only work over HTTPS.
5. **Verify the domain 驗證網域 (recommended)**: in your account's **Settings → Pages**, add the domain and the TXT record it gives you, so nobody else can use it.

The old `帳號.github.io/repo名稱` address then redirects to the new domain.

## 7. Pitfalls 注意事項

- **Relative paths 用相對路徑**: project sites live under `/repo名稱/`, so write `style.css`, not `/style.css`.
- **HTTPS-only features 只能在 HTTPS 用的功能**: camera, microphone and location need HTTPS. Pages provides it; test locally on `localhost`, e.g. `python3 -m http.server 8000`.
- **Public means public 公開就是所有人都看得到**: check there are no passwords, API keys or personal data before pushing.
- **Limits 使用限制**: keep the site under about 1 GB and around 100 GB of traffic a month; Pages isn't meant for commercial sites.

## Cost 費用

**US$0** for hosting, HTTPS and automatic deploys. A custom domain is about US$10-20 a year. 網站空間免費，只有自訂網域要付費。
