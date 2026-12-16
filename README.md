# Quillbay

Standalone export of the published v4 English writing assistant. All runtime assets ship in public. No package manager, backend, database or API keys are required.

## Upload to GitHub

1. Extract the ZIP. Open the folder that contains this README.
2. Create an empty repository at https://github.com/new. Choose Private if you want the source restricted. Leave the initial README option unchecked.
3. Select “uploading an existing file” or Add file → Upload files. Drag the entire public folder and the files beside it into the upload window. Keep the detector subfolder inside public. Commit the changes.
4. Check that public/index.html and vercel.json are visible at those paths. Do not upload the ZIP as the site.

## Deploy to Vercel

1. Visit https://vercel.com/new and connect GitHub. Grant access to the repository and choose Import.
2. Leave Root Directory at the repository root. Choose Other for Framework Preset. The configuration serves public directly. Leave install and build commands empty.
3. Choose Deploy. Open the HTTPS deployment and try Analyze text with at least 50 English words. Wait for the detector to load. Try Humanize text and compare the result with the original.
4. A private source repository does not itself protect the deployed website. Review deployment access before sharing. This export has no login page.

## Local preview

From this folder run `py -m http.server 8080 --directory public` on Windows or `python3 -m http.server 8080 --directory public` on macOS or Linux. Open http://localhost:8080. Opening the HTML directly from disk can prevent model loading.

## Maintenance

- public/index.html contains markup and styles. review4.js handles document import, analysis and corrections. natural.js handles rewrites. tools.js bundles browser dependencies and spelling data.
- Keep all five detector/weights00 through weights04 files unchanged. The detector checks the combined SHA-256 before inference. If the detector reports Unavailable, check for missing files and blocked WebAssembly in the browser.
- PDF, OCR and detector assets are included. The first detector load transfers roughly 46 MB. The optional browser language model is device-provided. Without it, rewriting uses local rules.
- Scores can be wrong. Check edits, quotes, measurements and extracted text manually. This export preserves the published app's behavior and limitations.
- Retain licenses.txt and the notices under public/detector when redistributing.
