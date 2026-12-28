# New-Year-Count-Down
New Year Event Site

## Live wish wall setup

The site uses Firebase Authentication and Cloud Firestore to share wishes between
phones and the PC display. In the Firebase project configured in `index.html`:

1. Create a Cloud Firestore database.
2. Enable **Anonymous** sign-in under Authentication providers.
3. Publish the rules in [`firestore.rules`](firestore.rules).
4. Deploy the site from the repository root so `index.html` is served as the homepage.

Phone and PC clients share wishes in the `new-year-2027` room. The display retains
the existing 3120:208 aspect ratio while fitting the available screen.
