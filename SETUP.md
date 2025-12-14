# Google Gemini Setup Guide - 5 Minutes to Live!

## 📋 Step-by-Step

### Part 1: Get FREE Google Gemini API Key (2 minutes)

**Step 1: Go to Google AI Studio**
```
https://aistudio.google.com/
```

**Step 2: Sign In**
- Click "Get started"
- Use your Google account
- If no account, create one (free)

**Step 3: Create API Key**
- Look for "Get API key" button
- Click it
- Select/Create Google Cloud project
- Click "Create API key"
- Copy the key

**Your key looks like:**
```
AIzaSyD_xxxxxxxxxxxxxxxxxxxxxxxxxx
```

### Part 2: Run Chatbot Locally (2 minutes)

**Step 1: Extract ZIP**
```bash
unzip Healthcare-AI-Pro-Gemini.zip
cd Healthcare-AI-Pro-Gemini
```

**Step 2: Start Server**
```bash
# Option A: Python 3
python -m http.server 8000

# Option B: Node.js
npx http-server
```

**Step 3: Open Browser**
```
http://localhost:8000
```

### Part 3: Sign Up & Use (1 minute)

**Step 1: Sign Up**
- Click "Sign Up"
- Enter: Name, Email, Password
- Click "Create Account"

**Step 2: Add API Key**
- Paste your Google Gemini key
- Click "Connect API"

**Step 3: Start Chatting**
- Type: "I have fever and cough"
- Get instant medical assessment! ✅

---

## ✅ Verification Checklist

- [ ] Google API key obtained
- [ ] ZIP file extracted
- [ ] Server running locally
- [ ] Website opens at localhost:8000
- [ ] Can sign up successfully
- [ ] API key pastes without errors
- [ ] Can send test message
- [ ] Receives AI response
- [ ] Ready to deploy!

---

## 🚀 Deploy to Live Server (Optional)

### Vercel (Recommended)
```bash
npm install -g vercel
vercel
# Your app is live!
```

### Netlify
- Go to app.netlify.com/drop
- Drag your folder
- Done!

### Share Your Live Link
```
https://healthcare-ai-yourname.vercel.app
```

---

## 📊 What Should Work

After setup, you should:

✅ **Sign Up** - Create account with email/password
✅ **Login** - Return with stored credentials
✅ **Chat** - Send symptom descriptions
✅ **AI Response** - Get medical assessment
✅ **Risk Level** - See low/medium/high badge
✅ **History** - Chats saved automatically
✅ **Logout** - Secure session termination

---

## 🛠️ Common Setup Issues

### Issue: Can't access localhost:8000
```bash
# Try different port
python -m http.server 3000
# Then open http://localhost:3000
```

### Issue: API key appears invalid
- Check it starts with "AIzaSy"
- No spaces before/after
- Copied from correct location

### Issue: Sign up fails
- Email might already exist
- Password must be 6+ characters
- Check browser console (F12) for errors

### Issue: Chat doesn't respond
- Verify API key validity
- Check internet connection
- Check browser console errors

---

## 🎯 Success Indicators

Your setup is working when:

1. ✅ Website loads at http://localhost:8000
2. ✅ Can create new account
3. ✅ Can log back in
4. ✅ Prompts for Google API key
5. ✅ Accepts your API key
6. ✅ Responds to messages with AI
7. ✅ Shows risk level badge
8. ✅ Saves chat history

---

## 🚀 Next Steps

1. **Test Locally** - Make sure everything works
2. **Deploy** - Push to Vercel/Netlify
3. **Share** - Give link to team members
4. **Present** - Show in college project
5. **Portfolio** - Add to GitHub

---

**You're all set! Your healthcare AI chatbot is ready to use!** 🎉
