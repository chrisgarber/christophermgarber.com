# Christopher M. Garber

Personal site served directly from the root of `master` by GitHub Pages. Edit `index.html` for the homepage, `404.html` for the error page, and `styles.css` for styling. There is no package install or build step.

The custom domain is `www.christophermgarber.com`. GitHub Pages reads `CNAME` and serves the files as written because `.nojekyll` is present.

## Browser security

Both pages use a Content Security Policy that denies all resource types by default and permits same-origin stylesheets. They also set `no-referrer`. If you change the policy, keep it ahead of resource links in both HTML files. Page-level CSP cannot set `frame-ancestors`. A host or proxy that supports custom HTTP response headers is required to set it.

GitHub Pages manages HTTPS enforcement under **Settings → Pages**. GitHub account-level domain verification uses a DNS TXT record. See [GitHub’s domain verification instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages).
