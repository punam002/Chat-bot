# 🍐 Pear Support - Developer Presentation

## 📋 Project Overview

**Pear Support** is a peer-to-peer mental health and wellness support platform designed specifically for young women. It provides a safe, anonymous space for seeking help, connecting with supporters, and engaging in community discussions.

---

## 🎯 Core Features

### 1. **User Authentication & Role Management**
- Email/Password authentication via Firebase
- Two user roles:
  - **Seeker**: Users seeking support
  - **Supporter**: Trained volunteers providing help
- Role selection during signup
- Auto-verification (no admin approval needed)

### 2. **Private Chat System**
- Real-time 1-on-1 messaging between seeker and supporter
- Message timestamps with server-side synchronization
- Typing indicators
- Chat notifications counter
- Message persistence in Firestore

### 3. **Forum/Group Discussion**
- Anonymous or identified posting
- Category-based discussions:
  - 🧠 Mental Health
  - 🩸 Period & Body Health
  - 🛡️ Safety & Violence
  - 💑 Relationships
  - 🎓 Career & Education
- Like and comment functionality
- Category filter dropdown
- Real-time updates

### 4. **Support Request System**
- Seekers create support requests with category/subcategory
- Supporters can browse and accept requests
- Automatic chat creation on request acceptance
- Request deletion after completion

### 5. **Dashboard Features**

#### Seeker Dashboard:
- Quick actions (Create Request, My Chats, Forum, Browse Supporters)
- Active requests display
- Chat counter badge
- Professional gradient footer

#### Supporter Dashboard:
- Quick actions (My Chats, Forum, Resources, Guidelines)
- 2x2 grid layout for better UX
- Chat counter with notifications
- Clean, minimal interface

### 6. **Additional Features**
- Resources page
- Community guidelines
- Report/block functionality
- User profile management
- Responsive design

---

## 🛠️ Technology Stack

### **Frontend**
- **React**: v19.1.1 (Functional components with Hooks)
- **React Router DOM**: v7.1.3 (Client-side routing)
- **Bootstrap**: v5.x (UI framework & responsive design)
- **Vite**: v7.1.7 (Build tool & dev server)

### **Backend & Database**
- **Firebase Authentication**: User login/signup
- **Cloud Firestore**: Real-time NoSQL database
- **Firebase SDK**: v12.9.0

### **Development Tools**
- **ESLint**: Code linting
- **npm**: Package manager
- **Git**: Version control

---

## 📂 Project Structure

```
pear/
├── src/
│   ├── main.jsx                 # App entry point
│   ├── App.jsx                  # Main app with routing
│   ├── firebase.js              # Firebase configuration
│   │
│   ├── Login.jsx                # Login page
│   ├── Signup.jsx               # Signup page
│   ├── Dashboard.jsx            # Role-based dashboard router
│   │
│   ├── SeekerDashboard.jsx      # Seeker dashboard
│   ├── SupporterDashboard.jsx   # Supporter dashboard
│   │
│   ├── Chat.jsx                 # 1-on-1 messaging
│   ├── Forum.jsx                # Group discussions
│   ├── ForumPost.jsx            # Individual forum post view
│   │
│   ├── pages/
│   │   ├── RoleSelect.jsx       # Role selection page
│   │   ├── MyChats.jsx          # All chats list
│   │   └── BrowseSupporters.jsx # Browse supporters
│   │
│   ├── AdminDashboard.jsx       # Admin panel (unused)
│   ├── DebugChats.jsx           # Debug tool
│   └── assets/                  # Images & static files
│
├── public/                      # Public assets
├── index.html                   # HTML template
├── package.json                 # Dependencies
├── vite.config.js               # Vite configuration
├── eslint.config.js             # ESLint rules
└── firestore.rules              # Firestore security rules
```

---

## 🔥 Firebase Configuration

### **Collections Structure**

