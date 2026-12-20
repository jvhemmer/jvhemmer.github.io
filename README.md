# Johann V. Hemmer's website

## Publish and synchronize the CV

The `Sync CV and deploy website` workflow checks `jvhemmer/cv` on `main`
hourly and copies `CV.pdf` to the public website when it changes. Anyone can
read the published PDF.

1. Create a fine-grained GitHub personal access token restricted to
   `jvhemmer/cv` with **Contents: Read-only** permission.
2. In the website repository, open **Settings → Secrets and variables → Actions**
   and add a repository secret named `CV_REPO_TOKEN` containing the token.
3. In **Settings → Pages → Build and deployment**, select **GitHub Actions**.
4. Under **Actions**, open **Sync CV and deploy website** and select **Run workflow**
   to synchronize immediately. Pushes to `main` also deploy the site.

Renew the token before expiration. The workflow needs permission to write to
the website's `main` branch. Branch protection must allow the bot to push the
updated PDF.

## Local setup

### 1. Clone the repository

```bash
git clone https://github.com/jvhemmer/jvhemmer.github.io
cd jvhemmer.github.io
```

### 2. Install dependencies

On Ubuntu or Debian, install Ruby, Bundler, and the native build tools:

```bash
sudo apt update
sudo apt install ruby-full ruby-dev ruby-bundler build-essential zlib1g-dev
```

Install the project's Ruby dependencies locally:

```bash
bundle config set --local path vendor/bundle
bundle install
```

### 3. Start the development server

```bash
bundle exec jekyll serve --host 127.0.0.1 --port 4100 --livereload
```

Open [http://127.0.0.1:4100/](http://127.0.0.1:4100/) in a browser. Keep the
terminal running while viewing the site; press `Ctrl+C` to stop the server.
