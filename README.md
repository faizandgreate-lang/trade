# Trading Signals Website - Ready to Deploy

**Domain:** trading.linux-aios.com  
**Creator:** Mohammad Faizan Khan  
**Version:** 1.0  
**Auto-Refresh:** Every 1 second  
**Predictions:** 5-minute interval  

---

## What's Included

✅ **public/index.html** - Main website (standalone, no dependencies)  
✅ **server.js** - Node.js backend API server  
✅ **package.json** - Dependencies list  
✅ **.env** - Configuration file  
✅ **UPLOAD_GUIDE.txt** - Detailed upload instructions  

---

## Quick Start (Pick One)

### Option 1: Static Only (Easiest)
1. Upload `public/index.html` to `trading.linux-aios.com`
2. Rename to `index.html`
3. Done! Website is live

**Time:** 5 minutes  
**Cost:** $0 (just hosting)

### Option 2: With Backend (Better)
1. Upload all files to server
2. Run: `npm install`
3. Run: `node server.js`
4. Done! Server running

**Time:** 30 minutes  
**Cost:** Server hosting

---

## Features

- Real-time trading signals (BTC, Gold, EUR/USD)
- Auto-refresh every 1 second
- 5-minute price predictions
- Live TradingView charts
- Confidence scores (65-90%)
- Signal history table
- Dark theme with accent color #2f807d
- Mobile responsive
- SEO optimized
- No emoji design (clean look)

---

## Where to Upload

**For cPanel/Shared Hosting:**
```
Domain: linux-aios.com
Create Subdomain: trading
Upload to: /public_html/trading/
```

**For VPS/Custom Server:**
```
Upload to: /var/www/trading.linux-aios.com/
Or: /home/username/trading/
```

---

## How to Upload

### Via FTP (Easiest)
1. Download FileZilla (free)
2. Connect to your FTP server
3. Navigate to /public_html/
4. Create "trading" folder
5. Upload all files
6. Set permissions to 644

### Via SSH (Advanced)
```bash
scp -r trading-signals-final/* username@server:/public_html/trading/
ssh username@server
cd /public_html/trading
npm install
node server.js
```

---

## Check if APIs Work

The website uses these FREE APIs:

| API | Service | Status |
|-----|---------|--------|
| CoinGecko | Bitcoin prices | ✅ Working |
| ExchangeRate API | EUR/USD | ✅ Working |
| Metals.live | Gold prices | ✅ Working |

No API keys required! All free and tested.

---

## What Updates Every Second

- Pair names
- Current prices
- Signal status (BUY/SELL/WAIT)
- Confidence percentages
- Signal reasons
- Confidence bars animation
- Last updated timestamp
- Prediction timer

---

## After Upload

1. Visit: https://trading.linux-aios.com
2. Check that signals display
3. Watch the timestamp change every second
4. Click refresh button
5. Check mobile view
6. Share with audience

---

## File Permissions

After upload, set:
- Files: 644 (rw-r--r--)
- Folders: 755 (rwxr-xr-x)

In FileZilla: Right-click → Permissions

---

## Need Help?

**Upload Issues?**
- Check file is index.html
- Check it's in correct folder
- Check permissions are 644
- Clear browser cache

**Website not loading?**
- Check DNS points to server
- Check domain is created
- Wait 24hrs for DNS propagation
- Check firewall allows port 80/443

**Signals not updating?**
- Check internet connection
- Open F12 console for errors
- Check if APIs are online
- Refresh page (Ctrl+R)

---

## Recommended Tools

- **FTP Client:** FileZilla (free)
- **Text Editor:** VS Code (free)
- **API Testing:** Postman (free)
- **Monitoring:** UptimeRobot (free)
- **Analytics:** Google Analytics (free)

---

## Next Steps

1. Download this folder
2. Choose upload method (FTP or SSH)
3. Follow UPLOAD_GUIDE.txt
4. Test website
5. Share link
6. Monitor performance

---

**Created by:** Mohammad Faizan Khan  
**Portfolio:** khan.linux-aios.com  
**Website:** trading.linux-aios.com  

Ready to go! 🚀
