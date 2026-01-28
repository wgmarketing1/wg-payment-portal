# Wix Embedding Code

After deploying to Vercel, use this code to embed your Payment Portal in Wix.

## Copy This Exact Code

```html
<iframe 
  src="REPLACE_WITH_YOUR_VERCEL_URL"
  width="100%" 
  height="900px" 
  frameborder="0"
  style="border: none; overflow: hidden; min-height: 900px;">
</iframe>
```

## Instructions

1. Deploy your portal to Vercel first
2. Copy your Vercel URL (e.g., `https://wg-payment-portal.vercel.app`)
3. Replace `REPLACE_WITH_YOUR_VERCEL_URL` with your actual URL
4. In Wix Editor: Click "+ Add" → "Embed Code" → "HTML iframe"
5. Paste the iframe code
6. Adjust height if needed (try 800px, 900px, or 1000px)
7. Publish your Wix site

## Example (with actual URL)

```html
<iframe 
  src="https://wg-payment-portal.vercel.app"
  width="100%" 
  height="900px" 
  frameborder="0"
  style="border: none; overflow: hidden;">
</iframe>
```

## Height Recommendations

- **Login page only:** 600px
- **Normal dashboard:** 900px
- **Full-screen experience:** 1200px

## Advanced Options

### Make it responsive:
```html
<div style="position: relative; padding-bottom: 75%; height: 0; overflow: hidden;">
  <iframe 
    src="YOUR_VERCEL_URL"
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: none;">
  </iframe>
</div>
```

### Full page (no scrolling):
```html
<iframe 
  src="YOUR_VERCEL_URL"
  width="100%" 
  height="100vh" 
  frameborder="0"
  style="border: none;">
</iframe>
```

## Testing

1. Visit your Wix page
2. Portal should load inside the frame
3. Test login: admin@portal.com / admin123
4. All functionality should work normally

## Troubleshooting

**Portal not showing?**
- Verify the Vercel URL is correct and live
- Check browser console for errors
- Try a different height value

**Scrolling issues?**
- Increase height to 1000px or 1200px
- Or use the full-page version above

**Login not working?**
- Make sure you replaced PaymentPortal.jsx with your FULL code
- Test the Vercel URL directly (outside Wix) to isolate the issue
