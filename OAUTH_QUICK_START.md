# OAuth Login - Quick Start Guide

## What Was Added

Your HCloud frontend now has **real OAuth login redirects** for Google, GitHub, Microsoft, and Apple. When users click login buttons, they're redirected to the actual provider to authenticate.

## 🎯 What Users Experience

### Before (Mock)
```
Click "Continue with Google" 
→ Instant fake login (no provider interaction)
```

### After (Real OAuth)
```
Click "Continue with Google"
→ Redirect to Google login page
→ User enters credentials
→ User selects email (if multiple accounts)
→ Redirect back to HCloud with auth code
→ User logged in automatically ✅
```

---

## 📁 New & Updated Files

### Created Files
| File | Purpose |
|------|---------|
| `src/utils/oauth.js` | OAuth utilities, config, redirect logic |
| `src/pages/OAuthCallbackPage.js` | Handles OAuth provider callbacks |
| `OAUTH_SETUP.md` | Complete setup guide for each provider |
| `OAUTH_IMPLEMENTATION.md` | Technical implementation details |

### Updated Files
| File | Changes |
|------|---------|
| `src/pages/LoginPage.js` | Use real OAuth redirects |
| `src/pages/RegisterPage.js` | Use real OAuth redirects |
| `src/utils/AuthContext.js` | Added `socialLoginWithData()` method |
| `src/App.js` | Added callback route |
| `.env.example` | OAuth client ID placeholders |

---

## ⚙️ Quick Setup (5 Minutes)

### Option 1: Test Without OAuth Setup (Use Mock Mode)
```bash
# Just run - it works with mock data!
npm start
```
- Login page shows OAuth buttons
- Clicking redirects show loading state
- Complete flow with simulated data
- Perfect for UI testing

### Option 2: Real OAuth Setup (Recommended)

#### Step 1: Get OAuth Credentials
Choose one or all providers:

**Google:**
1. Go to https://console.cloud.google.com
2. Create project → Enable Google+ API
3. Create OAuth 2.0 Client ID (Web Application)
4. Add redirect: `http://localhost:3000/auth/callback/google`
5. Copy Client ID

**GitHub:**
1. Go to https://github.com/settings/developers
2. New OAuth App
3. Add redirect: `http://localhost:3000/auth/callback/github`
4. Copy Client ID

**Microsoft:**
1. Go to https://portal.azure.com
2. Register application
3. Add redirect: `http://localhost:3000/auth/callback/microsoft`
4. Copy Client ID

**Apple:**
1. Go to https://developer.apple.com
2. Configure Sign in with Apple
3. Add redirect: `http://localhost:3000/auth/callback/apple`
4. Copy Services ID

#### Step 2: Add to `.env`
```bash
# Copy from .env.example, then fill in your IDs:
REACT_APP_GOOGLE_CLIENT_ID=your_id_here
REACT_APP_GITHUB_CLIENT_ID=your_id_here
REACT_APP_MICROSOFT_CLIENT_ID=your_id_here
REACT_APP_APPLE_CLIENT_ID=your_id_here
```

#### Step 3: Start App
```bash
npm start
```

#### Step 4: Test
1. Go to http://localhost:3000/login
2. Click "Continue with Google" (or other provider)
3. You'll be redirected to that provider
4. Log in and select email
5. Auto-redirected back and logged in ✅

---

## 🔒 Security Features Included

✅ CSRF protection with state parameter  
✅ Nonce for additional security  
✅ Email verification per provider  
✅ Secure redirect validation  
✅ Error handling & timeout protection  

---

## 📊 Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        LOGIN PAGE                                │
│  [Continue with Google] [Continue with GitHub] ...               │
└────────────┬────────────────────────────────────────────────────┘
             │ User clicks button
             ↓
     ┌──────────────────┐
     │  oauth.js checks │
     │ OAuth config &   │
     │ generates state  │
     └────────┬─────────┘
              │
              ↓
    ┌─────────────────────────────────────────┐
    │ Redirect to Google/GitHub/etc login page │
    │ window.location.href = oauthUrl          │
    └────────────┬────────────────────────────┘
                 │ User enters credentials
                 │ & selects email
                 ↓
    ┌──────────────────────────────────────────┐
    │ Provider redirects back with code         │
    │ /auth/callback/[provider]?code=...       │
    └────────────┬─────────────────────────────┘
                 │
                 ↓
    ┌──────────────────────────────────┐
    │ OAuthCallbackPage processes      │
    │ - Verify state (CSRF check)      │
    │ - Get user data                  │
    │ - Create/update user in storage  │
    └────────────┬─────────────────────┘
                 │
                 ↓
    ┌──────────────────────────────────┐
    │ Redirect to /dashboard           │
    │ User is logged in! ✅            │
    └──────────────────────────────────┘
