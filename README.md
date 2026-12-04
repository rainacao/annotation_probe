# Annotation Probe

A [reVISit](https://revisit.dev) study that shows data-visualization literacy questions (Mini-VLAT, VLAT, CALVI). Participants answer each chart's question and can draw on the chart. Before each chart, a fixation cross records a pupil baseline. A NASA-TLX workload survey can follow each chart.

## Try it online

**https://rainacao.github.io/annotation_probe/**

The hosted copy is a test/example version. Nothing is sent to a server. Responses stay in your own browser, and at the end of a study they are downloaded to your device as a participant JSON file. Clearing the browser's site data deletes them.

To open a study directly:

| Study | Link |
| --- | --- |
| Mini-VLAT Annotation Study | https://rainacao.github.io/annotation_probe/vlat-graphs |
| CALVI Annotation Study | https://rainacao.github.io/annotation_probe/calvi-annotation |
| VLAT Line and Area Annotation Study | https://rainacao.github.io/annotation_probe/vlat-line-area |

## Run it on your computer (from the ZIP download)

### 1. Install the tools (once)

- **Node.js 24.15 or later** (the 24 LTS line). The exact version is in `.nvmrc`. With [nvm](https://github.com/nvm-sh/nvm):
  ```sh
  nvm install
  nvm use
  ```
- **Yarn 1 (classic)**, not npm:
  ```sh
  npm install --global yarn
  ```

### 2. Unzip and set up

1. Unzip the download. The folder is named something like `annotation_probe-main`.
2. Open a terminal in that folder:
   ```sh
   cd path/to/annotation_probe-main
   ```
3. Make the settings file by copying the example:
   ```sh
   cp .env.example .env
   ```
   On Windows (Command Prompt): `copy .env.example .env`
4. Install the dependencies:
   ```sh
   yarn install --frozen-lockfile
   ```

### 3. Start the study

```sh
yarn serve
```

Open **http://localhost:8080** in a browser and pick a study from the list. Stop the server with `Ctrl+C`.

### Run it on a tablet or another device

Other devices need HTTPS, because reVISit uses browser features that only work on secure pages. Plain `http://<your-ip>:8080` will fail with "ReVISit could not load".

```sh
yarn serve:https
```

Find your computer's IP address. On a Mac, run `ipconfig getifaddr en0`. Then open `https://<your-ip>:8443/vlat-graphs` on the tablet. Both devices must be on the same network. Accept the certificate warning once on each device.

## Getting the data

When a participant finishes a study, their responses are downloaded once as a JSON file. On an iPad, look in Files › Downloads. Put the files from every device in one folder, then combine them with the scripts in `scripts/`. These need [uv](https://docs.astral.sh/uv/):

```sh
uv run scripts/combine_participants.py <folder> --out <output-folder>
uv run scripts/render_drawings.py <folder> --out <output-folder>
```

`combine_participants.py` writes CSV tables of participants, trials, and annotation marks. `render_drawings.py` writes each participant's drawings as PNG images over the charts. `SPEC.md` describes every output column, the study designs, and the Pupil Core eye-tracking script (`scripts/pupil_events.py`).

## Publishing to GitHub Pages

The workflow `.github/workflows/deploy-pages.yml` builds the site and publishes it whenever `main` changes. You can also run it by hand from the **Actions** tab (**Deploy to GitHub Pages** → **Run workflow**). It builds with local-storage mode, so the hosted site never collects data centrally.

To set it up once: on GitHub, go to **Settings → Pages**, and under **Build and deployment → Source** choose **GitHub Actions**.

## Other commands

| Command | What it does |
| --- | --- |
| `yarn build` | Builds the static site into `dist/` |
| `yarn lint` | Checks the code style |
| `yarn typecheck` | Checks TypeScript types |
| `yarn unittest` | Runs the unit tests |

Use Yarn for all of these, not npm. `yarn.lock` is the only lockfile.

## License

See `LICENSE`.
