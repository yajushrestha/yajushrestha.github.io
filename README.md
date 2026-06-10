# Jekyll Portfolio Template

A clean, responsive single-page portfolio built with Jekyll and designed for GitHub Pages user sites (`username.github.io`).

## Quick Start

### 1. Create the GitHub repository

Create a new repository named **`yourusername.github.io`** (replace `yourusername` with your GitHub username). This naming convention is required for a user site to be served at the root URL.

### 2. Push this template

```bash
git init
git add .
git commit -m "Initial portfolio template"
git branch -M main
git remote add origin https://github.com/yourusername/yourusername.github.io.git
git push -u origin main
```

Your site will be live at `https://yourusername.github.io` within a minute or two.

### 3. Customize your content

Edit these files to make the site yours:

| File | What to change |
|------|----------------|
| `_config.yml` | Name, tagline, bio, email, social links, site URL |
| `_data/projects.yml` | Your projects (title, description, tech, links) |
| `_data/skills.yml` | Your skill categories and items |
| `assets/images/` | Add your avatar and project screenshots |

## Local Development

Requires [Ruby](https://www.ruby-lang.org/en/downloads/) (2.7+) and [Bundler](https://bundler.io/).

```bash
bundle install
bundle exec jekyll serve
```

Open [http://localhost:4000](http://localhost:4000) to preview changes. Jekyll will rebuild automatically when you save files.

## Project Structure

```
├── _config.yml          Site settings and social links
├── _data/
│   ├── projects.yml     Project cards
│   └── skills.yml       Skill groups
├── _includes/           Reusable HTML partials
├── _layouts/            Page layouts
├── assets/
│   ├── css/main.scss    All styles
│   └── images/          Avatar and project images
└── index.html           Homepage (assembles all sections)
```

## Adding a Project

Add an entry to `_data/projects.yml`:

```yaml
- title: My New Project
  description: A brief description of what it does.
  tech:
    - React
    - Node.js
  image: /assets/images/my-project.jpg
  live_url: https://myproject.com
  repo_url: https://github.com/yourusername/my-project
```

## Adding Skills

Edit `_data/skills.yml`:

```yaml
- category: Languages
  items:
    - Python
    - Rust
```

## Custom Domain (Optional)

1. Add a `CNAME` file to the repo root containing your domain (e.g. `www.yourdomain.com`).
2. Configure DNS with your domain provider pointing to GitHub Pages.
3. Enable the custom domain in your repo's **Settings → Pages**.

See [GitHub's custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site) for details.

## License

Free to use and modify for your personal portfolio.