#### 1. **users**
```javascript
{
  userId: "auto-generated",
  email: "user@example.com",
  role: "seeker" | "supporter",
  expertise: ["Mental Health", "Period Health"], // for supporters
  status: "active",
  verified: true,
  createdAt: Timestamp,
  blockedUsers: []
}
```

#### 2. **supportRequests**
```javascript
{
  requestId: "auto-generated",
  userId: "seeker-uid",
  category: "Mental Health",
  subCategory: "Anxiety",
  description: "I need help with...",
  status: "open" | "assigned" | "resolved",
  assignedTo: "supporter-uid" | null,
  createdAt: Timestamp
}
```

#### 3. **chats**
```javascript
{
  chatId: "auto-generated",
  seekerId: "seeker-uid",
  supporterId: "supporter-uid",
  requestId: "request-id",
  category: "Mental Health",
  subCategory: "Anxiety",
  createdAt: Timestamp,
  typing: { seekerId: false, supporterId: false },
  lastMessage: "Last message text"
}
```

#### 4. **chats/{chatId}/messages** (subcollection)
```javascript
{
  messageId: "auto-generated",
  text: "Message content",
  senderId: "user-uid",
  senderName: "User Name",
  timestamp: serverTimestamp(),
  read: false
}
```

#### 5. **forumPosts**
```javascript
{
  postId: "auto-generated",
  title: "Post title",
  content: "Post content",
  category: "Mental Health",
  authorId: "user-uid",
  authorName: "User Name",
  isAnonymous: true | false,
  likes: ["uid1", "uid2"],
  commentsCount: 5,
  createdAt: Timestamp
}
```

#### 6. **forumPosts/{postId}/comments** (subcollection)
```javascript
{
  commentId: "auto-generated",
  text: "Comment text",
  authorId: "user-uid",
  authorName: "User Name",
  isAnonymous: false,
  createdAt: Timestamp
}
```

#### 7. **reports**
```javascript
{
  reportId: "auto-generated",
  reportedUserId: "user-uid",
  reportedBy: "reporter-uid",
  reason: "Inappropriate behavior",
  createdAt: Timestamp
}
```

---

## 🔐 Firestore Security Rules

**Current Rules** (Development - Simplified):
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

**Production Rules** (Recommended):
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users collection
    match /users/{userId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update, delete: if request.auth.uid == userId;
    }
    
    // Support requests
    match /supportRequests/{requestId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null && request.auth.uid == request.resource.data.userId;
      allow update: if request.auth != null;
      allow delete: if request.auth.uid == resource.data.userId || request.auth.uid == resource.data.assignedTo;
    }
    
    // Chats
    match /chats/{chatId} {
      allow read, write: if request.auth != null && 
        (request.auth.uid == resource.data.seekerId || 
         request.auth.uid == resource.data.supporterId);
      
      match /messages/{messageId} {
        allow read, write: if request.auth != null;
      }
    }
    
    // Forum posts
    match /forumPosts/{postId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update: if request.auth != null;
      allow delete: if request.auth.uid == resource.data.authorId;
      
      match /comments/{commentId} {
        allow read: if request.auth != null;
        allow create: if request.auth != null;
        allow delete: if request.auth.uid == resource.data.authorId;
      }
    }
    
    // Reports
    match /reports/{reportId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
    }
  }
}
```

---

## 🔄 User Flow Diagrams

### **Seeker Flow**
```
1. Signup/Login → Role Selection (Seeker)
2. Seeker Dashboard
3. Options:
   a. Create Support Request → Wait for Supporter → Chat
   b. Browse Supporters → Select Supporter → Start Chat
   c. Join Forum → View/Create Posts → Comment/Like
   d. View Resources
```

### **Supporter Flow**
```
1. Signup/Login → Role Selection (Supporter) → Select Expertise
2. Supporter Dashboard
3. Options:
   a. View My Chats → Respond to seekers
   b. Join Forum → Provide guidance
   c. Access Guidelines → Learn best practices
   d. View Resources