```

---

## 🧪 Testing Checklist

- [ ] OAuth buttons show on login page
- [ ] OAuth buttons show on register page
- [ ] Click button → shows "Redirecting..."
- [ ] Redirected to provider
- [ ] After login → redirected back with code
- [ ] OAuthCallbackPage processes callback
- [ ] User logged in on dashboard
- [ ] Email stored correctly
- [ ] Same provider login uses same account

---

## 🐛 Troubleshooting

### OAuth buttons don't redirect
- Check `.env` has correct client IDs
- Clear browser cache
- Check browser console for errors

### Redirected back but not logged in
- Check browser localStorage
- Verify state parameter matches
- Check AuthContext is updated

### "No authorization code received"
- Verify redirect URI matches in provider settings
- Check URL parameters: ?code= should be present
- Try incognito mode (clears cookies)

### CORS errors
- This is expected for client-side OAuth
- For production: use backend OAuth endpoint

---

## 📚 Documentation

- **Setup Instructions**: See `OAUTH_SETUP.md`
- **Technical Details**: See `OAUTH_IMPLEMENTATION.md`
- **Code Comments**: Check `src/utils/oauth.js`

---

## 🚀 Next Steps

1. **Get OAuth credentials** (optional - works with mock)
2. **Update `.env`** with client IDs
3. **Run `npm start`**
4. **Test on /login and /register**
5. **For production**: Implement backend OAuth endpoint

---

## ✨ Features by Provider

| Provider | Email Select | Profile Pic | Extra Info |
|----------|--------------|-------------|-----------|
| Google | ✅ | ✅ | Location, Language |
| GitHub | ✅ | ✅ | Bio, Company |
| Microsoft | ✅ | ✅ | Job Title, Office |
| Apple | ✅ | ✅ | Name (if shared) |

*Currently using mock data. Replace `fetchOAuthUserData()` to get real data.*

---

## 💡 Pro Tips

1. **Test multiple emails**: Gmail users can use `+` addressing:
   - test+oauth@gmail.com
   - test+github@gmail.com
   - etc.

2. **Same account across providers**: Users with same email can link providers later

3. **Production security**: Move OAuth to backend for security
   - Never expose client secrets in frontend
   - Exchange code for token on backend only
   - Store tokens in httpOnly cookies

4. **User management**: Users created via OAuth are in localStorage (dev mode)
   - For production: use real database
   - Link OAuth accounts to existing users

---

## 🎓 Learning Resources

- [Google OAuth Docs](https://developers.google.com/identity/protocols/oauth2)
- [GitHub OAuth Docs](https://docs.github.com/en/developers/apps/building-oauth-apps)
- [Microsoft OAuth Docs](https://learn.microsoft.com/azure/active-directory/develop/)
- [Apple Sign In Docs](https://developer.apple.com/sign-in-with-apple/)
- [OAuth 2.0 Spec](https://tools.ietf.org/html/rfc6749)

---

## ❓ FAQ

**Q: Do I need to set up OAuth credentials?**  
A: No, it works in mock mode. But for real authentication, yes.

**Q: Can I use just one provider (e.g., only Google)?**  
A: Yes! Just set that one client ID in `.env`.

**Q: Is it secure for production?**  
A: Not yet. This is client-side OAuth. For production, implement backend OAuth endpoints.

**Q: Can users link multiple OAuth accounts?**  
A: Not yet, but it's easy to add. See implementation docs.

**Q: What about refresh tokens?**  
A: Not implemented in this version. For production, add token refresh logic.

---

## 📞 Support

For issues, check:
1. `OAUTH_SETUP.md` - Setup guides
2. `OAUTH_IMPLEMENTATION.md` - Technical details
3. Browser console - Error messages
4. `.env` file - Credentials are set correctly

---

**Status**: ✅ Ready to use  
**Mode**: Mock by default, Real OAuth with credentials  
**Last Updated**: 2026-06-17
