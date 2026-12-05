GADGET STORE - PHASE 1 CUSTOMER ACCOUNT & REVIEW FIX

This patch contains only six updated files. It does not include environment files, Firebase credentials, node_modules, build output, or unrelated project files.

Changes:
1. Explicitly set Firebase Authentication persistence to browserLocalPersistence during customer login and registration.
2. After successful registration and profile creation, open the Customer Account instead of sending the newly authenticated customer back to the login screen.
3. Do not sign out a customer when that customer accidentally visits the Admin Orders route. The route redirects non-admin users to the admin login page without destroying their customer session.
4. Add a Write a Review link beside each item in a Delivered order in Customer Account.
5. On Product Details, read the selected Delivered order from the signed-in customer's account, verify the product is part of that order, and prefill order number and phone number.
6. Review API requires a valid signed-in account token for orders linked to a customer account and verifies that the token UID owns that order. Legacy guest orders retain the existing order-number + phone verification.

IMPORTANT:
- Make a fresh backup of D:\MyBusiness\gadget-store before applying.
- Extract this ZIP into D:\MyBusiness\gadget-store and allow overwrite of the six listed files.
- Do not delete or replace any other files.
- Then run:
  cd D:\MyBusiness\gadget-store
  npm.cmd run build
- If build passes, run npm.cmd run dev and test registration/login, navigating to /admin/orders while signed in as a customer (the customer must remain signed in), and the Delivered Order > Write a Review flow.

Limitations:
- This patch was reviewed against the uploaded source ZIP. A full Next.js build could not be run in the audit environment because project dependencies are not installed here. Your local build is required before runtime testing.
- Only orders placed while the customer is signed in are linked to that account. Historical guest orders are not automatically attached to an account because phone number alone is not a secure identity proof.
