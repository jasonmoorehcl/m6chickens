# 🏆 Leaderboard Setup Guide

Quick guide to get your online leaderboard working in 5 minutes!

---

## ⚡ Quick Start (JSONBin.io - Recommended)

### Step 1: Create Free Account
1. Go to **https://jsonbin.io**
2. Click **"Sign Up"** (no credit card required)
3. Verify your email

### Step 2: Create Your Leaderboard Bin
1. Once logged in, click **"Create Bin"**
2. **Name**: "M6 Chickens Leaderboard"
3. **Content**: Paste this:
```json
{
  "scores": []
}
```
4. Click **"Create"**

### Step 3: Get Your Credentials
1. After creating the bin, you'll see a **Bin ID** (looks like `6760a1b1acd3cb34a8b8e7f1`)
   - Copy this!
2. Go to the **"API Keys"** tab in the top menu
3. Copy your **Master Key** (looks like `$2a$10$abc123xyz...`)

### Step 4: Update Your Game
1. Open `index.html` in a text editor
2. Find this section (around line 346):
```javascript
const LEADERBOARD_CONFIG = {
    binId: '6760a1b1acd3cb34a8b8e7f1', // Demo bin - replace with your own!
    apiKey: '$2a$10$demo', // Replace with your own API key
    maxEntries: 100,
    useLocalStorage: true
};
```
3. Replace the `binId` with YOUR bin ID
4. Replace the `apiKey` with YOUR API key
5. Save the file

### Step 5: Test It!
1. Open `index.html` in your browser
2. Play the game and get a score
3. Enter your name when prompted
4. Click **"VIEW LEADERBOARD"** - you should see your score!

---

## 🎉 That's It!

Your leaderboard is now live and will work for anyone who plays your game!

---

## 🌐 Deploy to GitHub Pages

Once your leaderboard is set up, deploy to GitHub Pages so anyone can play:

```bash
# Initialize git repository
git init
git add .
git commit -m "M6 Chickens game with leaderboard"

# Create GitHub repository
# Go to github.com and create a new repository named "m6-chickens"

# Push to GitHub
git remote add origin https://github.com/YOUR_USERNAME/m6-chickens.git
git branch -M main
git push -u origin main

# Enable GitHub Pages
# Go to repository Settings → Pages
# Source: Deploy from branch "main"
# Folder: / (root)
# Save
```

Your game will be live at: `https://YOUR_USERNAME.github.io/m6-chickens/`

---

## 📊 Free Tier Limits

**JSONBin.io Free Tier:**
- ✅ 100 API requests per minute
- ✅ 3 bins (more than enough)
- ✅ Unlimited reads
- ✅ No credit card required
- ✅ No expiration

For a personal game, this is **more than enough**. Even with 100 players, you're well within limits.

---

## 🔒 Security Notes

This setup is intentionally **simple and open** for ease of use:
- ❌ No authentication required to submit scores (anyone can play)
- ❌ No cheat prevention (trust system)
- ✅ Perfect for friends/family games
- ✅ Easy to set up and maintain

If you need more security (public game with thousands of players), consider:
- Adding score validation
- Using a proper backend (Firebase, Supabase, etc.)
- Implementing rate limiting

---

## 🆘 Troubleshooting

### "Leaderboard not loading"
- Check browser console for errors (F12 → Console)
- Verify your Bin ID and API key are correct
- Make sure your JSONBin.io bin is set to "Public" access

### "Score not submitting"
- Check your API key permissions (should have write access)
- Verify internet connection
- The game will automatically fall back to localStorage if API fails

### "CORS errors"
- JSONBin.io has CORS enabled by default
- If using a different service, ensure CORS is allowed

---

## 🎮 Alternative: Use localStorage Only

Don't want cloud leaderboard? No problem!

The game **already works** with localStorage-only mode. Just don't set up JSONBin.io, and it will automatically:
- ✅ Save scores locally on each device
- ✅ Display local leaderboard
- ❌ Won't sync between devices/players

This is great for:
- Single-player personal best tracking
- Offline play
- Zero setup required

---

## 🔄 Alternative Setup: GitHub Gist

If you prefer GitHub (completely free, you own the data):

1. Create a GitHub Gist at https://gist.github.com
2. Name: `m6-leaderboard.json`
3. Content: `{"scores": []}`
4. Get GitHub Personal Access Token with `gist` scope
5. Update fetch URLs in `index.html` to use GitHub Gist API

GitHub Gist is great for:
- Version control of scores
- Complete data ownership
- No third-party service

---

## 💡 Pro Tips

1. **Share your game URL** with friends to compete on the same leaderboard
2. **Monitor your bin** at JSONBin.io to see who's playing
3. **Export scores** from JSONBin.io anytime (JSON format)
4. **Set maxEntries** to 50 instead of 100 for faster loading (optional)
5. **Add custom messages** for top scorers in the game code

---

## 📞 Need Help?

Check the main README.md for more details or open an issue on GitHub!

**Happy gaming! 🐔🏃‍♂️🐕🍺**
