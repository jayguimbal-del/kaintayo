# KA!NTAYO — Filipino Recipes & Cooking Stories

A responsive, static website starter for a Filipino recipe collection.

## Features included
- Search recipes by dish name and ingredients
- Category filters
- English, Filipino/Tagalog, and Spanish interface and sample recipe content
- Recipe cards with pronunciation, background/history, ingredients, and step-by-step method
- Browser text-to-speech for dish pronunciation and cooking steps
- Cooking mode with previous/next/repeat, pause/resume, and auto-read
- Ingredient checklist and serving-size adjustment
- Save/favorite recipes using browser local storage
- Responsive mobile and desktop layout

## Run locally
Open `index.html` in a modern browser. For best results, use a local development server (for example, VS Code Live Server).

## Publish with GitHub Pages
1. Sign in to GitHub and create a new **public** repository named `kaintayo`.
2. Upload `index.html`, `styles.css`, `recipes.js`, and `app.js` to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for GitHub Pages to publish. Your site will appear at `https://YOUR-USERNAME.github.io/kaintayo/`.

## Add a recipe
Open `recipes.js` and add another object inside `RECIPES`. Follow the existing recipe structure:
- `id`, `name`, `category`, `region`, `pronunciation`, `time`, `servings`, `image`
- `description`, `history`
- `ingredients`: quantity, unit, and translated ingredient name
- `steps`: one translated instruction per step

Supported category values: `main`, `soup`, `snack`, `dessert`.

## Important notes
- The included voice guide uses the browser's Web Speech API (device/browser text-to-speech). It is not yet a generative AI assistant. Voice availability and pronunciation quality depend on installed browser voices; Filipino voice support varies by device.
- This first version stores favorites in the visitor's browser, not in a shared online database. The recipe collection is currently stored in `recipes.js`. To let an admin add/edit recipes online and synchronize them across devices, connect a backend such as Supabase or Firebase in a later version.
- Recipe histories and methods are starter editorial content. Regional food origins and household recipes can be debated or vary; verify details with local sources and family/community contributors before presenting them as definitive.
- Recipe photos load from remote Unsplash image URLs and require an internet connection.
- This project is a front-end starter, not a food safety or professional culinary certification resource.
KA!NTAYO website deployment refresh.