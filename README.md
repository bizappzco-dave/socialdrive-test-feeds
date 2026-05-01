# SocialDrive AI — Test RSS Feeds for Sociamonials

**Created:** 2026-05-01  
**Purpose:** Test different RSS image formats to see what Sociamonials accepts

---

## Test Feeds

### 1. `rss-enclosure.xml`
**Approach:** Uses `<enclosure>` tag (standard RSS 2.0)

```xml
<enclosure url="https://images.unsplash.com/..." type="image/jpeg" length="0" />
```

**Tests:** Does Sociamonials pull images from the enclosure tag?

---

### 2. `rss-media-content.xml`
**Approach:** Uses `<media:content>` tag (Media RSS extension)

```xml
<media:content url="https://images.unsplash.com/..." type="image/jpeg" medium="image" />
<media:thumbnail url="https://images.unsplash.com/...?w=300" />
```

**Tests:** Does Sociamonials support Media RSS tags?

---

### 3. `rss-og-link.xml`
**Approach:** Links to external pages (expects OG image tags)

```xml
<link>https://images.unsplash.com/photo-...</link>
```

**Tests:** Does Sociamonials pull images from Open Graph tags on linked pages?

---

## How to Test

### Option A: Host on GitHub Pages (Free, Easy)

1. **Push these files to a GitHub repo:**
   ```bash
   cd /home/dpmcg/.openclaw/workspace/projects/SocialDrive_AI/test-rss-feeds/
   git init
   git add .
   git commit -m "Test RSS feeds for Sociamonials"
   # Push to a new repo
   ```

2. **Enable GitHub Pages:**
   - Go to repo Settings → Pages
   - Enable on `main` branch
   - Your feeds will be at: `https://[username].github.io/[repo]/rss-enclosure.xml`

3. **Add to Sociamonials:**
   - Go to RSS Feed Editor
   - Add each feed URL
   - See which format works!

---

### Option B: Host on Vercel (If You Have Vercel Set Up)

1. **Create a simple Next.js app:**
   ```bash
   npx create-next-app@14 socialdrive-test
   cd socialdrive-test
   ```

2. **Add these files to `/public/` folder**

3. **Deploy to Vercel:**
   ```bash
   vercel deploy
   ```

4. **Feeds will be at:** `https://[project].vercel.app/rss-enclosure.xml`

---

### Option C: Use a Public URL (Quick Test)

If you have any web server or cloud storage:
- Upload the XML files
- Get public URLs
- Add to Sociamonials

---

## What to Look For

When you add each feed to Sociamonials, check:

1. **Does the image appear in the preview?**
2. **Does it post correctly to X/LinkedIn/Instagram?**
3. **Is the caption (title + description) preserved?**
4. **Are emojis and hashtags preserved?**
5. **Does "From [domain]" appear? Can it be hidden?**

---

## Test Results Template

```
## rss-enclosure.xml
- [ ] Image detected: Yes/No
- [ ] Posted to X: Yes/No
- [ ] Posted to LinkedIn: Yes/No
- [ ] Posted to Instagram: Yes/No
- [ ] Caption preserved: Yes/No
- [ ] Emojis preserved: Yes/No
- [ ] Hashtags preserved: Yes/No
- [ ] "From [domain]" shown: Yes/No

## rss-media-content.xml
- [ ] Image detected: Yes/No
- [ ] Posted to X: Yes/No
- [ ] Posted to LinkedIn: Yes/No
- [ ] Posted to Instagram: Yes/No
- [ ] Caption preserved: Yes/No
- [ ] Emojis preserved: Yes/No
- [ ] Hashtags preserved: Yes/No
- [ ] "From [domain]" shown: Yes/No

## rss-og-link.xml
- [ ] Image detected: Yes/No
- [ ] Posted to X: Yes/No
- [ ] Posted to LinkedIn: Yes/No
- [ ] Posted to Instagram: Yes/No
- [ ] Caption preserved: Yes/No
- [ ] Emojis preserved: Yes/No
- [ ] Hashtags preserved: Yes/No
- [ ] "From [domain]" shown: Yes/No
```

---

## Images Used

All test images are from Unsplash (free to use):
- Barber/shop themed images
- 1080x1080 resolution (Instagram square)
- Public domain / CC0 license

---

## Next Steps

1. **Host the feeds** (GitHub Pages recommended)
2. **Add to Sociamonials** (one at a time)
3. **Document results** (use template above)
4. **Report back** — we'll use the winning format for SocialDrive!

---

**Questions?** Check the main build spec or reach out in the next session.
