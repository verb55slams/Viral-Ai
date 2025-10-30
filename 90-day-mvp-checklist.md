# VIRAL AI - 90-DAY MVP CHECKLIST
## Week-by-Week Implementation Guide

---

## 🎯 GOAL: Working MVP generating 1 AI video per day by Day 90

---

## WEEK 1: FOUNDATION & SETUP

### Monday (Day 1)
- [ ] **Morning:** Read full implementation plan
- [ ] **Morning:** Decide: DIY, No-Code, or Hybrid approach
- [ ] **Afternoon:** Create GitHub account (if needed)
- [ ] **Afternoon:** Register domain ($12): `yourbrand.ai` on Namecheap
- [ ] **Evening:** Sign up for Vercel account (free)
- [ ] **Evening:** Sign up for Railway.app ($5 trial)

### Tuesday (Day 2)
- [ ] **Morning:** Create project repo: `viral-ai-mvp`
- [ ] **Morning:** Setup local dev environment (VS Code, Node, Python)
- [ ] **Afternoon:** Initialize Next.js project: `npx create-next-app@latest`
- [ ] **Afternoon:** Deploy to Vercel (test deployment)
- [ ] **Evening:** Setup Supabase account + create PostgreSQL database

### Wednesday (Day 3)
- [ ] **Morning:** Register OpenAI account → Get API key
- [ ] **Morning:** Test OpenAI API call (simple prompt test)
- [ ] **Afternoon:** Register ElevenLabs account → Get API key
- [ ] **Afternoon:** Test voice generation (generate 30s sample)
- [ ] **Evening:** Register D-ID account → Get API key
- [ ] **Evening:** Test D-ID avatar (generate 10s test video)

**Cost so far: ~$70 (domain $12, initial API credits $50, hosting trials free)**

### Thursday (Day 4)
- [ ] **Morning:** Design database schema v1:
  ```sql
  -- users table
  -- brands table
  -- products table
  -- videos table
  -- generation_queue table
  ```
- [ ] **Afternoon:** Create Supabase tables
- [ ] **Afternoon:** Setup authentication (Supabase Auth)
- [ ] **Evening:** Test: Create user, create brand record

### Friday (Day 5)
- [ ] **Morning:** Create basic Next.js pages:
  - `/` - Landing
  - `/dashboard` - Main dashboard
  - `/onboarding` - Brand setup
- [ ] **Afternoon:** Setup Tailwind CSS styling
- [ ] **Afternoon:** Create basic nav + layout components
- [ ] **Evening:** Deploy v0.1 to Vercel

### Weekend (Days 6-7)
- [ ] **Sat Morning:** Curate 50 viral hooks (research TikTok/IG trends)
- [ ] **Sat Afternoon:** Create hooks database (JSON file for MVP)
- [ ] **Sat Evening:** Write initial brand analysis prompt (GPT-4)
- [ ] **Sun Morning:** Research 5 target customers (real brands)
- [ ] **Sun Afternoon:** Create pitch deck (5 slides for beta)
- [ ] **Sun Evening:** REST! 🏖️

**Week 1 Status:** Foundation ready, APIs tested, database live
**Spent:** $70 | **Time invested:** ~25-30 hours

---

## WEEK 2: BRAND ONBOARDING MODULE

### Monday (Day 8)
- [ ] **Morning:** Design onboarding form (Figma or paper sketch)
- [ ] **Morning:** List required fields:
  ```
  - Brand name
  - Industry/niche
  - 3-5 products (name, description, price, image URL)
  - Tone of voice (dropdown: Professional, Casual, Funny, etc.)
  - Website URL (optional scraping)
  - Target audience description
  ```
- [ ] **Afternoon:** Build form UI in Next.js
- [ ] **Evening:** Add form validation (Zod)

### Tuesday (Day 9)
- [ ] **Morning:** Create API endpoint: `POST /api/brands/onboard`
- [ ] **Afternoon:** Implement basic website scraping:
  ```python
  # If URL provided:
  - Scrape homepage text
  - Extract meta description
  - Find product images
  - Store raw data
  ```
- [ ] **Evening:** Test scraping with 3 real websites

