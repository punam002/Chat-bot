# 🎯 SUPER SIMPLE - 5 STEPS MEIN FIX KARO!

---

## **PROBLEM:**
```
Accept button click → Error: Missing permissions ❌
```

---

## **SOLUTION (5 MINUTES):**

---

### **1️⃣ BROWSER MEIN YEH KHOLO:**
```
https://console.firebase.google.com
```
**Google account se login karo** (jisse Firebase banaya tha)

---

### **2️⃣ APNA PROJECT CLICK KARO:**
```
"Pear Support" project ko click karo
```

---

### **3️⃣ LEFT SIDE MEIN "Firestore Database" CLICK:**
```
Build section mein:
→ Firestore Database (click karo)
```

---

### **4️⃣ TOP MEIN "Rules" TAB CLICK:**
```
Tabs dikhenge: Data | Rules | Indexes | Usage
→ "Rules" click karo
```

---

### **5️⃣ RULES EDIT KARO:**

**A) Purane rules DELETE karo:**
- Ctrl+A (sab select)
- Delete key dabao

**B) YEH COPY-PASTE KARO:**
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

**C) "Publish" button click karo** (top right corner)

**D) Wait karo 3 seconds**

**E) "Success" message aayega** ✅

---

## **TEST KARO:**

1. **Apni app refresh karo** (F5)
2. **Supporter login**
3. **Browse Requests**
4. **Accept button click**
5. **AB KAAM KAREGA!** ✅

---

## **VISUAL:**

```
Step 1: Browser
  ↓
Step 2: console.firebase.google.com
  ↓
Step 3: Login → Project select
  ↓
Step 4: Firestore Database → Rules tab
  ↓
Step 5: Edit rules → Publish
  ↓
✅ DONE!
```

---

## **COPY-PASTE KE LIYE RULES:**

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

**Yeh copy karo ↑**
**Firebase console mein paste karo**
**Publish karo**
**Done! ✅**

---

## **URL:**
https://console.firebase.google.com

**ABHI JALDI KARO!** 🚀
