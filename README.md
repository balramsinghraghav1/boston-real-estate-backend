
# Boston Real Estate - Backend (Security Rules)

This repository contains the Firestore security rules and configuration for the `boston-real` Firebase project.

Files:
- firestore.rules  -- main Firestore security rules
- firebase.json    -- config used by Firebase CLI to deploy rules

Deploy:
1. Install Firebase CLI and authenticate (`firebase login`)
2. Set project: `firebase use --add boston-real`
3. Deploy rules: `firebase deploy --only firestore:rules`
