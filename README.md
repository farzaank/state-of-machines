# State of Machines

The State of Machines landing page, covering AI policy, safety, security, data centers, and public life.

## Source

`index.html` contains the complete site: HTML, CSS, JavaScript, and inline SVG illustrations. It has no package dependencies, external fonts, or build step.

The page includes About, Blog, Podcast, and Contact sections. Blog previews and the podcast are marked as coming soon. Contact and follow links point to Instagram at @joinbeaker.

## Preview locally

Open `index.html` directly in your browser, or serve this directory:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then visit http://localhost:8000.

## Edit

Edit `index.html` in your editor. Styles are in the `<style>` element and interaction code is in the `<script>` element. All artwork is inline SVG.

Before using your custom domain, change the `og:url` meta tag from the current ChatGPT Site address to your preferred HTTPS domain.

## Self-host and connect a domain

1. Serve this directory as a static website, with `index.html` at the document root. No build command or backend is required.
2. Add your exact domain in your hosting provider's custom domain settings.
3. At your domain registrar or DNS provider, add the DNS records specified by the host. Use their exact values; do not copy DNS values from a different host.
4. Enable HTTPS and verify both the root domain and `www` if you want both addresses.

The current hosted copy is https://state-of-machines.zan-k.chatgpt.site. Deploying this copy elsewhere does not change that publication.

## Publish this repository to GitHub

After extracting the archive, this folder already contains an initialized Git repository and a `main` branch. With GitHub CLI installed and signed in:

```sh
gh auth login
gh repo create state-of-machines --private --source=. --remote=origin --push
```

The command creates a private repository. Use `--public` instead if you want the source public. If that name is already taken in your account, choose a different repository name.

You can also create an empty repository on your Git hosting service and follow its instructions to add the remote and push the existing `main` branch. Do not initialize the remote with another README.

## Restore from the Git bundle

The companion bundle contains the complete committed repository and can be cloned offline:

```sh
git clone state-of-machines.bundle state-of-machines
cd state-of-machines
git remote remove origin
```

You can then add your own Git host as `origin` and push `main`.
