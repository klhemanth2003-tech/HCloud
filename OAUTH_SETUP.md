# OAuth Login Setup Guide for HCloud

This guide explains how to set up OAuth authentication for Google, GitHub, Microsoft, and Apple Sign-In with HCloud.

## Features Implemented

- ✅ OAuth redirects to provider authentication pages
- ✅ Email selection during login (user chooses email from provider)
- ✅ Automatic user provisioning after OAuth completion
- ✅ CSRF protection with state verification
- ✅ Callback handling for all providers
- ✅ Loading states and error handling
- ✅ Works on both Login and Register pages

## How It Works

1. User clicks "Continue with [Provider]" button
2. User is redirected to provider's login/authorization page
3. User selects email and authorizes the app
4. Provider redirects back to `http://localhost:3000/auth/callback/[provider]`
5. App exchanges code for user data
6. User is automatically logged in and redirected to dashboard

## Setup Instructions

### Prerequisites

- Node.js 14+
- React 18+
- Create `.env` file (copy from `.env.example`)

### Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project
3. Enable **Google+ API**
4. Go to **Credentials** → **Create Credentials** → **OAuth 2.0 Client ID** (Web Application)
5. Add authorized redirect URI:
   - Development: `http://localhost:3000/auth/callback/google`
   - Production: `https://yourdomain.com/auth/callback/google`
6. Copy the **Client ID** to `.env`:
   ```
   REACT_APP_GOOGLE_CLIENT_ID=your_client_id_here
   ```

### GitHub OAuth Setup

1. Go to [GitHub Settings → Developer settings](https://github.com/settings/developers)
2. Click **New OAuth App**
3. Fill in the form:
   - Application name: HCloud
   - Homepage URL: `http://localhost:3000`
   - Authorization callback URL: `http://localhost:3000/auth/callback/github`
4. Copy the **Client ID** to `.env`:
   ```
   REACT_APP_GITHUB_CLIENT_ID=your_client_id_here
   ```

### Microsoft OAuth Setup

1. Go to [Azure Portal](https://portal.azure.com)
2. Navigate to **Azure Active Directory** → **App registrations**
3. Click **New registration**
4. Fill in:
   - Name: HCloud
   - Supported account types: Multi-tenant
5. Go to **Certificates & secrets** → **New client secret**
6. Go to **API permissions** → **Add a permission** → **Microsoft Graph** → **Delegated** → Select `User.Read`
7. Go to **Authentication** → Add redirect URI: `http://localhost:3000/auth/callback/microsoft`
8. Copy the **Application (client) ID** to `.env`:
   ```
   REACT_APP_MICROSOFT_CLIENT_ID=your_client_id_here
   ```

### Apple Sign-In Setup

1. Go to [Apple Developer Account](https://developer.apple.com)
2. Go to **Certificates, Identifiers & Profiles** → **Identifiers**
3. Create a new identifier with **App IDs** service
4. Select "Sign In with Apple" capability
5. Go to **Services IDs**
6. Create a new identifier and select "Sign In with Apple"
7. Configure Sign In with Apple:
   - Register your domain: `localhost`
   - Return URL: `http://localhost:3000/auth/callback/apple`
8. Copy the **Services ID** to `.env`:
   ```
   REACT_APP_APPLE_CLIENT_ID=your_services_id_here
   ```

## File Structure

```
src/
├── utils/
│   ├── oauth.js              # OAuth utilities and configuration
│   └── AuthContext.js        # Updated with socialLoginWithData
├── pages/
│   ├── LoginPage.js          # Updated with OAuth redirects
│   ├── RegisterPage.js       # Updated with OAuth redirects
│   └── OAuthCallbackPage.js  # New: OAuth callback handler
└── App.js                    # Updated with callback route
```

## Key Files

### `oauth.js`
- `initiateOAuthLogin(provider)` - Redirect to provider
- `getOAuthCallback(provider)` - Handle callback and verify state
- `fetchOAuthUserData(provider, code)` - Exchange code for user data
- OAuth configuration for all providers

### `OAuthCallbackPage.js`
- Handles OAuth provider callbacks
- Exchanges authorization code for user data
- Shows loading state and error handling
- Redirects to dashboard on success

### `AuthContext.js`
- `socialLoginWithData(userData)` - New method to handle OAuth user data
- Creates or updates user based on provider + email

### `LoginPage.js` & `RegisterPage.js`
- Updated to use `initiateOAuthLogin()` instead of mock login
- Shows "Redirecting..." state during OAuth flow
- Handles OAuth errors gracefully

## Environment Variables

```bash
# Frontend OAuth Client IDs (non-secret, can be in frontend code)
REACT_APP_GOOGLE_CLIENT_ID=...
REACT_APP_GITHUB_CLIENT_ID=...
REACT_APP_MICROSOFT_CLIENT_ID=...
REACT_APP_APPLE_CLIENT_ID=...

# Backend (if implementing backend OAuth for additional security)
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
# ... other secrets
```

## Security Notes

1. **State Parameter**: Used to prevent CSRF attacks
2. **Nonce**: Additional security parameter stored in sessionStorage
3. **Client-Side**: Current implementation is client-side. For production, implement backend OAuth endpoint for:
   - Secure storage of client secrets
   - Server-to-server token exchange
   - Refresh token management

## Testing

### Test with Development URLs

```
http://localhost:3000/login          # Login page
http://localhost:3000/register       # Register page
http://localhost:3000/auth/callback/google      # Test callback
http://localhost:3000/auth/callback/github      # Test callback
```

### Mock Mode

The current implementation includes a mock mode for development without real OAuth credentials. Replace `fetchOAuthUserData()` in `oauth.js` with real API calls for production.

## Production Considerations

1. **Use HTTPS** - Required by all OAuth providers
2. **Backend OAuth** - Implement backend endpoints to securely exchange codes
3. **Token Management** - Store tokens securely (httpOnly cookies)
4. **Refresh Tokens** - Implement refresh token rotation
5. **CORS Configuration** - Configure backend to handle OAuth redirects
6. **Environment Variables** - Never commit `.env` files with real credentials

## Troubleshooting

### "OAuth login failed"
- Check if client IDs are correctly set in `.env`
- Verify redirect URIs match exactly in provider settings
- Ensure HTTPS is used in production

### Callback page shows "No authorization code received"
- Verify provider settings have correct redirect URI
- Check browser console for errors
- Ensure state parameter verification passes

### User not logged in after callback
- Check if AuthContext is properly updated
- Verify user data is being stored in localStorage
- Check localStorage key names in `storage.js`

## Next Steps

1. Add real OAuth backend endpoints
2. Implement secure token storage
3. Add token refresh logic
4. Set up OAuth in production environment
5. Add profile management after OAuth login

## Additional Resources

- [Google OAuth Documentation](https://developers.google.com/identity/protocols/oauth2)
- [GitHub OAuth Documentation](https://docs.github.com/en/developers/apps/building-oauth-apps)
- [Microsoft OAuth Documentation](https://learn.microsoft.com/en-us/azure/active-directory/develop/)
- [Apple Sign In Documentation](https://developer.apple.com/sign-in-with-apple/)