### Wednesday (Day 10)
- [ ] **Morning:** Create GPT-4 brand analysis prompt:
  ```
  Input: Brand form data + scraped content
  Output: {
    brand_voice_profile: "...",
    key_products: [...],
    target_audience: "...",
    content_themes: [...]
  }
  ```
- [ ] **Afternoon:** Implement OpenAI API call
- [ ] **Evening:** Test with 3 different brand profiles
- [ ] **Evening:** Refine prompt based on output quality

### Thursday (Day 11)
- [ ] **Morning:** Connect onboarding form → API → Database
- [ ] **Afternoon:** Full E2E test:
  1. Fill form
  2. Submit
  3. Scrape website
  4. Analyze with GPT-4
  5. Save to database
  6. Show results
- [ ] **Evening:** Fix bugs, improve error messages

### Friday (Day 12)
- [ ] **Morning:** Create "Brand Dashboard" page
- [ ] **Afternoon:** Display:
  - Brand profile summary
  - Product list
  - Analyzed voice profile
  - [Button] "Generate First Video"
- [ ] **Evening:** Polish UI, add loading states

**Week 2 Status:** Brand onboarding complete and working
**Spent:** $100 (OpenAI usage ~$30) | **Total:** $170

---

## WEEK 3: SCRIPT GENERATION

### Monday (Day 15)
- [ ] **Morning:** Research viral video structures:
  - Hook (3s)
  - Problem (10s)
  - Agitation (10s)
  - Solution (20s)
  - CTA (7s)
- [ ] **Afternoon:** Create 10 script templates
- [ ] **Evening:** Map hooks to templates

### Tuesday (Day 16)
- [ ] **Morning:** Design script generation prompt:
  ```
  You are an expert short-form video scriptwriter.
  
  BRAND: {brand_voice_profile}
  PRODUCT: {product_name} - {description}
  HOOK: {selected_viral_hook}
  LENGTH: 45-60 seconds
  
  Create a script that:
  - Starts with the hook (must grab attention in 3s)
  - Explains the problem this product solves
  - Shows the product as the solution
  - Ends with clear CTA
  - Matches brand voice tone
  - Is conversational and engaging
  
  Format: JSON
  {
    "hook": "...",
    "body": ["sentence 1", "sentence 2", ...],
    "cta": "..."
  }
  ```
- [ ] **Afternoon:** Test prompt with GPT-4o
- [ ] **Evening:** Generate 5 test scripts, evaluate quality

### Wednesday (Day 17)
- [ ] **Morning:** Create API endpoint: `POST /api/scripts/generate`
- [ ] **Afternoon:** Implement:
  ```python
  def generate_script(brand_id, product_id, hook_id):
      # Get brand profile from DB
      # Get product details from DB
      # Get hook from library
      # Call OpenAI API
      # Parse JSON response
      # Save script to DB
      # Return script
  ```
- [ ] **Evening:** Add retry logic (if GPT fails)

### Thursday (Day 18)
- [ ] **Morning:** Create UI for script review:
  - Show generated script
  - [Button] "Regenerate"
  - [Button] "Edit Script"
  - [Button] "Approve & Generate Video"
- [ ] **Afternoon:** Implement script editing (simple textarea)
- [ ] **Evening:** Full test: Onboard brand → Generate script

### Friday (Day 19)
- [ ] **Morning:** Create script library (save good ones)
- [ ] **Afternoon:** Add script versioning (track iterations)
- [ ] **Evening:** Generate scripts for 10 different products
- [ ] **Evening:** Evaluate: Are they viral-worthy? Iterate prompt.

**Week 3 Status:** Script generation working reliably
**Spent:** $150 (OpenAI ~$50) | **Total:** $320

---

## WEEK 4: AVATAR & VOICE GENERATION

### Monday (Day 22)
- [ ] **Morning:** Deep dive D-ID documentation
- [ ] **Afternoon:** Test D-ID API:
  ```python
  # Create avatar from image
  # Generate video with script
  # Test different avatars
  ```
- [ ] **Evening:** Select 5 "generic" avatars for MVP

