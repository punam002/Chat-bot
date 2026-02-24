# 🌐 Testing on 2 Laptops - Setup Guide

## ✅ **Server is Running with Network Access!**

### 📡 **Network URLs:**
- **Local (This Laptop):** http://localhost:5176/
- **Network (Other Laptop):** http://192.168.31.254:5176/

---

## 🔧 **Setup Steps:**

### **Laptop 1 (Development Laptop - Current):**

1. ✅ **Server Already Running!**
   ```
   Local:   http://localhost:5176/
   Network: http://192.168.31.254:5176/
   ```

2. **Keep this terminal open** (don't close!)

3. **Access on this laptop:**
   - Open browser: http://localhost:5176/
   - Login as: `punam@gmail.com` (Seeker)

---

### **Laptop 2 (Testing Laptop):**

#### **Pre-requisites:**
- ✅ Connect to **SAME WiFi network** as Laptop 1
- ✅ Firewall should allow incoming connections

#### **Access Steps:**

1. **Open browser on Laptop 2**

2. **Visit this URL:**
   ```
   http://192.168.31.254:5176/
   ```

3. **Login options:**
   - **Supporter:** `pk46t78@gmail.com` (or any supporter)
   - **Admin:** Create admin account or use existing
   - **Seeker:** Create new account for testing

---

## 🧪 **Testing Scenarios:**

### **Test 1: Live Chat (2 Laptops)**

**Laptop 1:**
```
1. Login: punam@gmail.com (Seeker)
2. Create Support Request
3. Wait for supporter to accept
4. Open chat
5. Type message
```

**Laptop 2:**
```
1. Login: supporter account
2. Go to dashboard
3. Accept support request from Laptop 1
4. Chat opens automatically
5. See message from Laptop 1 in real-time!
6. Reply back
```

**Expected Result:**
- ✅ Typing indicator shows when other person types
- ✅ Messages appear instantly (no refresh needed)
- ✅ Both can see chat history

---

### **Test 2: Supporter Verification**

**Laptop 1:**
```
1. Create new account (signup)
2. Select "I Want to Help Others"
3. Choose expertise
4. Should see "Verification Pending" screen
```

**Laptop 2:**
```
1. Login as admin
2. Go to Admin Dashboard
3. See pending supporter
4. Click "Approve"
```

**Laptop 1:**
```
5. Logout and login again
6. Should now see Supporter Dashboard ✅
```

---

### **Test 3: Forum Posts (Real-time)**

**Laptop 1:**
```
1. Go to Forum
2. Create new post
```

**Laptop 2:**
```
1. Go to Forum
2. Should see new post immediately!
3. Add comment
```

**Laptop 1:**
```
3. Refresh page
4. See new comment ✅
```

---

## 🚨 **Troubleshooting:**

### **Problem: Laptop 2 can't access URL**

**Solution 1: Check WiFi**
```bash
# Both laptops should be on SAME network
# Check WiFi name on both laptops
```

**Solution 2: Check Firewall**
```bash
# On Laptop 1 (Linux), allow port 5176:
sudo ufw allow 5176

# Or disable firewall temporarily for testing:
sudo ufw disable
```

**Solution 3: Find correct IP**
```bash
# On Laptop 1, run:
hostname -I
# Use the first IP address shown
```

---

### **Problem: "Network URL not showing"**

**Already Fixed!** ✅
- Vite config updated with `host: '0.0.0.0'`
- Server shows: `Network: http://192.168.31.254:5176/`

---

### **Problem: Connection refused**

**Check:**
1. Server running on Laptop 1? (Should see Vite output)
2. Same WiFi network?
3. Try IP directly: `http://192.168.31.254:5176/`
4. Firewall blocking? (Disable temporarily)

---

## 📱 **Mobile Testing (Bonus):**

You can also test on **mobile phone**:

1. **Connect phone to same WiFi**
2. **Open browser on phone**
3. **Visit:** http://192.168.31.254:5176/
4. **Test responsive design!**

---

## 🔒 **Security Note:**

This setup is **for local testing only**!
- ✅ Good for development/testing
- ❌ NOT for production
- ❌ Don't expose to internet

For production, use:
- Firebase Hosting
- Vercel
- Netlify

---

## ✅ **Quick Test Checklist:**

**Before Starting:**
- [ ] Both laptops on same WiFi
- [ ] Server running on Laptop 1
- [ ] Network URL showing: `http://192.168.31.254:5176/`

**Test 1: Access**
- [ ] Laptop 2 can open the URL
- [ ] Login page appears
- [ ] Can create account

**Test 2: Real-time Chat**
- [ ] Both laptops can login
- [ ] Chat messages appear instantly
- [ ] Typing indicator works

**Test 3: Supporter Verification**
- [ ] Pending screen shows for new supporters
- [ ] Admin can approve/reject
- [ ] Status updates in real-time

---

## 🎯 **Current Setup:**

```
Laptop 1 (Dev): http://localhost:5176/
     ↓
    WiFi Network
     ↓
Laptop 2 (Test): http://192.168.31.254:5176/
```

Both connected to: `peer-support-b919a` Firebase project

**Firestore works across all devices! 🔥**

---

## 📝 **Test Accounts:**

**Seekers:**
- punam@gmail.com
- pk23@gmail.com
- suniya12@gmail.com

**Supporters:**
- pk46t78@gmail.com
- kp234@gmail.com
- punam24@gmail.com (pending)

**Create new accounts for testing!**

---

**Happy Testing! 🚀**
