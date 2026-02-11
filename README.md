# Beacon of New Beginnings - Privacy Policy

This is a standalone privacy policy page for the Beacon of New Beginnings mobile app.

## Deployment to Netlify

### Option 1: Netlify Drop (Easiest)
1. Go to https://app.netlify.com/drop
2. Drag and drop this entire folder
3. Your site will be live immediately at a random netlify.app URL
4. You can then customize the domain name in Netlify settings

### Option 2: Git Deployment
1. Create a new repository on GitHub
2. Push this folder to the repository
3. Go to https://app.netlify.com
4. Click "Add new site" > "Import an existing project"
5. Connect your GitHub account and select the repository
6. Netlify will automatically detect the settings from netlify.toml
7. Click "Deploy site"

### Option 3: Netlify CLI
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy
netlify deploy --prod
```

## After Deployment

1. Get your Netlify URL (e.g., `https://beacon-privacy.netlify.app`)
2. Update the app constants in the Beacon app:
   - File: `lib/constants/app_constants.dart`
   - Change `privacyPolicyUrl` to your new Netlify URL

## Custom Domain (Optional)

If you want to use `privacy.beaconnewbeginnings.org`:
1. Go to your Netlify site settings
2. Click "Domain management"
3. Add custom domain
4. Follow Netlify's instructions to update DNS records

## Files

- `index.html` - The privacy policy page
- `netlify.toml` - Netlify configuration
- `README.md` - This file