### Tuesday (Day 23)
- [ ] **Morning:** Deep dive ElevenLabs documentation
- [ ] **Afternoon:** Test voice cloning:
  ```python
  # Upload voice sample (30s)
  # Generate speech from script
  # Test different voices
  ```
- [ ] **Evening:** Create 3 "brand voices" (Male professional, Female casual, Energetic)

### Wednesday (Day 24)
- [ ] **Morning:** Create voice generation module:
  ```python
  def generate_voiceover(script_text, voice_id):
      # Call ElevenLabs API
      # Get audio file URL
      # Download and save to S3
      # Return audio URL
  ```
- [ ] **Afternoon:** Test: Generate audio for 5 scripts
- [ ] **Evening:** Check audio quality, timing, pronunciation

### Thursday (Day 25)
- [ ] **Morning:** Create avatar video module:
  ```python
  def generate_avatar_video(audio_url, avatar_id):
      # Upload audio to D-ID
      # Create talking video
      # Wait for processing
      # Download video
      # Save to S3
      # Return video URL
  ```
- [ ] **Afternoon:** Test: Generate avatar video with custom audio
- [ ] **Evening:** Full test: Script → Voice → Avatar video

### Friday (Day 26)
- [ ] **Morning:** Optimize timing (lip sync quality)
- [ ] **Afternoon:** Test with different script lengths
- [ ] **Evening:** First complete video! 🎉
  - Script: ✅
  - Voice: ✅
  - Avatar: ✅
- [ ] **Evening:** Review video quality, note improvements needed

**Week 4 Status:** Avatar + Voice generation working
**Spent:** $250 (D-ID $80, ElevenLabs $50, OpenAI $30, misc $90) | **Total:** $570

---

## WEEK 5: VIDEO COMPOSITION & EDITING

### Monday (Day 29)
- [ ] **Morning:** Setup Remotion project:
  ```bash
  npm init video
  ```
- [ ] **Afternoon:** Create first composition:
  - Import avatar video
  - Add subtitles
  - Add background
- [ ] **Evening:** Test render

### Tuesday (Day 30)
- [ ] **Morning:** Implement Whisper for transcription:
  ```python
  def generate_subtitles(audio_file):
      # Transcribe with Whisper API
      # Get word-level timestamps
      # Format as SRT
      # Return subtitle data
  ```
- [ ] **Afternoon:** Test subtitle generation
- [ ] **Evening:** Sync subtitles with video

### Wednesday (Day 31)
- [ ] **Morning:** Create Remotion subtitle component:
  ```jsx
  <Subtitles 
    words={wordTimestamps}
    style="modern" // large text, yellow highlight
  />
  ```
- [ ] **Afternoon:** Style subtitles (TikTok style)
- [ ] **Evening:** Test different subtitle styles

### Thursday (Day 32)
- [ ] **Morning:** Add product B-roll functionality:
  ```python
  # Download product images from brand DB
  # Convert to short video clips (Ken Burns effect)
  # Insert at strategic points in script
  ```
- [ ] **Afternoon:** Implement using FFmpeg
- [ ] **Evening:** Test: Avatar video + Product clips

### Friday (Day 33)
- [ ] **Morning:** Create final composition in Remotion:
  ```jsx
  <Video>
    <Sequence from={0} durationInFrames={90}>
      <AvatarVideo />
    </Sequence>
    <Sequence from={30} durationInFrames={60}>
      <ProductBRoll />
    </Sequence>
    <Sequence from={0} durationInFrames={150}>
      <Subtitles />
    </Sequence>
  </Video>
  ```
- [ ] **Afternoon:** Test full render
- [ ] **Evening:** **MILESTONE: Complete video generated! 🎬**

**Week 5 Status:** Full video pipeline working
**Spent:** $280 (APIs $100, OpenAI Whisper $30, misc $150) | **Total:** $850

---

## WEEK 6: AUTOMATION & SCHEDULING

### Monday (Day 36)
- [ ] **Morning:** Setup Celery + Redis
- [ ] **Afternoon:** Create async task:
  ```python
  @celery.task
  def generate_daily_video(brand_id):
      # 1. Select product (round robin)
      # 2. Select random hook
      # 3. Generate script
      # 4. Generate voice
      # 5. Generate avatar
      # 6. Compose video
      # 7. Save to database
      # 8. Send notification
  ```
