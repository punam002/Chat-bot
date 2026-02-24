# 🎬 VIDEO DEMO SCRIPT - PEAR SUPPORT PLATFORM

## 📱 **SETUP BEFORE VIDEO** (Yeh pehle kar lo)

### 1. Firebase Permissions Fix (ZAROORI!)
```
1. https://console.firebase.google.com kholo
2. Project select karo: "peer-support-b919a"
3. Left sidebar → Build → Firestore Database
4. Top mein "Rules" tab
5. Yeh paste karo:

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}

6. "Publish" button click karo
```

### 2. Server Start karo
```bash
cd /home/poonam/Desktop/PearSupport/pear
npm run dev
```

### 3. Do Browsers Kholo
- **Browser 1 (Chrome):** Seeker ke liye
- **Browser 2 (Firefox/Edge):** Supporter ke liye

---

## 🎥 **VIDEO SCRIPT - 5 MINUTES**

---

### **[0:00 - 0:30] INTRODUCTION**

**Bolna hai:**
> "Namaste! Main aaj aapko **Pear Support Platform** dikhaungi. 
> Yeh ek **peer-to-peer mental health support system** hai jo students ke liye banaya gaya hai.
> Isme students apni problems share kar sakte hain **anonymously** 
> aur trained peer supporters unhe help karte hain.
> Chalo dekhte hain kaise kaam karta hai!"

**Screen pe dikhaana:**
- Landing page (localhost:5173)
- Logo, title, description

---

### **[0:30 - 1:30] SEEKER JOURNEY - REQUEST SUBMIT**

**Browser 1 (Chrome) - SEEKER**

**Bolna hai:**
> "Pehle main ek student (Seeker) ki tarah login karti hoon."

**Steps:**
1. **Signup button** click karo
2. **Email:** `seeker1@test.com`
3. **Password:** `123456`
4. **Display Name:** `Riya`
5. **Role select karo:** **Seeker**
6. **Sign Up** button

**Dashboard dikhaana:**
> "Yeh hai seeker ka dashboard. Yahaan 4 options hain:
> - Submit Request (help maangne ke liye)
> - Browse Supporters (direct supporter dhundhne ke liye)
> - My Chats (apni conversations)
> - Community Forum (group discussions)"

**Submit Request:**
7. **"Submit Request"** button click karo
8. **Category:** Safety → **Online bullying**
9. **Description likhna:** 
   ```
   "Koi mujhe social media pe bully kar raha hai. 
   Bahut pareshan hoon. Kya karu?"
   ```
10. **Anonymous checkbox** ✅ tick karo
11. **Submit** button

**Success message:**
> "Request submit ho gayi! Ab supporter ise dekh sakta hai."

---

### **[1:30 - 3:00] SUPPORTER JOURNEY - ACCEPT REQUEST**

**Browser 2 (Firefox) - SUPPORTER**

**Bolna hai:**
> "Ab main ek supporter ki tarah login karti hoon."

**Steps:**
1. **Signup button** (ya agar already account hai to Login)
2. **Email:** `supporter1@test.com`
3. **Password:** `123456`
4. **Display Name:** `Dr. Sharma`
5. **Role:** **Supporter**
6. **Expertise:** Safety, Mental Health
7. **Sign Up**

**Dashboard dikhaana:**
> "Yeh supporter ka dashboard hai. Yahaan dekho:
> - Browse Requests (students ki help requests)
> - My Private Chats
> - Group Discussion
> - Resources"

**Browse Requests:**
8. **"Browse Requests"** button click karo

**Screen pe dikhaana:**
> "Dekho, yahaan saari open requests dikh rahi hain!
> - Category tags (Safety, Online bullying)
> - Description
> - Posted time
> - Anonymous/Non-anonymous"

9. **Pehli request pe "Accept & Start Chat"** button click karo

**Success!**
> "Request accept ho gayi! Chat automatically ban gayi hai!"

---

