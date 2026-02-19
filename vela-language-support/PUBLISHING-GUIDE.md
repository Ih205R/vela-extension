# Complete Guide to Publishing Vela Extension to VS Code Marketplace

This guide will walk you through all the steps needed to publish your Vela Language Support extension to the Visual Studio Code Marketplace, making it available to everyone.

## 📋 Prerequisites Checklist

Before you begin, make sure you have:
- [x] A working extension (vela-language-support-0.0.1.vsix)
- [ ] A Microsoft account (Outlook, Hotmail, or Live account)
- [ ] An Azure DevOps account
- [ ] A unique publisher name

## 🚀 Step-by-Step Publishing Process

### Step 1: Create a Microsoft Account (if you don't have one)

1. Go to https://signup.live.com/
2. Create a new Microsoft account (or use an existing one)
3. Verify your email address

### Step 2: Create an Azure DevOps Organization

1. Go to https://dev.azure.com/
2. Sign in with your Microsoft account
3. Click **"+ New organization"**
4. Choose a name for your organization (e.g., "vela-dev")
5. Choose a region close to you
6. Click **"Continue"**

### Step 3: Create a Personal Access Token (PAT)

This is the most important step for publishing:

1. In Azure DevOps, click on your profile icon (top right)
2. Click **"Personal access tokens"** or **"Security"**
3. Click **"+ New Token"**
4. Configure the token:
   - **Name**: `VS Code Marketplace Publisher` (or any descriptive name)
   - **Organization**: Select your organization
   - **Expiration**: Choose 90 days, 1 year, or custom
   - **Scopes**: Click **"Show all scopes"**
   - Scroll down to **"Marketplace"**
   - Check **"Acquire"** and **"Manage"** (or select "Full access")
5. Click **"Create"**
6. **IMPORTANT**: Copy the token immediately and save it somewhere safe
   - You won't be able to see it again!
   - Save it in a password manager or secure note

### Step 4: Create a Publisher Account

1. Go to https://marketplace.visualstudio.com/
2. Click **"Publish extensions"** at the top
3. Sign in with your Microsoft account
4. Click **"Create publisher"**
5. Fill in the publisher information:
   - **Name**: A unique identifier (e.g., `ihor-romanenko`, `vela-dev`, `your-username`)
     - This will be part of your extension ID
     - Must be unique across the marketplace
     - Cannot be changed later, so choose carefully!
   - **Display Name**: Human-readable name (e.g., "Ihor Romanenko")
   - **Email**: Your contact email
   - **Logo**: Optional (can upload later)
   - **Description**: Brief description of who you are
6. Click **"Create"**

### Step 5: Update Your Extension's package.json

Before publishing, update the publisher name in your extension:

1. Open `package.json`
2. Change the `publisher` field to your publisher name from Step 4:
   ```json
   {
     "publisher": "your-publisher-name"
   }
   ```
3. **Optional but Recommended**: Add additional fields:
   ```json
   {
     "name": "vela-language-support",
     "displayName": "Vela Language Support",
     "description": "Language support for Vela programming language including file icons and syntax highlighting",
     "version": "0.0.1",
     "publisher": "your-publisher-name",
     "icon": "icons/vela-128.png",
     "repository": {
       "type": "git",
       "url": "https://github.com/yourusername/vela-language-support"
     },
     "bugs": {
       "url": "https://github.com/yourusername/vela-language-support/issues"
     },
     "homepage": "https://github.com/yourusername/vela-language-support#readme",
     "keywords": [
       "vela",
       "language",
       "syntax",
       "highlighting",
       "icons"
     ],
     "engines": {
       "vscode": "^1.80.0"
     }
   }
   ```

### Step 6: Prepare an Extension Icon (Optional but Recommended)

The marketplace displays an icon for your extension. Add a 128x128 PNG icon:

1. Convert your `vela-exact.svg` to PNG (128x128 pixels)
2. Save it as `icons/vela-128.png` or create a square version
3. Add to `package.json`:
   ```json
   "icon": "icons/vela-128.png"
   ```

**Quick conversion command:**
```bash
# If you have ImageMagick installed:
convert icons/vela-exact.svg -resize 128x128 icons/vela-128.png

# Or use an online converter:
# https://cloudconvert.com/svg-to-png
```

### Step 7: Repackage Your Extension

After updating package.json, rebuild the package:

```bash
cd /Users/ihorromanenko/Documents/Vela-exten/vela-language-support

# Compile TypeScript
npm run compile

# Package extension
vsce package
```

This creates a new `vela-language-support-0.0.1.vsix` file with your publisher name.

### Step 8: Login with vsce

Now connect vsce to your publisher account:

```bash
# Login to the marketplace
vsce login your-publisher-name
```

When prompted:
- Enter your Personal Access Token (PAT) from Step 3
- Press Enter