- [ ] **Evening:** Test task manually

### Tuesday (Day 37)
- [ ] **Morning:** Setup cron job (or Railway cron)
- [ ] **Afternoon:** Schedule: Daily at 9:00 AM
  ```python
  # Every day at 9am:
  schedule.every().day.at("09:00").do(
      trigger_video_generation_for_all_brands
  )
  ```
- [ ] **Evening:** Test: Manual trigger → Video generated

### Wednesday (Day 38)
- [ ] **Morning:** Setup SendGrid (free tier)
- [ ] **Afternoon:** Create email templates:
  - "Your video is ready!"
  - Include video link
  - Suggested caption
  - Hashtags
- [ ] **Evening:** Test email delivery

### Thursday (Day 39)
- [ ] **Morning:** Implement error handling:
  - Retry failed API calls (3x)
  - Email notification on failure
  - Log all errors
- [ ] **Afternoon:** Add monitoring (Sentry)
- [ ] **Evening:** Test failure scenarios

### Friday (Day 40)
- [ ] **Morning:** Setup AWS S3 for video storage
- [ ] **Afternoon:** Implement video upload to S3
- [ ] **Evening:** Full E2E test:
  1. Cron triggers at 9am
  2. Video generated
  3. Uploaded to S3
  4. Email sent to user
  5. User can download

**Week 6 Status:** Daily automation working!
**Spent:** $300 (S3 $20, misc APIs $100, buffer $180) | **Total:** $1,150

---

## WEEK 7: YOUTUBE INTEGRATION

### Monday (Day 43)
- [ ] **Morning:** Create Google Cloud Project
- [ ] **Afternoon:** Enable YouTube Data API v3
- [ ] **Evening:** Setup OAuth 2.0 credentials

### Tuesday (Day 44)
- [ ] **Morning:** Implement YouTube OAuth flow:
  - User connects YouTube channel
  - Store refresh token
- [ ] **Afternoon:** Test authorization
- [ ] **Evening:** User can link channel in dashboard

### Wednesday (Day 45)
- [ ] **Morning:** Create YouTube upload function:
  ```python
  def upload_to_youtube(
      video_file,
      title,
      description,
      tags,
      access_token
  ):
      # Upload video
      # Set metadata
      # Return video URL
  ```
- [ ] **Afternoon:** Test manual upload
- [ ] **Evening:** Verify video appears on channel

### Thursday (Day 46)
- [ ] **Morning:** Generate video description with GPT-4:
  ```
  Create YouTube description for:
  Product: {product_name}
  Script: {script}
  
  Include:
  - Hook in first line
  - Product details
  - CTA with link
  - Relevant hashtags (5-10)
  - SEO keywords
  ```
- [ ] **Afternoon:** Test description generation
- [ ] **Evening:** Full test: Generate video → Auto-upload to YouTube

### Friday (Day 47)
- [ ] **Morning:** Add YouTube settings to dashboard:
  - Toggle auto-posting
  - Default title template
  - Link in description
- [ ] **Afternoon:** Test with 3 different videos
- [ ] **Evening:** **MILESTONE: Full YouTube automation! 🎥**

**Week 7 Status:** YouTube posting automated
**Spent:** $350 (APIs $150, misc $200) | **Total:** $1,500

---

## WEEK 8: DASHBOARD & USER EXPERIENCE

### Monday (Day 50)
- [ ] **Morning:** Design dashboard layout (sketch or Figma)
- [ ] **Afternoon:** Create components:
  - Video gallery
  - Generation history
  - Analytics (views from YouTube API)
- [ ] **Evening:** Build basic UI

### Tuesday (Day 51)
- [ ] **Morning:** Implement video preview:
  - Embedded player
  - Download button
  - "Post to IG/TikTok" copy button
- [ ] **Afternoon:** Add product management:
  - Add/edit/delete products
  - Upload product images
- [ ] **Evening:** Test full product CRUD

