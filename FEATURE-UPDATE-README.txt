GADGET STORE FEATURE UPDATE

Included improvements:
1. Advanced product search now matches product name, category, brand, and description. Multi-word searches require all entered terms to match.
2. Product suggestions prioritize name matches and in-stock products.
3. Product catalog filters now include minimum and maximum price, brand, minimum rating, and stock availability.
4. Sorting includes recommended, price ascending/descending, newest, and top rated.
5. Product details now avoid showing a fabricated 4.8 rating when a product has no stored rating. Related products exclude out-of-stock items and are ordered by rating.
6. Responsive styling added for the expanded filter toolbar.

Modified files:
- app/page.tsx
- app/home.css
- app/product/[id]/page.tsx

Installation:
1. Back up your current project first.
2. Extract this ZIP to a temporary folder.
3. Copy the extracted project files into D:\MyBusiness\gadget-store, replacing matching files.
4. Keep your existing .env.local file. It is not included in this ZIP.
5. Run: npm.cmd run build

This package does not include node_modules, .next, .git, environment files, or historical backup files.

Validation note:
The two modified TSX files passed TypeScript transpilation syntax checks in the packaging environment. A full Next.js build was not run here because project dependencies are not installed in this environment. Run the production build on your Windows project before relying on the changes.
