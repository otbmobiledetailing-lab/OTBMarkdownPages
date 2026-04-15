{
  "baseUrl": "https://otbmobiledetailing.com",
  "pages": [
    "/",
    "/services",
    "/services/quick-detail",
    "/services/base-detail",
    "/services/shine-package",
    "/services/protective-coatings-paint-correction",
    "/gallery",
    "/our-story",
    "/contact-us",
    "/book-appointment"
  ],
  "outputDir": "mirrors"
}
import fs from "fs";
import path from "path";
import TurndownService from "turndown";
import fetch from "node-fetch";
import { JSDOM } from "jsdom";

const config = JSON.parse(
  fs.readFileSync(new URL("./mirror.config.json", import.meta.url))
);

const turndown = new TurndownService({
  headingStyle: "atx",
  codeBlockStyle: "fenced"
});

async function fetchAndConvert(url) {
  try {
    const res = await fetch(url, {
      headers: {
        "User-Agent": "Mozilla/5.0 (Markdown Mirror Bot)"
      }
    });

    const html = await res.text();
    const dom = new JSDOM(html);

    const document = dom.window.document;

    // Remove noisy Squarespace elements
    const removeSelectors = [
      "nav",
      "footer",
      "script",
      "style",
      ".header",
      ".footer",
      ".menu",
      ".mobile-menu",
      ".site-header",
      ".site-footer",
      ".booking-widget"
    ];

    removeSelectors.forEach((sel) => {
      document.querySelectorAll(sel).forEach((el) => el.remove());
    });

    // Better Squarespace fallback structure
    const main =
      document.querySelector("main") ||
      document.querySelector("article") ||
      document.querySelector(".page-section") ||
      document.body;

    return turndown.turndown(main.innerHTML || "");
  } catch (err) {
    console.error("Error fetching:", url, err.message);
    return `# Error loading ${url}`;
  }
}

async function run() {
  const outDir = path.resolve("mirrors");
  fs.mkdirSync(outDir, { recursive: true });

  for (const page of config.pages) {
    const url = config.baseUrl + page;

    console.log("Processing:", url);

    const md = await fetchAndConvert(url);

    const filename =
      page === "/"
        ? "index.md"
        : page.replace(/^\//, "").replace(/\//g, "-") + ".md";

    fs.writeFileSync(path.join(outDir, filename), md, "utf8");
  }

  console.log("✅ Markdown mirrors generated successfully");
}

run();
name: Generate Markdown Mirrors

on:
  push:
    branches: ["main"]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install dependencies
        run: npm install jsdom turndown node-fetch

      - name: Generate Markdown mirrors
        run: node generate-mirrors.js

      - name: Commit and push changes
        run: |
          git config user.name "github-actions"
          git config user.email "github-actions@github.com"
          git add mirrors

          if git diff --cached --quiet; then
            echo "No changes to commit"
          else
            git commit -m "Update Markdown mirrors"
            git push
          fi
          your-repo/
│
├── mirrors/
│   ├── index.md
│   ├── services.md
│   ├── services-quick-detail.md
│   ├── services-base-detail.md
│   ├── services-shine-package.md
│   ├── services-protective-coatings-paint-correction.md
│   ├── gallery.md
│   ├── our-story.md
│   ├── contact-us.md
│   └── book-appointment.md
│
├── mirror.config.json
├── generate-mirrors.js
└── .github/workflows/generate-mirrors.yml