### Wednesday (Day 52)
- [ ] **Morning:** Create settings page:
  - Brand profile editing
  - Voice preferences
  - Avatar selection
  - Posting schedule
  - YouTube connection
- [ ] **Afternoon:** Implement settings save/update
- [ ] **Evening:** Test all settings changes

### Thursday (Day 53)
- [ ] **Morning:** Add billing page (Stripe integration):
  - Plans: Starter ($149), Growth ($299)
  - Subscription management
  - Usage tracking (videos generated this month)
- [ ] **Afternoon:** Setup Stripe test mode
- [ ] **Evening:** Test checkout flow

### Friday (Day 54)
- [ ] **Morning:** Polish UI/UX:
  - Loading states
  - Error messages
  - Success notifications
  - Tooltips and help text
- [ ] **Afternoon:** Mobile responsiveness check
- [ ] **Evening:** Full UX walkthrough (record video)

**Week 8 Status:** User-facing dashboard complete
**Spent:** $400 (Stripe setup, minor costs) | **Total:** $1,900

---

## WEEK 9-10: TESTING & REFINEMENT

### Week 9: Quality Assurance

**Monday-Tuesday (Days 57-58):**
- [ ] Generate 20 test videos (different brands/products)
- [ ] Evaluate each video:
  - Script quality (1-10)
  - Voice naturalness (1-10)
  - Avatar lip sync (1-10)
  - Overall virality potential (1-10)
- [ ] Identify patterns in low-scoring videos
- [ ] Refine prompts based on findings

**Wednesday-Thursday (Days 59-60):**
- [ ] Load testing:
  - What if 10 videos generate simultaneously?
  - What if API fails?
  - What if Celery queue backs up?
- [ ] Fix performance bottlenecks
- [ ] Add rate limiting
- [ ] Improve error recovery

**Friday (Day 61):**
- [ ] Security audit:
  - API keys stored securely?
  - User data encrypted?
  - SQL injection prevention?
  - XSS prevention?
- [ ] Fix any vulnerabilities
- [ ] Add security headers

### Week 10: Beta Prep

**Monday (Day 64):**
- [ ] Create onboarding email sequence:
  - Welcome email
  - Day 1: How to onboard your brand
  - Day 2: Understanding the dashboard
  - Day 3: Tips for viral videos
  - Day 7: Feedback request
- [ ] Setup in SendGrid

**Tuesday (Day 65):**
- [ ] Write help documentation:
  - Getting started guide
  - FAQ
  - Troubleshooting
  - Best practices
- [ ] Add to website `/help` page

**Wednesday (Day 66):**
- [ ] Create beta signup page
- [ ] Add testimonial section (use test results)
- [ ] Add demo video (screen recording)
- [ ] Add pricing page

**Thursday (Day 67):**
- [ ] Prepare beta pitch:
  - Email template
  - DM script
  - Value proposition
- [ ] Identify 50 target beta users:
  - E-commerce brands < 50 employees
  - Active on social media
  - Budget for marketing tools
- [ ] Find their contact info

**Friday (Day 68):**
- [ ] Send 20 beta invitations
- [ ] Post in 5 relevant communities:
  - r/ecommerce
  - r/shopify  
  - Facebook e-commerce groups
  - IndieHackers
  - Twitter
- [ ] Monitor responses

**Week 9-10 Status:** Production-ready MVP!
**Spent:** $500 (testing, misc) | **Total:** $2,400

---

## WEEK 11-12: BETA LAUNCH

### Week 11: Onboard First Users

**Goal: 5 beta users**

**Daily routine:**
- [ ] **Morning:** Check beta signups
- [ ] **Morning:** Email 10 new prospects
- [ ] **Afternoon:** Demo calls (book 2-3/day)
- [ ] **Afternoon:** Onboard new beta users
- [ ] **Evening:** Monitor video generation
- [ ] **Evening:** Collect feedback

**Key metrics to track:**
- Signups: X
- Demos: Y
- Conversions: Z (goal: 5)
- Videos generated: W
- User satisfaction: 1-10 survey

### Week 12: Iterate Based on Feedback

**Common feedback → Action items:**