```

### **Chat Flow**
```
Seeker creates request → Supporter accepts → Chat created automatically
OR
Seeker browses supporters → Selects one → Chat created manually

Chat Features:
- Real-time messaging
- Typing indicators
- Message timestamps
- Persistent history
```

### **Forum Flow**
```
User → Forum → Select Category (Filter)
Options:
1. Create New Post (Anonymous/Identified)
2. View Posts → Like Post
3. View Post Details → Add Comment
4. All updates in real-time
```

---

## 🚀 Key Technical Implementations

### 1. **Real-time Chat System**
```javascript
// Listen to messages in real-time
useEffect(() => {
  const q = query(
    collection(db, "chats", chatId, "messages"),
    orderBy("timestamp", "asc")
  );
  
  const unsubscribe = onSnapshot(q, (snapshot) => {
    const msgs = snapshot.docs.map(doc => ({
      id: doc.id,
      ...doc.data()
    }));
    setMessages(msgs);
    console.log("📨 Messages received:", msgs.length);
  });
  
  return () => unsubscribe();
}, [chatId]);
```

### 2. **Typing Indicator**
```javascript
const handleTyping = async () => {
  const chatRef = doc(db, "chats", chatId);
  await updateDoc(chatRef, {
    [`typing.${currentUserId}`]: true
  });
  
  setTimeout(async () => {
    await updateDoc(chatRef, {
      [`typing.${currentUserId}`]: false
    });
  }, 3000);
};
```

### 3. **Forum Category Filter**
```javascript
const [filterCategory, setFilterCategory] = useState("");

// Filter posts before rendering
{posts
  .filter(post => !filterCategory || post.category === filterCategory)
  .map(post => (
    <PostCard key={post.id} post={post} />
  ))
}
```

### 4. **Like System with Array**
```javascript
const likePost = async () => {
  const postRef = doc(db, "forumPosts", postId);
  
  if (post.likes.includes(currentUserId)) {
    // Unlike
    await updateDoc(postRef, {
      likes: arrayRemove(currentUserId)
    });
  } else {
    // Like
    await updateDoc(postRef, {
      likes: arrayUnion(currentUserId)
    });
  }
};
```

### 5. **Server Timestamp for Consistency**
```javascript
await addDoc(collection(db, "chats", chatId, "messages"), {
  text: message,
  senderId: currentUserId,
  senderName: currentUserName,
  timestamp: serverTimestamp(), // Uses Firebase server time
  read: false
});
```

---

## 🎨 UI/UX Design Decisions

### **Color Scheme**
- **Primary**: Purple gradient (`#667eea` → `#764ba2`)
- **Success**: Green for positive actions
- **Info**: Blue for informational elements
- **Warning**: Yellow for resources
- **Danger**: Red for delete/logout

### **Layout Principles**
- **2x2 Grid**: Quick actions for better accessibility
- **Card-based Design**: Clean, organized content
- **Gradient Footer**: Modern, professional look
- **Bootstrap**: Responsive on all devices
- **Icons**: Emojis for friendly, approachable UI

### **Typography**
- Clear hierarchy (H2, H4, P)
- Readable font sizes (12px - 20px)
- Proper spacing and padding

---

## 📊 Why These Technologies?

### **React**
- ✅ Component reusability
- ✅ Fast rendering with Virtual DOM
- ✅ Large community support
- ✅ Easy state management with Hooks

### **Firebase**
- ✅ Real-time database (perfect for chat)
- ✅ Built-in authentication
- ✅ Serverless (no backend needed)
- ✅ Auto-scaling
- ✅ Free tier available

### **Vite**
- ✅ Ultra-fast hot module replacement
- ✅ Optimized builds
- ✅ Better than Create React App
- ✅ Modern development experience