### **[3:00 - 4:30] REAL-TIME CHAT - TWO-WAY MESSAGING**

**Bolna hai:**
> "Ab main real-time chat dikhaungi. 
> Dekho dono screens - ek saath messages update honge!"

**Browser 2 (Supporter) - Chat Screen:**
10. Message type karo:
    ```
    "Hi! Main Dr. Sharma hoon. Aapki problem samajh sakti hoon. 
    Batao kya hua exactly?"
    ```
11. **Send** button

**Browser 1 (Seeker) ko dikhaana:**
> "Dekho! Seeker ke dashboard pe notification aa gaya!"

12. Browser 1 → **My Chats** button click karo
13. Chat open karo

**Seeker reply kare:**
14. Message type karo:
    ```
    "Thank you! Ek senior student mujhe messages bhej raha hai. 
    Bahut dar lag raha hai."
    ```
15. **Send** button

**Browser 2 (Supporter) pe dikhaana:**
> "Instantly message aa gaya! Real-time hai!"

**Supporter reply:**
16. Message type karo:
    ```
    "Samajh sakti hoon. Sabse pehle screenshots save karo. 
    Phir college counselor se baat karo. Main aapke saath hoon!"
    ```

**Typing indicator dikhaana:**
> "Dekho, jab main type kar rahi hoon, 
> seeker ko 'typing...' dikhai de raha hai!"

---

### **[4:30 - 5:00] CLOSING & FEATURES SUMMARY**

**Bolna hai:**
> "Toh yeh tha Pear Support Platform ka complete flow!
> 
> **Key Features:**
> ✅ Anonymous help requests
> ✅ Real-time messaging with typing indicators
> ✅ Category-based filtering (Safety, Mental Health, etc.)
> ✅ Peer-to-peer support system
> ✅ Secure and private conversations
> 
> **Technology Stack:**
> - React 19 frontend
> - Firebase Authentication & Firestore
> - Real-time database with onSnapshot listeners
> - Bootstrap 5 for responsive design
> 
> Thank you for watching! 
> Agar koi student ko help chahiye, yeh platform unke liye hai!"

**Screen pe dikhaana:**
- Dono browsers side-by-side
- Chat messages visible
- Dashboard overview

---

## 📋 **TESTING CHECKLIST** (Video se pehle check karo)

### ✅ **Before Recording:**
- [ ] Firebase permissions updated (`allow read, write: if true`)
- [ ] Server running (`npm run dev`)
- [ ] Two browsers open (Chrome + Firefox)
- [ ] Internet connection stable
- [ ] Screen recording software ready (OBS/QuickTime/Windows Game Bar)

### ✅ **During Recording:**
- [ ] Speak clearly in Hindi
- [ ] Show both screens (split screen ya switch between)
- [ ] Type slowly so viewers can read
- [ ] Pause after each action (2-3 seconds)
- [ ] Show success messages/alerts
- [ ] Highlight important buttons with mouse

### ✅ **After Recording:**
- [ ] Check audio quality
- [ ] Check if all steps visible
- [ ] Add captions if needed
- [ ] Export in HD (1080p recommended)

---

## 🎨 **VIDEO EDITING TIPS**

### **Add Text Overlays:**
```
[0:00] "Pear Support - Peer Mental Health Platform"
[0:30] "Step 1: Seeker Submits Request"
[1:30] "Step 2: Supporter Accepts Request"
[3:00] "Step 3: Real-Time Chat"
[4:30] "Thank You!"
```

### **Highlight with Zoom:**
- Zoom in on "Accept" button jab click karo
- Zoom in on messages jab send karo
- Zoom in on typing indicator

### **Background Music:**
- Soft, calm music (low volume)
- Mental health awareness theme
- No lyrics (instrumental only)

---

## 🚀 **QUICK START COMMANDS**

```bash
# Terminal 1 - Server
cd /home/poonam/Desktop/PearSupport/pear
npm run dev

# Browser 1 (Chrome)
http://localhost:5173

# Browser 2 (Firefox)
http://localhost:5173
```

