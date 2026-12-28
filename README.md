# New-Year-Count-Down

New Year event wish wall. GitHub Pages serves `index.html` as the site entry point; the display wall keeps its 3120 × 208 (15:1) resolution.

## Enable phone-to-PC wish sync

The page uses Firebase Authentication (anonymous sign-in) and Cloud Firestore to share wishes between devices. `index.html` contains the Firebase web app config. This client config is public; do not put service-account credentials in the page.

Enable **Anonymous** under Firebase Authentication → Sign-in method, create a Firestore database, and deploy these Firestore rules:

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /wish-wall/{appId}/wishes/{wishId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null
        && request.resource.data.keys().hasOnly([
          'id', 'message', 'author', 'shape', 'template', 'font', 'createdAt'
        ])
        && request.resource.data.id == wishId
        && request.resource.data.message is string
        && request.resource.data.message.size() > 0
        && request.resource.data.message.size() <= 500
        && request.resource.data.author is string
        && request.resource.data.author.size() <= 32
        && request.resource.data.shape is string
        && request.resource.data.template is string
        && request.resource.data.font is string
        && request.resource.data.createdAt is int;
      allow update, delete: if false;
    }
  }
}
```

After publishing the page, open the same site on the phone and PC. Wishes are added to Firestore and appear on the PC wall in real time. If Firebase is not configured, the page remains usable locally and marks wishes as device-only instead of implying they were shared.
