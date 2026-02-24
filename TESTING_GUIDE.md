# ✅ COMPLETE TESTING GUIDE - Pear Support

## 🚀 STEP-BY-STEP Testing (5 Minutes)

### SETUP
1. **Start Server:**
   ```bash
   cd /home/poonam/Desktop/PearSupport/pear
   npm run dev
   ```

2. **Open 2 Browsers:**
   - **Chrome** (for Seeker)
   - **Firefox** or Chrome Incognito (for Supporter)

---

## 👤 USER A: SEEKER (Chrome)

### Step 1: Signup & Login
```
URL: http://localhost:5174/

1. Click "Don't have an account? Sign Up"
2. Email: seeker@test.com
3. Password: test123
4. Click "Signup"
5. Select Role: "Seeker (I need support)"
6. Click "Continue"
```

**Expected:** Redirected to Seeker Dashboard

---

### Step 2: Submit Support Request
```
Seeker Dashboard → Scroll down to form

1. Category: Mental Health
2. Sub-Category: Anxiety
3. Description: "I'm feeling stressed about exams and need someone to talk to"
4. Anonymous: ✓ (Check)
5. Click "Submit Request"
```

**Expected:** 
- Alert: "Request submitted! A supporter will reach out soon."
- Form cleared

---

## 💚 USER B: SUPPORTER (Firefox)

### Step 1: Signup & Login
```
URL: http://localhost:5174/

1. Click "Don't have an account? Sign Up"
2. Email: supporter@test.com
3. Password: test123
4. Click "Signup"
5. Select Role: "Supporter (I want to help)"
6. Select Expertise:
   ✓ Mental Health
   ✓ Period & Body Health
7. Click "Continue"
```

**Expected:** Redirected to Supporter Dashboard

---

### Step 2: Browse & Accept Request
```
Supporter Dashboard

1. Click "📋 Browse Requests" button (top-left)
```

**Expected Page:** Browse Support Requests

**Should Show:**
- Mental Health request from seeker
- "I'm feeling stressed about exams..."
- Anonymous badge (🔒)

```
2. Click "✅ Accept & Start Chat" button
```

**Expected:**
- Alert: "✅ Request accepted! Chat started."
- Redirected to Chat page

---

## 💬 TEST CHAT (Both Users)

### Supporter (Firefox):
```
Chat page should load with:
- Header: "Chat with [seeker email]"
- Empty chat (no messages yet)
- Input box at bottom

1. Type: "Hi! I'm here to help. How are you feeling?"
2. Press Enter or click Send
```

**Expected:**
- Message appears instantly
- "YOU (supporter@test.com)" label
- Timestamp shown

---

### Seeker (Chrome):
```
1. Go to: Dashboard → Click "💬 My Private Chats"
```

**Expected:** My Private Chats page with 1 chat

```
2. Click on the chat card
```

**Expected:** Chat page opens

**Should See:**
- Supporter's message: "Hi! I'm here to help..."
- Label: "OTHER (supporter@test.com)"

```
3. Type: "Thank you! I'm worried about failing..."
4. Send
```

---

### Supporter (Firefox):
**Expected:** 
- Seeker's message appears instantly
- No page refresh needed
- Real-time update!

---

## ✅ SUCCESS CHECKLIST

After testing, you should have:

- [x] 2 users created (seeker + supporter)
- [x] 1 support request submitted
- [x] 1 chat created
- [x] Real-time messaging working
- [x] Messages visible to both users
- [x] "My Private Chats" shows the chat
- [x] Chat counter badge shows "1"

---

## 🎯 CURRENT FEATURES WORKING:

### Seeker Dashboard:
✅ Submit Support Request (with anonymous option)
✅ My Private Chats
✅ Browse Mentors
✅ Group Discussion (Forum)
✅ Resources
✅ Full-width layout with sticky header
✅ Gradient footer

### Supporter Dashboard:
✅ **Browse Requests** (NEW! 🎉)
✅ My Private Chats (with badge counter)
✅ Group Discussion
✅ Resources
✅ Full-width layout
✅ Gradient footer

### Chat Features:
✅ Real-time messaging
✅ Server timestamps
✅ Typing indicator (typing field exists)
✅ Sender/receiver labels
✅ Auto-scroll to bottom
✅ Message persistence

### Forum Features:
✅ Create posts (anonymous option)
✅ Like posts
✅ Comment on posts
✅ Category filter dropdown
✅ Real-time updates

---

## 🐛 TROUBLESHOOTING

### Issue: "No active chats yet" even after accepting request
**Solution:**
- Check browser console (F12)
- Look for: "🔍 Fetching chats..."
- If error, screenshot and share

### Issue: Request not showing in Browse Requests
**Solution:**
- Check Firestore Console
- Go to: supportRequests collection
- Verify: status = "open"
- Check: userId field exists

### Issue: Chat messages not appearing
**Solution:**
- Open both browsers' consoles
- Look for: "📨 Messages received"
- Check: Network tab for Firestore errors
- Verify: Firebase rules allow read/write

### Issue: "or is not a function" error
**Solution:**
- Firebase version too old
- Update package.json: firebase@^10.0.0

---

## 📊 FIRESTORE STRUCTURE (For Reference)

After complete test, Firestore should have:

```
users/
  [seeker-uid]/
    - email: "seeker@test.com"
    - role: "seeker"
    - verified: true
  
  [supporter-uid]/
    - email: "supporter@test.com"
    - role: "supporter"
    - expertise: ["Mental Health", "Period & Body Health"]
    - verified: true

supportRequests/
  [request-id]/
    - userId: [seeker-uid]
    - category: "Mental Health"
    - subCategory: "Anxiety"
    - description: "I'm feeling stressed..."
    - isAnonymous: true
    - status: "assigned"  ← Changed from "open"
    - assignedTo: [supporter-uid]  ← Added
    - createdAt: Timestamp

chats/
  [chat-id]/
    - seekerId: [seeker-uid]
    - supporterId: [supporter-uid]
    - requestId: [request-id]
    - category: "Mental Health"
    - subCategory: "Anxiety"
    - createdAt: Timestamp
    - lastMessage: "Thank you..."
    - typing: {
        [seeker-uid]: false,
        [supporter-uid]: false
      }
    
    /messages/ (subcollection)
      [message1-id]/
        - text: "Hi! I'm here to help..."
        - senderId: [supporter-uid]
        - senderName: "supporter@test.com"
        - timestamp: Timestamp
        - read: false
      
      [message2-id]/
        - text: "Thank you! I'm worried..."
        - senderId: [seeker-uid]
        - senderName: "seeker@test.com"
        - timestamp: Timestamp
        - read: false
```

---

## 🎉 CONGRATULATIONS!

If all steps worked, your Pear Support app is **FULLY FUNCTIONAL**! 

### What's Working:
✅ User authentication
✅ Role-based dashboards
✅ Support request creation
✅ Request browsing & acceptance
✅ Real-time chat
✅ Forum discussions
✅ Category filtering
✅ Anonymous options
✅ Professional UI/UX

---

## 📝 NEXT STEPS (Optional Enhancements)

Refer to: `/home/poonam/Desktop/PearSupport/FUTURE_FEATURES.md`

Priority improvements:
1. Notifications system
2. Request status tracker
3. Mood tracker
4. Image sharing in chat
5. Video/audio calling

---

**Happy Testing! 🚀**
