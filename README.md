# probable-octo-parakeet
rules_version = '2'; service cloud.firestore {   match /databases/{database}/documents {     match /artifacts/{appId}/public/data/{collectionName}/{docId} {       allow create: if collectionName in ['measurement_requests', 'orders'];       allow read, update, delete: if false;     }   } }
