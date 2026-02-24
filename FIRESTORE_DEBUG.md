# 🔥 Firestore Connection Issues - Troubleshooting Guide

## ⚠️ Common Issue: "Not getting response from Firestore"

### 🔍 Diagnose the Problem:

1. **Open Browser Console** (F12)
   - Look for errors related to Firestore
   - Common errors:
     - `permission-denied` - Security rules issue
     - `unavailable` - Network/internet issue
     - `unauthenticated` - Not logged in

2. **Test Firestore Connection**
   - Visit: `http://localhost:5175/test-firestore`
   - This page will show detailed connection status

---

## ✅ Solution Steps:

### Step 1: Update Firestore Security Rules

**Go to Firebase Console:**
1. Visit: https://console.firebase.google.com
2. Select project: `peer-support-b919a`
3. Click **Firestore Database** in left menu
4. Click **Rules** tab
5. Replace with the rules from `firestore.rules` file
6. Click **Publish**

**Quick Fix Rules (for testing):**
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

### Step 2: Check Authentication

**Make sure user is logged in:**
```javascript
// In browser console:
console.log(auth.currentUser);
// Should show user email, NOT null
```

If null, login first at `/login`

### Step 3: Verify Firebase Config

Check `src/firebase.js`:
- ✅ API Key matches Firebase Console
- ✅ Project ID: `peer-support-b919a`
- ✅ No duplicate `initializeApp()`

### Step 4: Check Network

**Open Network Tab in DevTools:**
1. Filter: `firestore.googleapis.com`
2. Look for failed requests (red)
3. Click failed request → Check error message

---

## 🧪 Testing Checklist:

### Test 1: Basic Connection
```javascript
import { collection, getDocs } from "firebase/firestore";
import { db } from "./firebase";

const testConnection = async () => {
  try {
    const snapshot = await getDocs(collection(db, "users"));
    console.log("✅ Connected! Users:", snapshot.size);
  } catch (error) {
    console.error("❌ Error:", error.code, error.message);
  }
};
```

### Test 2: Real-time Listener
```javascript
import { onSnapshot, collection } from "firebase/firestore";

const unsubscribe = onSnapshot(
  collection(db, "users"),
  (snapshot) => {
    console.log("✅ Real-time working! Docs:", snapshot.size);
  },
  (error) => {
    console.error("❌ Listener error:", error);
  }
);
```

### Test 3: Write Test
```javascript
import { addDoc, collection } from "firebase/firestore";

const testWrite = async () => {
  try {
    await addDoc(collection(db, "test"), {
      message: "Hello Firestore",
      timestamp: new Date()
    });
    console.log("✅ Write successful!");
  } catch (error) {
    console.error("❌ Write failed:", error.code);
  }
};
```

---

## 🚨 Common Errors & Fixes:

### Error: `Missing or insufficient permissions`
**Cause:** Firestore security rules blocking access  
**Fix:** Update rules in Firebase Console (Step 1)

### Error: `PERMISSION_DENIED`
**Cause:** User not authenticated OR rules too strict  
**Fix:** 
1. Check `auth.currentUser` is not null
2. Update Firestore rules

### Error: `Firestore: UNAVAILABLE`
**Cause:** Network issue or Firestore down  
**Fix:**
1. Check internet connection
2. Visit: https://status.firebase.google.com
3. Try different network/WiFi

### Error: `quota exceeded`
**Cause:** Too many reads/writes (free tier limit)  
**Fix:** Wait 24 hours or upgrade plan

---

## 📊 Debug Tools:

### Browser Console Commands:
```javascript
// Check auth
console.log(auth.currentUser);

// Check Firestore instance
console.log(db);

// Test connection
import { collection, getDocs } from "firebase/firestore";
getDocs(collection(db, "users")).then(s => console.log("Size:", s.size));
```

### Firebase Emulator (for local testing):
```bash
npm install -g firebase-tools
firebase login
firebase init emulators
firebase emulators:start
```

---

## ✅ Final Checklist:

- [ ] User is logged in (`auth.currentUser` exists)
- [ ] Firestore rules published in Firebase Console
- [ ] Internet connection working
- [ ] No errors in browser console
- [ ] Test page works: `/test-firestore`
- [ ] Firebase project ID matches: `peer-support-b919a`

---

## 🆘 Still Not Working?

1. **Visit test page:** http://localhost:5175/test-firestore
2. **Screenshot console errors**
3. **Check Firebase Console → Firestore → Usage tab**
4. **Verify billing enabled** (if needed)

---

## 📝 Quick Test Sequence:

1. Login at `/login`
2. Open console (F12)
3. Visit `/test-firestore`
4. Check connection status
5. If ❌, update Firestore rules
6. If still ❌, check console errors
7. Share error code for specific help