You should see: **"Successfully logged in as your-publisher-name"**

### Step 9: Publish Your Extension! 🚀

Now you're ready to publish:

```bash
# Publish the extension
vsce publish
```

The command will:
1. Validate your extension
2. Upload it to the marketplace
3. Show you the marketplace URL

**Alternative**: Publish with a specific version:
```bash
# Publish and bump version
vsce publish patch  # 0.0.1 → 0.0.2
vsce publish minor  # 0.0.1 → 0.1.0
vsce publish major  # 0.0.1 → 1.0.0
```

### Step 10: Verify Your Published Extension

1. Go to https://marketplace.visualstudio.com/
2. Search for "Vela Language Support"
3. Or go directly to: `https://marketplace.visualstudio.com/items?itemName=your-publisher-name.vela-language-support`
4. Verify:
   - ✅ Extension appears in search results
   - ✅ Icon is displayed correctly
   - ✅ Description is accurate
   - ✅ README is properly formatted
   - ✅ Install button works

## 📦 What Happens After Publishing?

- **Processing Time**: 5-10 minutes for the extension to appear
- **Installation**: Users can now install via:
  ```bash
  code --install-extension your-publisher-name.vela-language-support
  ```
- **Updates**: Any future updates will notify users automatically
- **Statistics**: You can see install counts and ratings in your publisher dashboard

## 🔄 Publishing Updates

When you want to release a new version:

1. Make your changes
2. Update the version in `package.json`:
   ```json
   "version": "0.0.2"
   ```
3. Update `CHANGELOG.md` with new features
4. Recompile and publish:
   ```bash
   npm run compile
   vsce publish
   ```

Or use the automatic version bump:
```bash
vsce publish patch  # Bug fixes: 0.0.1 → 0.0.2
vsce publish minor  # New features: 0.0.1 → 0.1.0
vsce publish major  # Breaking changes: 0.0.1 → 1.0.0
```

## 🛠️ Managing Your Extension

### View Statistics

1. Go to https://marketplace.visualstudio.com/manage
2. Sign in with your Microsoft account
3. View:
   - Total installs
   - Active installs
   - Ratings and reviews
   - Download stats

### Update Extension Details

1. Go to https://marketplace.visualstudio.com/manage
2. Click on your extension
3. You can update:
   - Display name
   - Description
   - Categories
   - Tags
   - Q&A and Reviews settings

### Unpublish Extension (if needed)

```bash
vsce unpublish your-publisher-name.vela-language-support
```

**Warning**: This removes the extension from the marketplace entirely.

## 🐛 Troubleshooting Common Issues

### Error: "Missing publisher name"
- **Solution**: Add `"publisher": "your-name"` to package.json

### Error: "Personal Access Token verification failed"
- **Solution**: Create a new PAT with "Marketplace (Manage)" scope

### Error: "Extension name already exists"
- **Solution**: Choose a different extension name or publisher name

### Error: "Icon not found"
- **Solution**: Make sure the icon path in package.json is correct

### Extension not appearing in search
- **Solution**: Wait 5-10 minutes, clear browser cache, or search by full extension ID

## ✅ Pre-Publishing Checklist

Before you publish, verify:

- [ ] Publisher account created
- [ ] Personal Access Token (PAT) generated and saved
- [ ] `package.json` updated with publisher name
- [ ] Extension icon added (optional but recommended)
- [ ] README.md is complete and well-formatted
- [ ] CHANGELOG.md documents the initial release
- [ ] LICENSE file is present
- [ ] Extension compiles without errors
- [ ] Extension tested locally
- [ ] Unique extension name chosen

## 📞 Getting Help

If you encounter issues:

- **VS Code Publishing Docs**: https://code.visualstudio.com/api/working-with-extensions/publishing-extension
- **VS Code Extension API**: https://code.visualstudio.com/api
- **Stack Overflow**: Tag your question with `vscode-extensions`
- **VS Code GitHub**: https://github.com/microsoft/vscode

## 🎉 Congratulations!

Once published, your Vela Language Support extension will be available to millions of VS Code users worldwide! 

Users can install it with:
```bash
code --install-extension your-publisher-name.vela-language-support
```

Or by searching "Vela Language Support" in the Extensions marketplace.

---

## Quick Reference Commands

```bash
# Login to marketplace
vsce login your-publisher-name

# Publish extension
vsce publish

# Publish with version bump
vsce publish patch   # 0.0.1 → 0.0.2
vsce publish minor   # 0.0.1 → 0.1.0
vsce publish major   # 0.0.1 → 1.0.0

# Show extension info
vsce show your-publisher-name.vela-language-support

# Unpublish extension
vsce unpublish your-publisher-name.vela-language-support
```

Good luck with your extension! 🚀
