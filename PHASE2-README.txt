GADGET STORE — PHASE 2 PATCH

Included changes:
1. Removes the duplicate Recently Viewed section.
2. Hydrates Homepage Wishlist and Recently Viewed data from localStorage.
3. Adds product search suggestions and fixes newest/maximum-price filtering.
4. Removes the fake 4.8-star fallback and displays stored approved-review aggregates.
5. Adds verified-purchase customer reviews on product pages.
6. Keeps review moderation in the existing Admin Reviews page and refreshes product rating aggregates after moderation.
7. Adds product image galleries and specifications to the product page.
8. Extends Admin Product Management to upload extra gallery images and save specifications as JSON.
9. Adds product JSON-LD structured data and improves site metadata.

APPLY:
- Make a backup of your current project first.
- Extract this ZIP into D:\MyBusiness\gadget-store.
- Allow the 9 included files to overwrite the existing files.
- Do not replace .env.local, node_modules, build-output, or your Firebase configuration.
- Run:
    cd D:\MyBusiness\gadget-store
    npm.cmd run build

ADMIN PRODUCT GALLERY:
- The Main Product Image remains required for new products.
- Additional gallery images can be uploaded using the multiple-file input, or entered as one HTTP/HTTPS URL per line.
- Specifications must be entered as a JSON object, for example:
  {"Color":"Black","Battery":"500 mAh","Connectivity":"Bluetooth 5.3"}

CUSTOMER REVIEWS:
- Customers enter their order number and Bangladesh phone number on the product page.
- The API verifies that the order exists, is Delivered, matches the phone number, and contains the product.
- Each order can submit one review per product.
- Reviews remain Pending until approved by an admin.
- Only approved reviews appear publicly.

NOTES:
- This patch was syntax-parsed, but a full production build could not be run in this environment because npm package installation could not complete (registry DNS/network unavailable). Run the build in the existing Windows project environment before deployment.
- .env.local and credentials are not included.
