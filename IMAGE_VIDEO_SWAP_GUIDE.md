# Image & Video Swap Guide

## Easy Drag-and-Drop Image/Video Management

This guide will help you quickly swap out images and videos on The Sweet Tooth Chocolate Factory showcase page.

---

## 🎯 Quick Start

### Step 1: Add Your New Image/Video
1. Place your new image or video file in the `src/assets/` folder
2. Supported formats:
   - **Images**: `.png`, `.jpg`, `.jpeg`, `.webp`, `.svg`
   - **Videos**: `.mp4`, `.webm`, `.mov`

### Step 2: Update the Configuration
1. Open `src/imageConfig.js`
2. Find the section you want to update (see sections below)
3. Replace the import path with your new file
4. Save the file

### Step 3: See Your Changes
- If the dev server is running, changes will appear automatically
- If not, run `pnpm run dev` to start the development server
- Build for production with `pnpm run build`

---

## 📸 Image Sections Reference

### Hero Section
**Location in file**: Line ~18  
**Current image**: `enhanced_chanel_chocolate_purse.png`  
**How to swap**:
```javascript
// Before:
import heroImage from './assets/enhanced_chanel_chocolate_purse.png'

// After:
import heroImage from './assets/YOUR_NEW_IMAGE.png'
```

---

### Custom Packaging Section (3 images)
**Location in file**: Lines ~23-25  
**Current images**: 
- `enhanced_muchogustomunchprivatelabel.png` (Private Label)
- `enhanced_branded_oreos.png` (Branded Oreos)
- `enhanced_marshmallow_sticks.png` (Marshmallow Sticks)

**How to swap**:
```javascript
// Replace any of these:
import packagingImage1 from './assets/YOUR_NEW_PACKAGING_1.png'
import packagingImage2 from './assets/YOUR_NEW_PACKAGING_2.png'
import packagingImage3 from './assets/YOUR_NEW_PACKAGING_3.png'
```

---

### Edible Logos Section (2 images)
**Location in file**: Lines ~30-31  
**Current images**: 
- `enhanced_chocolates_with_logos.png`
- `enhanced_chocolate_molds.png`

**How to swap**:
```javascript
import edibleLogosImage1 from './assets/YOUR_NEW_LOGO_IMAGE_1.png'
import edibleLogosImage2 from './assets/YOUR_NEW_LOGO_IMAGE_2.png'
```

---

### Occasions Section (2 images)
**Location in file**: Lines ~36-37  
**Current images**: 
- `enhanced_occasions.png` (Main occasions grid)
- `enhanced_baby_chocolate.png` (Baby chocolate)

**How to swap**:
```javascript
import occasionsMainImage from './assets/YOUR_NEW_OCCASIONS.png'
import occasionsBabyImage from './assets/YOUR_NEW_BABY_IMAGE.png'
```

---

### Social Proof B2B - Trusted by Leading Brands (4 images)
**Location in file**: Lines ~42-47  
**Current images**: 
- `enhanced_social_1.png`
- `enhanced_social_2.png`
- `enhanced_social_3.png` (Black luxury box - reverted from white)
- `enhanced_social_4.png`

**How to swap**:
```javascript
import socialB2B1 from './assets/YOUR_B2B_IMAGE_1.png'
import socialB2B2 from './assets/YOUR_B2B_IMAGE_2.png'
import socialB2B3 from './assets/YOUR_B2B_IMAGE_3.png'
import socialB2B4 from './assets/YOUR_B2B_IMAGE_4.png'
```

---

### Social Proof B2C - Customer Love (4 images)
**Location in file**: Lines ~52-55  
**Current images**: 
- `001.webp`
- `002.webp`
- `003.webp`
- `004.webp`

**How to swap**:
```javascript
import socialB2C1 from './assets/YOUR_B2C_IMAGE_1.png'
import socialB2C2 from './assets/YOUR_B2C_IMAGE_2.png'
import socialB2C3 from './assets/YOUR_B2C_IMAGE_3.png'
import socialB2C4 from './assets/YOUR_B2C_IMAGE_4.png'
```

---

### Edible Messages & Frames Section (3 images) 🆕
**Location in file**: Lines ~60-62  
**Current images**: 
- `enhanced_chocolate_frame_1.png` (Key to Success frame)
- `enhanced_chocolate_frame_2.png` (Happy Holidays frame)
- `enhanced_chocolate_frame_3.png` (YourCo Holiday frame)

**How to swap**:
```javascript
import chocolateFrame1 from './assets/YOUR_FRAME_IMAGE_1.png'
import chocolateFrame2 from './assets/YOUR_FRAME_IMAGE_2.png'
import chocolateFrame3 from './assets/YOUR_FRAME_IMAGE_3.png'
```

---

### Displays Section
**Location in file**: Line ~67  
**Current image**: `enhanced_chocolate_shoes_makeup.png`

**How to swap**:
```javascript
import displaysImage from './assets/YOUR_NEW_DISPLAY_IMAGE.png'
```

---

## 🎥 Video Sections

### Behind the Scenes Videos (2 placeholders)
**Location in file**: Lines ~73-74  
**Current state**: Placeholders (no videos)

**How to add videos**:
1. Place your video files in `src/assets/`
2. Update the exports:
```javascript
// Before:
export const video1 = null
export const video2 = null

// After:
export const video1 = './assets/chocolate-tempering.mp4'
export const video2 = './assets/enrobing-packaging.mp4'
```

---

## 💡 Pro Tips

1. **Keep original filenames**: If you name your new file the same as the old one, you don't need to update `imageConfig.js`
2. **Optimize images**: Use compressed images for faster loading (recommended: under 500KB per image)
3. **Consistent aspect ratios**: Keep similar aspect ratios to the original images for best results
4. **Test locally first**: Always preview changes with `pnpm run dev` before building for production
5. **Sweet Tooth Logo**: Always include The Sweet Tooth logo on packaging and boxes (can be different colors)

---

## 🔧 Troubleshooting

**Image not showing up?**
- Check that the file path is correct
- Make sure the file is in the `src/assets/` folder
- Verify the file extension matches the import statement
- Try refreshing the browser

**Build errors?**
- Check for typos in file paths
- Ensure all imported files exist
- Run `pnpm run build` to see detailed error messages

---

## 📞 Need Help?

If you encounter any issues:
1. Check the browser console for error messages
2. Verify all file paths in `imageConfig.js`
3. Ensure the dev server is running with `pnpm run dev`

---

**Last Updated**: October 15, 2025  
**Version**: 3.0  
**New in this version**: Added Edible Messages & Frames section, reverted luxury box to original black variant