| Feedback | Solution |
|----------|----------|
| "Videos too robotic" | Refine script prompts, add more personality |
| "Needs more customization" | Add template selection |
| "Takes too long" | Optimize generation pipeline |
| "Subtitles timing off" | Improve Whisper sync |
| "Want different voices" | Add voice library |

**By Day 90:**
- [ ] ✅ Working MVP deployed
- [ ] ✅ 5-10 beta users onboarded
- [ ] ✅ Daily video generation automated
- [ ] ✅ First revenue ($500-1500 MRR)
- [ ] ✅ Feedback-driven roadmap for next 90 days

---

## POST-90 DAYS: SCALE PLAN

### Month 4-6: Product-Market Fit
- [ ] Reach $5K MRR (25-30 customers)
- [ ] Iterate features based on churn/feedback
- [ ] Improve video quality (better prompts, avatars)
- [ ] Add IG/TikTok dashboard for manual posting
- [ ] Build case studies

### Month 7-12: Growth
- [ ] Reach $10K MRR (50-70 customers)
- [ ] Consider hiring (VA, customer support)
- [ ] Scale marketing (content, SEO, partnerships)
- [ ] Add advanced features (A/B testing, analytics)
- [ ] Consider raising investment OR stay bootstrapped

---

## COST TRACKING SPREADSHEET

| Week | Development | APIs | Hosting | Marketing | Total | Cumulative |
|------|-------------|------|---------|-----------|-------|------------|
| 1 | - | $50 | $12 | - | $62 | $62 |
| 2 | - | $100 | $5 | - | $105 | $167 |
| 3 | - | $150 | $5 | - | $155 | $322 |
| 4 | - | $250 | $5 | - | $255 | $577 |
| 5 | - | $280 | $5 | - | $285 | $862 |
| 6 | - | $300 | $25 | - | $325 | $1,187 |
| 7 | - | $350 | $25 | - | $375 | $1,562 |
| 8 | - | $400 | $25 | - | $425 | $1,987 |
| 9-10 | - | $500 | $50 | - | $550 | $2,537 |
| 11-12 | - | $600 | $50 | $200 | $850 | $3,387 |

**Total 90-day investment: ~$3,400**

(Your labor = 300-400 hours = priceless 😄)

---

## DAILY HABITS FOR SUCCESS

### Morning Routine:
1. Check overnight video generations (any failures?)
2. Review user feedback/support tickets
3. Send 5-10 cold outreach emails
4. 1 hour: Feature development

### Afternoon Routine:
1. 2-3 hours: Core development work
2. 1-2 demo calls with prospects
3. Monitor social media (engagement, feedback)

### Evening Routine:
1. Check daily metrics (signups, videos, errors)
2. Update task list for tomorrow
3. Learn something new (read docs, watch tutorial)

---

## WEEKLY REVIEW CHECKLIST

Every Friday:
- [ ] Videos generated this week: X
- [ ] New users: Y
- [ ] MRR growth: $Z
- [ ] Top 3 wins 🏆
- [ ] Top 3 challenges 😓
- [ ] Next week priorities (top 3)
- [ ] Burnout check: Energy level 1-10?

---

## EMERGENCY CONTACTS & RESOURCES

**If stuck on technical issues:**
- Stack Overflow
- OpenAI Discord
- Remotion Discord
- r/entrepreneur Daily Thread

**If stuck on business issues:**
- IndieHackers.com
- MicroConf community
- "The Mom Test" book
- Talk to 5 potential customers

**If feeling burned out:**
- Take a day off (seriously)
- Go for a walk
- Talk to founder friends
- Remember why you started

---

## SUCCESS AFFIRMATIONS 💪

- ✅ I'm building something people will pay for
- ✅ Imperfect action > Perfect planning
- ✅ Every bug is a lesson
- ✅ 1% better every day = 37x better in a year
- ✅ Solo founders have built billion-dollar companies
- ✅ I've got this! 🚀

---

**Now go build! Report back on Day 7, 30, 60, and 90. You've got everything you need to succeed.**

**Questions? Stuck? Need accountability? Just ask! 💬**
