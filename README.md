# Drew Bantan | Portfolio

My personal portfolio website, built with ([Repository](https://github.com/Tlrnce/Portfolio)) and hosted on GitHub Pages.

🌐 **Live site:** https://GITHUB_USERNAME.github.io

## About Me

I'm a 2nd-year BS Computer Engineering student at Lyceum of the Philippines University – Davao, from Mawab, Davao de Oro. I enjoy building things from the ground up, from configuring networks and working with hardware to hosting and modding game servers.

📧 drwjstnn@gmail.com

## Featured Projects

- **AlgoLens:** An interactive data structures and algorithms visualizer built with Python and Flet. I served as QA Lead. ([Repository](https://github.com/P1tch-Black/Algo_Visualizer))
- **LuminosShaders:** A Minecraft shader pack I'm building from scratch to learn real-time graphics and rendering.

## Project Structure

```
├── _config.yml      # Site title, URL and theme settings
├── _data/bio.json   # My profile, education, skills and interests
├── projects/        # One Markdown file per project
├── essays/          # One Markdown file per essay
├── img/             # Profile and project images
├── index.html       # Home page
└── resume.html      # Resume page
```

## Updating the Site

- **Edit my info:** change `_data/bio.json`.
- **Add a project:** create a new `.md` file in `projects/` (copy an existing one as a starting point).
- **Add an essay:** create a new `.md` file in `essays/`.

Commit and push to `main`, and GitHub Pages rebuilds the site automatically within a few minutes.

## Running Locally (Optional)

Requires Ruby and Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000 in your browser.

## Credits

Based on the [TechFolios](https://techfolios.github.io/) template, adapted from [philipmjohnson.github.io](https://github.com/philipmjohnson/philipmjohnson.github.io). See `LICENSE.md`.
