name: Deploy GitHub Pages

Controls when the action will run. Runs on pushes to the main branch.

on:
push:
branches: [ main ]

Allows you to run this workflow manually from the Actions tab

workflow_dispatch:

Sets permissions granted to the GITHUB_TOKEN for the deployment

permissions:
contents: read
pages: write
id-token: write

Allows one concurrent deployment

concurrency:
cancel-in-progress: true
group: pages

jobs:

Single job to deploy the content

deploy:
environment:
name: github-pages
url: ${{ steps.deployment.outputs.page_url }}
runs-on: ubuntu-latest
steps:
- name: Checkout
uses: actions/checkout@v4
- name: Setup Pages
uses: actions/configure-pages@v5
- name: Upload artifact
uses: actions/upload-pages-artifact@v3
with:
# Upload the entire repository root directory
path: './'
- name: Deploy to GitHub Pages
id: deployment
uses: actions/deploy-pages@v4