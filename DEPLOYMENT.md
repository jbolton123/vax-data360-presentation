# Deployment Information

## 🌐 Live URLs

**Production Site**: https://jbolton123.github.io/vax-data360-presentation/

**GitHub Repository**: https://github.com/jbolton123/vax-data360-presentation

## 📊 Deployment Status

- ✅ Repository created: `jbolton123/vax-data360-presentation`
- ✅ GitHub Pages enabled
- ✅ Deployment in progress (typically takes 1-2 minutes)
- ✅ HTTPS enforced by default

## 🔄 How to Update

### Method 1: Direct File Edit on GitHub
1. Go to https://github.com/jbolton123/vax-data360-presentation
2. Click on `index.html`
3. Click the pencil icon (Edit)
4. Make your changes
5. Click "Commit changes"
6. Wait 1-2 minutes for GitHub Pages to rebuild

### Method 2: Local Development + Push
```bash
# Clone the repo
git clone https://github.com/jbolton123/vax-data360-presentation.git
cd vax-data360-presentation

# Make your edits to index.html

# Commit and push
git add index.html
git commit -m "Update presentation content"
git push origin main

# Site will rebuild automatically in 1-2 minutes
```

## 📱 Share Links

**Quick Share**: https://jbolton123.github.io/vax-data360-presentation/

**With QR Code**: Generate at https://qr.io/ using the URL above

**Embed in Email**:
```
View the Vax × Salesforce Data360 presentation:
https://jbolton123.github.io/vax-data360-presentation/
```

## 🎯 Features

- **No server required** - Static hosting via GitHub Pages
- **Free hosting** - Forever free with GitHub
- **HTTPS enabled** - Secure by default
- **Fast CDN** - Distributed globally via GitHub's infrastructure
- **Automatic deploys** - Every commit triggers a rebuild

## 📊 Analytics (Optional)

To add Google Analytics:

1. Get your GA4 tracking ID
2. Edit `index.html`
3. Add before `</head>`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

## 🔒 Access Control

**Public Access**: Anyone with the link can view

**To make private**:
1. Go to repo Settings
2. Change visibility to Private
3. Share access with specific GitHub users
4. They'll need to be logged in to view

## 🐛 Troubleshooting

**Site not loading?**
- Wait 2-3 minutes after first deploy
- Check https://github.com/jbolton123/vax-data360-presentation/deployments
- Clear browser cache (Cmd+Shift+R on Mac)

**Changes not appearing?**
- Wait 1-2 minutes for rebuild
- Hard refresh browser (Cmd+Shift+R)
- Check commit went to `main` branch

**404 Error?**
- Ensure file is named `index.html` (not `Index.html`)
- Check GitHub Pages is enabled in repo settings
- Verify branch is set to `main` in Pages settings

## 📞 Support

For issues or questions:
- Check deployment status: https://github.com/jbolton123/vax-data360-presentation/deployments
- GitHub Pages docs: https://docs.github.com/en/pages

---

**Deployment Date**: 2026-05-07  
**Deployed By**: Jack Bolton  
**Initial Commit**: c46b981