### **Bootstrap**
- ✅ Quick responsive design
- ✅ Pre-built components
- ✅ Mobile-first approach
- ✅ Saves development time

---

## 🧪 Testing & Debugging

### **Debug Tools Created**
1. **TestFirestore.jsx**: Test Firestore connection
2. **DebugChats.jsx**: View all chats and messages
3. **SimpleChatTest.jsx**: Real-time message testing with logs

### **Console Logging**
- 📨 Messages received
- 📤 Sending message
- ✅ Message sent successfully
- ❌ Error messages with details

### **Testing Methods**
- **2-Browser Testing**: Chrome + Firefox on same laptop
- **Network Testing**: Vite configured for network access (`host: '0.0.0.0'`)
- **Real-time Testing**: Multiple tabs for instant feedback

---

## 🔧 Setup & Installation

### **Prerequisites**
```bash
Node.js (v16+)
npm or yarn
Firebase account
```

### **Installation Steps**
```bash
# 1. Clone repository
git clone <repository-url>
cd PearSupport/pear

# 2. Install dependencies
npm install

# 3. Configure Firebase
# Create firebase.js with your credentials

# 4. Run development server
npm run dev

# 5. Build for production
npm run build
```

### **Firebase Setup**
1. Create Firebase project at console.firebase.google.com
2. Enable Authentication (Email/Password)
3. Create Firestore database
4. Copy configuration to `src/firebase.js`
5. Deploy Firestore rules

---

## 📈 Future Enhancements

### **Planned Features**
- [ ] Video/Audio calling for supporters
- [ ] AI-powered mental health resources
- [ ] Push notifications
- [ ] Mobile app (React Native)
- [ ] Advanced analytics dashboard
- [ ] Supporter rating system
- [ ] Scheduled chat sessions
- [ ] Multi-language support
- [ ] Dark mode
- [ ] Export chat history
- [ ] Admin approval workflow
- [ ] Automated crisis detection

### **Technical Improvements**
- [ ] Production-ready Firestore rules
- [ ] Error boundary components
- [ ] Unit & integration tests
- [ ] Performance optimization
- [ ] PWA support
- [ ] Offline mode
- [ ] CDN for assets
- [ ] SEO optimization

---

## 🐛 Known Issues & Solutions

### **Issue 1: Chat messages not syncing**
**Solution**: Added server timestamps and detailed logging

### **Issue 2: Permission errors in forum**
**Solution**: Simplified Firestore rules (development mode)

### **Issue 3: Missing components**
**Solution**: Created BrowseSupporters.jsx and other missing files

### **Issue 4: UI clutter**
**Solution**: Removed unnecessary sections, cleaned dashboard

---

## 📞 Support & Contact

**Developer**: [Your Name]  
**Email**: [Your Email]  
**Project**: Pear Support  
**Version**: 1.0.0  
**Last Updated**: February 2026

---

## 📝 License & Credits

**License**: MIT (or your preferred license)  
**Firebase**: Google LLC  
**React**: Meta Platforms, Inc.  
**Bootstrap**: The Bootstrap Authors  
**Icons**: Unicode Emojis  

---

## ✅ Deployment Checklist

Before deploying to production:

- [ ] Update Firestore rules to production version
- [ ] Remove debug tools (TestFirestore, DebugChats, etc.)
- [ ] Add proper error messages (remove console.logs)
- [ ] Test all user flows thoroughly
- [ ] Optimize images and assets
- [ ] Enable Firebase Analytics
- [ ] Set up domain and SSL
- [ ] Configure environment variables
- [ ] Test on multiple devices/browsers
- [ ] Create backup strategy
- [ ] Set up monitoring (Sentry, etc.)
- [ ] Update README with deployment info

---

**🎉 Thank you for reviewing Pear Support!**

This platform aims to create a safe, supportive community for young women to seek help and connect with trained supporters. The technology stack ensures real-time communication, scalability, and a modern user experience.