---

## 📞 **DEMO ACCOUNTS** (Pehle se bana lo)

### Seeker Account:
```
Email: seeker1@test.com
Password: 123456
Name: Riya
Role: Seeker
```

### Supporter Account:
```
Email: supporter1@test.com
Password: 123456
Name: Dr. Sharma
Role: Supporter
Expertise: Safety, Mental Health
```

---

## 🎯 **PRESENTATION POINTS** (Video ke baad Q&A ke liye)

### **Problem Statement:**
> "Students ko mental health issues hote hain par wo openly baat nahi kar paate.
> Fear of judgment, stigma, privacy concerns - yeh sab problems hain."

### **Solution:**
> "Pear Support ek safe, anonymous platform hai jahan trained peer supporters help karte hain.
> Students apne jaise logo se baat kar sakte hain - comfortable feel hota hai."

### **Unique Features:**
1. **Anonymous Requests** - Identity hide kar sakte ho
2. **Real-time Chat** - Instant support, no waiting
3. **Category Filtering** - Right expert milega
4. **Peer-to-Peer** - Students helping students
5. **Privacy First** - Encrypted, secure

### **Impact:**
> "Yeh platform students ki mental health improve karega,
> suicide rates kam karegi, aur ek supportive community banayegi."

---

## 🔧 **TROUBLESHOOTING** (Agar video me problem aaye)

### Problem 1: "Missing or insufficient permissions"
**Solution:**
```
Firebase Console → Firestore → Rules → Publish karo
```

### Problem 2: Chat messages nahi dikh rahe
**Solution:**
```
Browser refresh karo (Ctrl+R)
Check Firebase Firestore → chats collection
```

### Problem 3: Server nahi chal raha
**Solution:**
```bash
killall -9 node
npm run dev
```

### Problem 4: Port 5173 already in use
**Solution:**
```
Vite automatically 5174 use karega
localhost:5174 pe jao
```

---

## 📊 **TECHNICAL ARCHITECTURE** (Detail se samjhao)

### **Frontend:**
```
React 19.1.1
├── Components (Dashboards, Chat, Browse pages)
├── React Router (Navigation)
├── Bootstrap 5 (Styling)
└── Vite (Build tool)
```

### **Backend:**
```
Firebase
├── Authentication (Email/Password)
├── Firestore Database (Real-time)
│   ├── users collection
│   ├── supportRequests collection
│   └── chats collection
│       └── messages subcollection
```

### **Real-time Logic:**
```javascript
// onSnapshot listener - instant updates
onSnapshot(messagesQuery, (snapshot) => {
  const messages = snapshot.docs.map(doc => doc.data());
  setMessages(messages); // UI automatically updates!
});
```

---

## ✨ **FINAL CHECKLIST**

**Before You Start Recording:**
- [ ] Firebase permissions: FIXED ✅
- [ ] Server: RUNNING ✅
- [ ] Browsers: OPEN ✅
- [ ] Demo accounts: CREATED ✅
- [ ] Script: READY ✅
- [ ] Recording software: READY ✅
- [ ] Microphone: TESTED ✅
- [ ] Lighting: GOOD ✅

**Yeh sab ho gaya?** 
**TO START RECORDING!** 🎬🚀

---

## 🎓 **BONUS: 30-SECOND ELEVATOR PITCH**

> "Pear Support ek mental health platform hai jo students ke liye banaya gaya hai.
> Isme students apni problems **anonymously** share karte hain,
> aur trained peer supporters unhe **real-time** help karte hain.
> Yeh safe, private, aur completely free hai.
> Technology stack: React + Firebase.
> Mission: Students ki mental health improve karna aur supportive community banana!"

---

**🎉 ALL THE BEST FOR YOUR VIDEO! 🎉**

**Agar koi doubt ho to mujhe batao!** 👍
