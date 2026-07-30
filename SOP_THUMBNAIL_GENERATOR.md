# 📖 Live Legacy Strong Thumbnail Generator - Standard Operating Procedure

**Version:** 2.0.0  
**Last Updated:** July 23, 2026  
**Status:** Production Ready ✓

---

## Table of Contents

1. [Overview](#overview)
2. [Tech Stack](#tech-stack)
3. [System Architecture](#system-architecture)
4. [Getting Started](#getting-started)
5. [Step-by-Step User Guide](#step-by-step-user-guide)
6. [Understanding Each Field](#understanding-each-field)
7. [Using the Design Prompt Feature](#using-the-design-prompt-feature) ⭐ NEW
8. [Best Practices & Tips](#best-practices--tips)
9. [Customizing Thumbnail Styles](#customizing-thumbnail-styles)
10. [Troubleshooting](#troubleshooting)
11. [Support](#support)

---

## Overview

The **Live Legacy Strong Thumbnail Generator** is an AI-powered tool that automatically creates professional YouTube thumbnails in seconds. It uses advanced AI image generation combined with your base images and customization options to produce eye-catching, conversion-focused thumbnails.

### What It Does
- 🎨 Generates professional YouTube thumbnails (1280x720px)
- 🤖 Uses AI to intelligently position text and design elements
- 📸 Integrates your chosen base image seamlessly
- 🎯 Applies your brand colors automatically
- 💾 Saves all generated thumbnails for your records

### Who Can Use It
- ✅ Non-technical users (no coding required)
- ✅ Content creators & marketers
- ✅ Teams managing YouTube channels
- ✅ Anyone needing professional thumbnails

---

## Tech Stack

### Frontend (User Interface)
- **HTML5** - Web page structure
- **CSS3** - Modern styling and animations
- **Vanilla JavaScript** - Form handling and real-time feedback
- **No frameworks** - Lightweight, fast loading (no React, Vue, etc.)

**Why this matters:** The interface loads instantly in your browser. No complicated setup needed—just open and use.

### Backend (Server/Processing)
- **Node.js** - JavaScript runtime environment
- **Express.js** - Web server framework
- **node-fetch** - Makes API calls to external services

**Why this matters:** Handles all the heavy lifting—validating your input, calling the AI, and returning results.

### Database/Storage
- **uploads.json** - Local file that logs all generated thumbnails
- **baseImages/** folder - Stores your portrait images locally

**Why this matters:** You have a complete history of every thumbnail generated.

### External Services (APIs & AI)

#### 1. **Nano Banana 2 API** (Primary AI Engine)
- **What it is:** Advanced AI image generation service
- **What it does:** Takes your base image + text + colors → generates the final thumbnail
- **Model:** `nano-banana-2` (specialized for design/thumbnail generation)
- **API Endpoint:** `https://api.kie.ai/api/v1/jobs`
- **Authentication:** Bearer token (stored securely in `.env`)
- **Response Time:** 20-60 seconds per thumbnail
- **Cost:** Usage-based pricing (tracked per generation)

#### 2. **Google Drive API** (Image Hosting)
- **What it is:** Cloud storage for your base portrait images
- **What it does:** Hosts the 25 professional portraits used as starting points
- **Access:** Public read-only URLs (no credentials needed to generate)
- **Images:** Publicly accessible, can be viewed directly
- **Status:** Currently read-only (OAuth2 upload not implemented yet)

---

## System Architecture

### How It Works (High-Level Flow)

```
┌─────────────────────┐
│   YOU (Web Browser) │
│  Fill out form      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  Express Server (server.js)             │
│  ✓ Validates your inputs                │
│  ✓ Generates AI hook titles (if needed) │
│  ✓ Prepares the design prompt           │
└──────────┬──────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  Nano Banana 2 AI                       │
│  ✓ Receives base image                  │
│  ✓ Receives text & colors               │
│  ✓ Receives styling prompt              │
│  ✓ Generates thumbnail (20-60 seconds)  │
└──────────┬──────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────┐
│  Generated PNG Image                    │
│  ✓ Returned to you                      │
│  ✓ Logged to uploads.json               │
│  ✓ Ready to download & use              │
└─────────────────────────────────────────┘
```

### Project File Structure

```
thumbnail-generator/
│
├── 📄 index.html
│   └── The web form you see & interact with
│       - Form fields for your inputs
│       - Progress tracking display
│       - Generated thumbnail preview
│       - Download/copy buttons
│
├── 📄 server.js
│   └── The backend "brain" that processes requests
│       - Validates form inputs
│       - Creates AI prompts
│       - Calls Nano Banana API
│       - Polls for results
│       - Logs metadata
│
├── 📄 package.json
│   └── List of dependencies (like a recipe)
│       - What software packages are needed
│       - Version numbers
│
├── 📄 .env
│   └── Secret configuration file (NEVER share)
│       - Nano Banana API key
│       - Google Drive folder ID
│       - Server port
│
├── 📄 .env.example
│   └── Template for .env setup
│       - Shows what variables needed
│       - Safe to share (no secrets)
│
├── 📁 baseImages/
│   └── Folder with 25 professional portrait photos
│       - Your base images to choose from
│       - Used as starting point for thumbnails
│
├── 📄 uploads.json
│   └── Log file of all generated thumbnails
│       - Filename
│       - Title & subtitle used
│       - Image URL
│       - Generation timestamp
│
└── 📄 SOP_THUMBNAIL_GENERATOR.md
    └── This documentation file
```

---

## Getting Started

### Prerequisites
- Node.js version 14 or higher installed
- npm (Node Package Manager - comes with Node.js)
- Internet connection
- Nano Banana API key (provided)

### Initial Setup (One-Time Only)

#### Step 1: Install Dependencies
```bash
cd thumbnail-generator
npm install
```
This downloads all required software packages.

#### Step 2: Create .env Configuration File
```bash
cp .env.example .env
```
This creates your configuration file.

#### Step 3: Update .env with Your Keys
Edit the `.env` file and add:
```
NANO_BANANA_API_KEY=your_api_key_here
GOOGLE_DRIVE_FOLDER_ID=1h781_9DkWsmnZLkpUEqOHjuNgIdA47dw
PORT=3000
NODE_ENV=development
```

**Where to get these:**
- **NANO_BANANA_API_KEY**: Contact your admin or account manager
- **GOOGLE_DRIVE_FOLDER_ID**: Where generated thumbnails are logged (usually provided)
- **PORT**: Leave as 3000 (or change if that port is already in use)

#### Step 4: Start the Server
```bash
npm run dev
```

You'll see:
```
🚀 Thumbnail Generator Server
📍 Running on http://localhost:3000
```

Open your browser to: `http://localhost:3000`

---

## Step-by-Step User Guide

### For Non-Technical Users

#### 1. Open the Application
- Navigate to `http://localhost:3000` in your web browser
- You'll see the **Live Legacy Strong Thumbnail Generator** form

#### 2. Fill Section 1: Video Information

**Content Type** (Choose one)
- **"Specific Title"** - Use this if you already know exactly what text should appear
- **"Video Context"** - Use this if you want AI to generate a catchy headline

**If you chose "Specific Title":**
- Type the exact text you want as the main title
- Example: "How to Build Fast", "The Secret Nobody Talks About"

**If you chose "Video Context":**
- Describe your video topic in 1-2 sentences
- Example: "My video is about getting funded for your startup quickly without giving up equity"
- The AI will generate a catchy hook title automatically

**Subtitle/Keywords** (Optional)
- Add supporting text, separated by commas
- Example: "Fast Funding, No Equity, Startups"
- These become secondary text on your thumbnail
- **Can be left empty** - not required

**Design Prompt** (Optional - For Advanced Customization)
- Detailed styling instructions for your thumbnail design
- This is where you specify exactly how you want the thumbnail to look
- Examples: "Add whiteboard with financial charts", "Person holding a credit card", "Upward arrow with gold gradient"
- **See "Using the Design Prompt Feature" section below for detailed examples**
- Leave empty to use default professional styling

#### 3. Fill Section 2: Image & Design

**Select Base Image** (Required)
- Click the dropdown to see all 25 available portraits
- A preview will appear below
- Choose the image that best matches your video tone
- See [Image Selection Guide](#image-selection-guide) below for recommendations

**Brand Colors** (Optional - Defaults Provided)
- **Primary Color**: The main color for your text and accents (default: #75BF80 green)
- **Secondary Color**: Supporting accent color (default: #FFFFFF white)
- Click the color squares to choose custom colors
- These apply your brand identity to the thumbnail

#### 4. Click "Generate Thumbnail"

The system will:
1. Validate all your inputs ✓
2. Create the AI design prompt ✓
3. Call Nano Banana AI ✓
4. Monitor progress (shows percentage) ✓
5. Return your finished thumbnail ✓

**Typical wait time: 30-60 seconds**

#### 5. Download or Copy Your Result

Once complete, you'll see:
- ✨ Your generated thumbnail (full preview)
- 📋 Image URL (ready to copy)
- ⏰ Generation timestamp
- 📥 Copy button (copies URL to clipboard)

**To download:**
- Right-click the thumbnail image
- Select "Save image as..."
- Choose your location

**To use elsewhere:**
- Click "Copy URL" button
- Paste in YouTube, Slack, email, etc.

---

## Understanding Each Field

### Video Information Section

#### Content Type Toggle

**"Specific Title" Mode**
- **Use when:** You know exactly what text should appear
- **Example inputs:** "Thin Profiles", "How to Scale Fast"
- **What happens:** Your text appears exactly as typed on the thumbnail
- **Best for:** Direct messaging, specific offers, clear calls-to-action

**"Video Context" Mode**
- **Use when:** You want AI to generate a compelling hook
- **Example input:** "I help startups get funded without diluting equity"
- **What happens:** AI creates an engaging headline based on your description
- **Best for:** Explaining complicated topics, needing creativity, testing different hooks

#### Thumbnail Title / Video Context

| Field | Purpose | Example |
|-------|---------|---------|
| **Thumbnail Title** | Exact main text on thumbnail | "How to Build Wealth" |
| **Video Context** | Raw topic description for AI | "My video teaches people how to build generational wealth through real estate" |

#### Subtitle/Keywords (Optional)

- **What it is:** Secondary text that appears on thumbnail
- **Format:** Comma-separated words
- **Placement:** Usually smaller text, positioned by AI
- **Examples:**
  - "Young, Foreign, Repair"
  - "Fast, Easy, Proven"
  - "2024, Ultimate Guide, No BS"
- **Why it matters:** Adds credibility, specificity, and urgency
- **Can be empty:** You can leave this field blank if you don't want subtitle text on your thumbnail

#### Design Prompt (Optional)

- **What it is:** Detailed instructions for AI to customize thumbnail styling and design
- **Use when:** You want more control over how the thumbnail looks beyond just text and colors
- **Format:** Free-form text with descriptive design instructions
- **Examples:**
  - "Add a whiteboard with financial charts in the background"
  - "Person holding an AMEX credit card"
  - "Upward-pointing arrow with gold gradient overlay at 15 degrees"
  - "Tech screen displaying company logo in upper right"
  - "Bold geometric frames around the title text"
  - "Light rays or glow effects emanating from the person"
- **Why it matters:** Allows you to create unique, branded thumbnails that stand out. Transforms generic thumbnails into custom-designed ones that match your vision
- **Leave empty?** Default professional styling will be applied automatically - you don't need this field if you like the standard look

### Image & Design Section

#### Select Base Image

**What this does:** Chooses which person/pose will be on your thumbnail

**The 25 options:**
- 12 "Professional Portrait" series (IMG_0008-IMG_0021)
- 13 expression/pose variants (Challenging, Confirming, Serious, Smiling, etc.)

**How to choose:**
- Match the **emotion** of your content
- Serious content → Serious, Professional images
- Growth/positive content → Smiling, Confident images
- Urgent/warning content → Challenging, Focused images

**Image Selection Guide:**

| Video Type | Best Images | Why |
|-----------|-------------|-----|
| **Professional/Business** | Professional Portrait 01-07 | Clean, credible, centered |
| **Motivational/Growth** | Smiling variants, Confident look | Positive, energetic vibe |
| **Warning/Urgent** | Serious, Challenging, Focused | Creates attention, urgency |
| **Educational/Tutorial** | Professional, Neutral expressions | Trustworthy, calm |
| **Podcast/Interview** | Podcast Scenario Serious, Regular | Natural, conversational |

#### Brand Colors

**Primary Color**
- **Default:** #75BF80 (Professional green)
- **Use for:** Main text, important accents, key visual elements
- **Tips:**
  - Choose a color that matches your brand
  - Ensure it contrasts with the image background
  - Test on your base image choice before finalizing

**Secondary Color**
- **Default:** #FFFFFF (White)
- **Use for:** Supporting text, subtle accents, contrast
- **Tips:**
  - Usually keep as white for maximum contrast
  - Or use a light complementary color

---

## Using the Design Prompt Feature

### What is a Design Prompt?

A **Design Prompt** is your way of telling the AI exactly how you want your thumbnail to look. Instead of just providing text and hoping the AI makes it look good, you can now specify:

- ✅ Specific visual elements to include (whiteboards, props, objects)
- ✅ How to position or style the text
- ✅ Effects to apply (gradients, glows, shadows)
- ✅ Background modifications or additions
- ✅ Creative design directions and aesthetic choices

### Why Use Design Prompts?

**Without Design Prompt:**
- AI generates a professional, clean thumbnail
- Good default styling
- Minimal customization beyond text and colors
- Generic look that might not stand out

**With Design Prompt:**
- Your exact vision gets implemented
- Unique, branded thumbnails that match your style
- More dynamic and eye-catching designs
- Creative elements that differentiate your content
- Better alignment with your channel aesthetic

### Design Prompt Examples by Content Type

#### Example 1: Financial/Funding Content

**Context:** Video about securing startup funding

**Design Prompt:**
```
Add an upward-pointing arrow in green (#75BF80) at 15-degree angle
Include financial charts or growth graphs in background
Add light rays or glow effects around the person to emphasize growth
Apply subtle gold gradient overlay for premium feel
Make the design feel forward-thinking and momentum-driven
```

**What you'll get:** Dynamic thumbnail emphasizing growth and opportunity

---

#### Example 2: Product Launch/Demo

**Context:** Showcasing a new product or service

**Design Prompt:**
```
Person displaying or holding the product prominently
Add professional product mockup or screenshot in upper right corner
Include subtle motion blur or directional lines suggesting movement
Frame the main title with bold geometric shapes
Use brand colors to highlight key elements
```

**What you'll get:** Professional, engaging product showcase thumbnail

---

#### Example 3: Educational/Tutorial Content

**Context:** Teaching a skill or concept

**Design Prompt:**
```
Add a whiteboard or chalkboard visible in the background
Include concept diagrams or teaching-related icons (books, pencils, etc.)
Create clean, structured frames around the main title for clarity
Use professional, minimal aesthetic
Keep design uncluttered to emphasize learning/education
```

**What you'll get:** Clean, trustworthy educational thumbnail

---

#### Example 4: Urgent/Breaking News

**Context:** Time-sensitive or important announcement

**Design Prompt:**
```
Create high-contrast color separations for impact
Add clock or time elements if relevant to the topic
Include "breaking" style graphics or attention markers
Use dynamic diagonal lines to suggest urgency/movement
Apply sharp, crisp transitions between elements
```

**What you'll get:** Attention-grabbing, urgent-feeling thumbnail

---

#### Example 5: Motivational/Transformation Content

**Context:** Inspiring success story or transformation journey

**Design Prompt:**
```
Person positioned confidently and prominently
Add before/after visual elements if applicable
Include uplifting visual effects (light rays, stars, sparkles)
Apply warm, inspirational color tones
Create sense of achievement or breakthrough in composition
```

**What you'll get:** Inspirational, transformation-focused thumbnail

---

#### Example 6: Tech/Code Content

**Context:** Programming, tech tutorial, or software review

**Design Prompt:**
```
Include computer screen, code snippet, or tech aesthetic elements
Add digital/tech-style graphics or wireframe elements
Use modern, sleek design aesthetic
Include relevant tech symbols (code brackets, binary, etc.)
Apply tech-forward color scheme that feels cutting-edge
```

**What you'll get:** Tech-savvy, professional coding/tech thumbnail

---

### How to Write Effective Design Prompts

#### ✅ DO:

1. **Be Specific**
   - ❌ "Make it better"
   - ✅ "Add a green arrow pointing up-right at 15 degrees"

2. **Use Descriptive Language**
   - ❌ "Add stuff to background"
   - ✅ "Add a whiteboard with financial charts and growth graphs in the background"

3. **Reference Your Brand Colors**
   - ✅ "Use primary green #75BF80 for emphasis"
   - ✅ "Apply gold gradient overlay for premium feel"

4. **Mention Positioning**
   - ✅ "Place arrow in upper right corner"
   - ✅ "Position logo in top center"

5. **Describe Effects**
   - ✅ "Add light rays emanating from the person"
   - ✅ "Apply subtle shadow effect behind title"
   - ✅ "Use gradient overlay from green to transparent"

6. **Use Multiple Lines for Complex Instructions**
   ```
   Line 1: Main element
   Line 2: Supporting element
   Line 3: Effects/styling
   Line 4: Overall aesthetic
   ```

#### ❌ DON'T:

1. **Be Vague**
   - ❌ "Make it more creative"
   - ❌ "Make it look better"
   - ❌ "Add something interesting"

2. **Request Conflicting Styles**
   - ❌ "Minimalist design with tons of decorative elements"
   - ❌ "Professional look with wild, chaotic design"

3. **Ask for Copyrighted/Trademarked Content**
   - ❌ "Include Apple logo"
   - ❌ "Use Disney style design"
   - ❌ "Copy this competitor's thumbnail"

4. **Overload with Too Many Elements**
   - ❌ "Add whiteboards, screens, arrows, charts, graphs, icons, symbols, text overlays..."
   - ✅ Keep to 2-3 key design elements

5. **Use Vague Time References**
   - ❌ "Make it look recent"
   - ✅ "Use modern, sleek 2024 tech aesthetic"

6. **Write Full Sentences**
   - ❌ "The thumbnail should have a whiteboard because we want to show we are educators"
   - ✅ "Add whiteboard in background with educational icons"

---

### Design Prompt Writing Template

Use this template to structure your design prompts:

```
[MAIN ELEMENT]: What's the primary visual focus?
- "Person prominently featured with serious expression"
- "Product displayed in center with professional lighting"
- "Whiteboard visible in background"

[SUPPORTING ELEMENTS]: What supporting visuals help?
- "Financial charts or graphs behind the person"
- "Upward-pointing arrow in brand green"
- "Tech screen with logo in upper corner"

[EFFECTS & STYLING]: How should it be styled?
- "Add light rays or glow effects"
- "Use gold gradient overlay for premium feel"
- "Apply subtle motion blur for movement"

[OVERALL AESTHETIC]: What's the vibe?
- "Modern, sleek, forward-thinking"
- "Professional, trustworthy, educational"
- "Dynamic, energetic, momentum-driven"
```

---

### Common Design Prompt Mistakes & How to Fix Them

| ❌ Mistake | ✅ Better Way | Result |
|-----------|-------------|--------|
| "Make it dynamic" | "Add upward arrow with energetic color flow and momentum lines" | AI knows exactly what to create |
| "Person holding something" | "Person prominently holding AMEX credit card with confidence" | Specific prop instruction |
| "Add charts" | "Include financial growth charts (ascending line graph) in upper background area" | Precise chart specification |
| "Professional style" | "Use minimalist professional aesthetic with clean geometric framing" | Clear design direction |
| "Cool effects" | "Add subtle light rays and soft glow effect around the person" | Specific effects defined |

---

### Tips for Best Results with Design Prompts

1. **Start Simple** - Begin with 1-2 design instructions, then add more based on results
2. **Test & Iterate** - Generate multiple versions with slightly different prompts
3. **Reference Your Vision** - If you have reference images, describe what you like about them
4. **Be Consistent** - Use the same prompt structure for multiple thumbnails to maintain brand consistency
5. **Combine with Content Type** - Match your design prompt to your video topic
6. **A/B Test** - Generate same title with different design prompts to see which performs better
7. **Save Your Favorites** - Note which design prompts work well for future use

---

## Best Practices & Tips

### For Best Results

#### 1. Clear, Concise Text
- ✅ **Good:** "How to Scale Fast", "3 Secrets", "Live Full Time"
- ❌ **Bad:** "This amazing video talks about many things you should know", "Hi everyone check this out"
- **Why:** Thumbnails are tiny - viewers have 2 seconds to read

#### 2. Match Image to Content Emotion
- ✅ Serious topic → Serious image
- ✅ Exciting topic → Smiling/confident image
- ✅ Urgent topic → Challenging/focused image
- ❌ Don't mix moods (serious text with laughing image = confusing)

#### 3. Use Contrast in Colors
- ✅ Light text on dark background (or vice versa)
- ✅ Test your color choice on the base image preview
- ❌ Don't choose colors that blend into the image (hard to read)

#### 4. Numbers Work Well
- ✅ "3 Secrets Nobody Knows"
- ✅ "How to 10x Your Revenue"
- ✅ "5 Mistakes Killing Your Growth"
- ✅ Numbers grab attention and promise specific value

#### 5. Action Words Matter
- ✅ "Discover", "Learn", "Get", "Create", "Build", "Master"
- ❌ Avoid passive language or full sentences

#### 6. Test Different Images
- Generate multiple versions with same text but different images
- See which base image + text combo performs best
- Save results in uploads.json (all generations are logged)

#### 7. A/B Test Your Titles
- Try "Specific Title" mode with different phrasings
- Example: "How to Scale Fast" vs "3 Secrets to Scaling"
- Compare which gets more attention

---

## Customizing Thumbnail Styles

### Three Ways to Customize Your Thumbnails

#### 1. **Easiest: Use Design Prompt Field** ⭐ Recommended

Simply type your design instructions in the "Design Prompt" field. No technical knowledge needed!

**Example:** "Add whiteboard with financial charts, upward arrow, gold gradient overlay"

✅ **Pros:**
- No coding required
- Instant customization
- Full control via user interface
- Easy to test multiple variations

✅ **Best for:** Content creators, marketers, non-technical users

---

#### 2. **Intermediate: Different Styling Per Content Type**

Use pre-written Design Prompts for your content category:

**For Growth/Startup Topics:**
```
Add upward-pointing arrow in brand green (#75BF80) at 15 degrees
Include financial charts or growth graphs in background
Add light rays or glow effects around person
Apply gold gradient overlay for premium feel
```

**For Educational Content:**
```
Add whiteboard or chalkboard in background with concept diagrams
Include floating icons related to the topic (books, pencils, lightbulb)
Create clean, structured frames around main title
Use professional, minimal aesthetic throughout
```

**For Urgent/News Content:**
```
Create high-contrast color separations for maximum impact
Add clock or time elements if relevant
Include "breaking" style graphics or urgency markers
Use sharp, dynamic diagonal lines and transitions
```

✅ **Best for:** Teams wanting consistency across multiple thumbnails

---

#### 3. **Advanced: Modify the AI Prompt (Technical)**

For developers or technical administrators: The underlying AI prompt can be customized in `server.js` (lines 131-184).

**What can be adjusted:**
- Default design philosophy
- Text positioning strategies
- Color usage guidelines
- Visual hierarchy instructions
- Element integration rules

⚠️ **Note:** Requires code editing and server restart. Most users should use Method 1 (Design Prompt field) instead.

---

### Understanding How Customization Works

The system sends detailed instructions to the Nano Banana AI that control:

| Setting | What It Controls | How to Customize |
|---------|------------------|-----------------|
| **Text** | What words appear | Use "Title" and "Subtitle" fields |
| **Position** | Where text is placed | AI positions strategically based on design prompt |
| **Colors** | Color scheme | Use "Primary Color" and "Secondary Color" fields |
| **Style** | Design aesthetic | Use "Design Prompt" field for custom styling |
| **Elements** | What visual elements are included | Use "Design Prompt" for specific elements |
| **Effects** | Gradients, glows, shadows | Use "Design Prompt" for effect specifications |

---

### Pre-Built Design Prompt Templates

Copy and paste these into your Design Prompt field:

#### Template 1: Growth/Momentum
```
Add upward-pointing arrow in green (#75BF80)
Include subtle financial/growth indicators in background
Add light rays or glow effects for energy
Apply dynamic, forward-thinking aesthetic
```

#### Template 2: Professional/Corporate
```
Use clean, minimalist design approach
Include subtle professional elements in background
Emphasize trust and credibility through simple framing
Maintain professional corporate aesthetic
```

#### Template 3: Educational
```
Add whiteboard or teaching-related visuals
Include concept diagrams or educational icons
Create structured, organized layout
Emphasize clarity and learning focus
```

#### Template 4: Lifestyle/Aspirational
```
Add aspirational lifestyle elements
Use warm, inspirational color tones
Include subtle success/achievement indicators
Create motivational, uplifting aesthetic
```

#### Template 5: Tech/Innovation
```
Include tech aesthetic elements or devices
Use modern, sleek design approach
Add digital or futuristic styling
Apply cutting-edge color scheme
```

#### Template 6: Urgent/Important
```
Use high-contrast color separations
Add urgency markers or attention elements
Apply dynamic, bold design approach
Include directional lines suggesting movement
```

---

### Default Styling (When No Design Prompt Provided)

If you leave the Design Prompt field empty, the AI uses these defaults:

- ✅ **Professional aesthetic** - Business-focused, credible look
- ✅ **Dynamic composition** - Eye-catching layout with strong focal points
- ✅ **Balanced positioning** - Strategic text placement for readability
- ✅ **Creative integration** - Design elements blend seamlessly
- ✅ **Color-focused** - Uses your brand colors effectively

**Perfect for:** Quick generation without customization

---

## Troubleshooting

### Common Issues & Solutions

#### ❌ "Port already in use"
**Problem:** When starting server, error says port 3000 is in use

**Solution:**
```bash
# Option 1: Change the port in .env
# Edit .env and change: PORT=3001

# Option 2: Kill the existing process using port 3000
# Windows: netstat -ano | findstr :3000
#         taskkill /PID <PID_NUMBER> /F
```

---

#### ❌ "API Error: Unauthorized"
**Problem:** Getting "Unauthorized" error from Nano Banana API

**Solution:**
- Check your `.env` file has correct NANO_BANANA_API_KEY
- Verify API key hasn't expired (contact admin)
- Ensure no spaces/typos in the key
- Check API key has sufficient credits

---

#### ❌ "Invalid base image selected"
**Problem:** Dropdown selection not working

**Solution:**
- Refresh browser page (Ctrl+R or Cmd+R)
- Try a different image from the dropdown
- Check browser console for error messages (F12 → Console)
- If persists, restart server: Stop and run `npm run dev` again

---

#### ❌ "Task generation timeout"
**Problem:** Waiting over 90 seconds, still generating

**Solution:**
- Normal timeout is 120 seconds (2 minutes)
- Nano Banana API might be busy
- Try again in a few minutes
- Check: Do you have internet connection?
- If repeated, contact admin (API might be having issues)

---

#### ❌ "Image preview not loading"
**Problem:** Image preview shows "Could not load preview"

**Solution:**
- Check your internet connection
- Try a different browser
- Refresh the page
- Try a different base image
- Check browser console (F12) for specific errors

---

#### ❌ "URL copied to clipboard shows error"
**Problem:** Copy button isn't working

**Solution:**
- Try again (sometimes browser needs permission)
- Use browser's copy function instead:
  - Click in the URL field
  - Ctrl+A (select all)
  - Ctrl+C (copy)
- If still broken, report to admin

---

#### ⚠️ Generated Thumbnail Quality Issues

**If text is hard to read:**
- Try different primary/secondary color combination
- Choose an image with more uniform background
- Check the prompt (styling might need adjustment)

**If design looks "floating" or weird:**
- This might be intentional blending by AI
- Try a different base image
- Adjust color choices (high contrast usually helps)
- Regenerate (sometimes AI variation helps)

**If colors don't match what you chose:**
- AI interprets color instructions in its own way
- Colors might shift for contrast/visibility
- Try hex colors that are more distinct
- Generate multiple versions and pick the best

---

### Getting Help

**For Technical Issues:**
1. Check this troubleshooting section
2. Look at browser console errors (F12 → Console tab)
3. Check server console output for error messages
4. Contact your technical administrator

**For Usage Questions:**
- Review the "Step-by-Step User Guide" section above
- Check "Best Practices & Tips"
- Ask your team lead or supervisor

**For Quality/Style Improvements:**
- See "Using the Design Prompt Feature" section (easiest way to customize)
- See "Customizing Thumbnail Styles" for templates and examples
- Try different Design Prompts to achieve your desired look
- Test different base images + text combinations
- A/B test different design prompts to see which performs best

---

## Support

### Frequently Asked Questions

**Q: Can I generate multiple thumbnails at once?**
A: Not currently. Generate one at a time (takes 30-60 seconds). Feature for batch generation planned for future.

**Q: Where are my generated thumbnails saved?**
A: All generated thumbnails are logged in `uploads.json` file. The actual image URLs are on Nano Banana's servers. Thumbnails are accessible until Nano Banana's servers remove them (usually 30+ days).

**Q: Can I edit a generated thumbnail?**
A: Not through this tool. You can download the PNG and edit in Photoshop, Canva, or similar. To change the AI-generated version, regenerate with different inputs.

**Q: What size are generated thumbnails?**
A: **1280x720 pixels** (YouTube standard). Perfect for uploading directly to YouTube.

**Q: Do I need to credit the AI?**
A: No, your generated thumbnails are yours to use. No credit required.

**Q: Can multiple people use this tool at the same time?**
A: Yes! Each request queues separately. If 3 people generate at once, they'll wait in queue (but can still each submit).

**Q: What if the AI generates something I don't like?**
A: Just regenerate! Try:
- Different title/wording
- Different base image
- Different colors
- Different prompt (if admin has variants)

**Q: Can I use my own base images instead of the 25 provided?**
A: Current version only supports the 25 provided images. Future enhancement to add custom image upload planned.

**Q: How much does this cost?**
A: Depends on your Nano Banana API subscription. Each generation uses API credits. Contact admin for pricing details.

---

## Additional Resources

### Where to Learn More

**About Nano Banana AI:**
- Website: https://nanobananai.com
- Documentation: Available in admin resources

**About YouTube Thumbnail Best Practices:**
- YouTube Creator Academy (youtube.com/learning)
- General rule: Bold text, high contrast, centered face = better clicks

**About Brand Colors:**
- Understand your brand color: #75BF80 is professional, trusting green
- Think about what emotion your content evokes
- Test different colors to see what resonates with your audience

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 2.0.0 | July 23, 2026 | ⭐ **MAJOR UPDATE:** Added Design Prompt Feature! Users can now customize thumbnail styling directly through the form. Includes comprehensive guide with 6+ design prompt templates, examples by content type, best practices, and common mistakes guide. |
| 1.0.0 | July 23, 2026 | Initial SOP created. Includes full user guide, prompt adjustment guide, and troubleshooting. |

---

## Document Information

- **Document Title:** Live Legacy Strong Thumbnail Generator - Standard Operating Procedure
- **Version:** 2.0.0
- **Created:** July 23, 2026
- **Last Updated:** July 23, 2026
- **Status:** ✓ Production Ready
- **Owner:** Live Legacy Strong
- **Audience:** All users (technical and non-technical)

### What's New in Version 2.0.0

✨ **Design Prompt Feature**
- Users can now customize thumbnail design directly from the form
- No coding required - anyone can use it
- 6 pre-built design prompt templates
- Detailed examples for different content types
- Best practices and common mistakes guide
- Direct control over visual elements, effects, and styling

📚 **Enhanced Documentation**
- New "Using the Design Prompt Feature" section with real-world examples
- New "Customizing Thumbnail Styles" section with templates
- Design prompt writing tips and common mistakes
- Example design prompts for 6+ content types

🎯 **Easier Customization**
- Design Prompt field added to form (replaces Video Keywords/Topic)
- Templates for quick customization
- No technical knowledge needed

---

**Questions? Issues? Feedback?** Reach out to your team administrator or development contact.

**Happy thumbnail generating! 🎬✨**
