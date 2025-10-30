# VIRAL AI - Code Templates & Quick Start Guide
## Copy-Paste Ready Implementation Examples

---

## 🚀 QUICKSTART: 30-Minute Setup

### Prerequisites
```bash
# Install tools
brew install node python3 postgresql
npm install -g pnpm vercel

# Verify installations
node --version  # v18+
python3 --version  # 3.11+
psql --version  # 14+
```

---

## PART 1: PROJECT STRUCTURE

```bash
viral-ai/
├── frontend/                 # Next.js app
│   ├── app/
│   │   ├── page.tsx         # Landing page
│   │   ├── dashboard/
│   │   │   └── page.tsx     # Main dashboard
│   │   ├── onboarding/
│   │   │   └── page.tsx     # Brand setup
│   │   └── api/
│   │       ├── brands/
│   │       │   └── route.ts # Brand API
│   │       └── videos/
│   │           └── route.ts # Video API
│   ├── components/
│   ├── lib/
│   ├── package.json
│   └── tsconfig.json
│
├── backend/                  # Python FastAPI
│   ├── app/
│   │   ├── main.py          # FastAPI entry
│   │   ├── models/          # Database models
│   │   ├── services/        # Business logic
│   │   │   ├── brand_analyzer.py
│   │   │   ├── script_generator.py
│   │   │   ├── video_generator.py
│   │   │   └── youtube_uploader.py
│   │   ├── tasks/           # Celery tasks
│   │   └── utils/
│   ├── requirements.txt
│   └── .env
│
├── scripts/                  # Utility scripts
│   ├── setup.sh
│   └── deploy.sh
│
└── README.md
```

---

## PART 2: ENVIRONMENT SETUP

### `.env` file (backend)
```bash
# Copy this to backend/.env

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/viralai

# OpenAI
OPENAI_API_KEY=sk-...

# ElevenLabs
ELEVENLABS_API_KEY=...

# D-ID
DID_API_KEY=...

# AWS S3
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_BUCKET_NAME=viralai-videos

# YouTube
YOUTUBE_CLIENT_ID=...
YOUTUBE_CLIENT_SECRET=...

# SendGrid
SENDGRID_API_KEY=...

# Redis (for Celery)
REDIS_URL=redis://localhost:6379/0

# App
SECRET_KEY=your-secret-key-here
ENVIRONMENT=development
```

### `.env.local` file (frontend)
```bash
# Copy this to frontend/.env.local

NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
```

---

## PART 3: DATABASE SCHEMA

### Supabase SQL (Run in SQL Editor)
```sql
-- Users table (handled by Supabase Auth)

-- Brands table
CREATE TABLE brands (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID REFERENCES auth.users(id) NOT NULL,
    name VARCHAR(255) NOT NULL,
    website_url TEXT,
    industry VARCHAR(100),
    target_audience TEXT,
    brand_voice_profile JSONB,
    visual_identity JSONB,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Products table
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    brand_id UUID REFERENCES brands(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(10,2),
    image_url TEXT,
    product_url TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Scripts table
CREATE TABLE scripts (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    brand_id UUID REFERENCES brands(id) ON DELETE CASCADE,
    product_id UUID REFERENCES products(id),
    hook_id INTEGER,
    script_text TEXT NOT NULL,
    script_json JSONB,
    status VARCHAR(50) DEFAULT 'draft',
    created_at TIMESTAMP DEFAULT NOW()
);

-- Videos table
CREATE TABLE videos (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    brand_id UUID REFERENCES brands(id) ON DELETE CASCADE,
    script_id UUID REFERENCES scripts(id),
    product_id UUID REFERENCES products(id),
    
    -- Video files
    avatar_video_url TEXT,
    voiceover_url TEXT,
    final_video_url TEXT,
    
    -- Metadata
    title VARCHAR(255),
    description TEXT,
    hashtags TEXT[],
    duration INTEGER,
    
    -- Status
    status VARCHAR(50) DEFAULT 'queued',
    -- queued → processing → completed → published → failed
    
    error_message TEXT,
    
    -- Publishing
    youtube_url TEXT,
    youtube_video_id VARCHAR(50),
    published_at TIMESTAMP,
    
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Viral hooks library
CREATE TABLE viral_hooks (
    id SERIAL PRIMARY KEY,
    hook_text TEXT NOT NULL,
    category VARCHAR(100),
    effectiveness_score INTEGER DEFAULT 0,
    usage_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_brands_user_id ON brands(user_id);
CREATE INDEX idx_products_brand_id ON products(brand_id);
CREATE INDEX idx_videos_brand_id ON videos(brand_id);
CREATE INDEX idx_videos_status ON videos(status);
CREATE INDEX idx_scripts_brand_id ON scripts(brand_id);
```

---

## PART 4: BACKEND CODE EXAMPLES

### `backend/requirements.txt`
```txt
fastapi==0.104.1
uvicorn[standard]==0.24.0
sqlalchemy==2.0.23
psycopg2-binary==2.9.9
alembic==1.12.1
python-dotenv==1.0.0
pydantic==2.5.0
pydantic-settings==2.1.0

# AI/ML
openai==1.3.7
anthropic==0.7.0
httpx==0.25.2
elevenlabs==0.2.26

# Video processing
ffmpeg-python==0.2.0
pillow==10.1.0

# Web scraping
beautifulsoup4==4.12.2
selenium==4.15.2
requests==2.31.0

# Task queue
celery==5.3.4
redis==5.0.1

# Cloud services
boto3==1.34.0  # AWS S3
google-auth==2.25.2  # YouTube
google-api-python-client==2.110.0

# Email
sendgrid==6.11.0

# Utilities
python-multipart==0.0.6
```

### `backend/app/main.py` - FastAPI Entry Point
```python
from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from contextlib import asynccontextmanager
import os
from dotenv import load_dotenv

load_dotenv()

# Import routers (we'll create these)
from app.routers import brands, videos, scripts

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    print("🚀 Starting Viral AI API...")
    yield
    # Shutdown
    print("👋 Shutting down Viral AI API...")

app = FastAPI(
    title="Viral AI API",
    version="0.1.0",
    lifespan=lifespan
)

# CORS middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # Next.js dev
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Include routers
app.include_router(brands.router, prefix="/api/brands", tags=["brands"])
app.include_router(videos.router, prefix="/api/videos", tags=["videos"])
app.include_router(scripts.router, prefix="/api/scripts", tags=["scripts"])

@app.get("/")
async def root():
    return {
        "message": "Welcome to Viral AI API",
        "version": "0.1.0",
        "docs": "/docs"
    }

@app.get("/health")
async def health():
    return {"status": "healthy"}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(
        "app.main:app",
        host="0.0.0.0",
        port=8000,
        reload=True
    )
```

### `backend/app/services/brand_analyzer.py`
```python
from openai import OpenAI
from typing import Dict, List
import os
import json

client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

class BrandAnalyzer:
    """Analyzes brand data to create profile"""
    
    def analyze_brand(
        self,
        brand_name: str,
        industry: str,
        products: List[Dict],
        website_content: str = None,
        tone_preference: str = "professional"
    ) -> Dict:
        """
        Analyze brand and generate comprehensive profile
        """
        
        # Build context for GPT
        products_text = "\n".join([
            f"- {p['name']}: {p['description']}"
            for p in products
        ])
        
        prompt = f"""You are a brand analysis expert. Analyze this brand and create a detailed profile.

BRAND INFO:
- Name: {brand_name}
- Industry: {industry}
- Preferred Tone: {tone_preference}

PRODUCTS:
{products_text}

{f"WEBSITE CONTENT:\n{website_content[:1000]}" if website_content else ""}

Create a JSON profile with:
1. brand_voice_profile: Detailed description of tone, style, personality
2. key_themes: 5-7 content themes that would resonate
3. target_audience: Detailed persona (age, interests, pain points)
4. content_style: Video style recommendations
5. unique_value_props: What makes this brand unique

Return ONLY valid JSON, no markdown."""

        response = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[
                {
                    "role": "system",
                    "content": "You are a brand strategist who creates detailed brand profiles for content creation."
                },
                {
                    "role": "user",
                    "content": prompt
                }
            ],
            temperature=0.7,
            response_format={"type": "json_object"}
        )
        
        profile = json.loads(response.choices[0].message.content)
        return profile

# Example usage
if __name__ == "__main__":
    analyzer = BrandAnalyzer()
    
    test_brand = analyzer.analyze_brand(
        brand_name="TechGadgets Pro",
        industry="Consumer Electronics",
        products=[
            {
                "name": "SmartWatch X1",
                "description": "Fitness tracking smartwatch with 14-day battery life"
            },
            {
                "name": "Wireless Earbuds",
                "description": "Noise-cancelling earbuds with premium sound"
            }
        ],
        tone_preference="casual and energetic"
    )
    
    print(json.dumps(test_brand, indent=2))
```

### `backend/app/services/script_generator.py`
```python
from openai import OpenAI
from typing import Dict, List
import os
import json

client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

# Sample viral hooks (in production, load from database)
VIRAL_HOOKS = [
    "You're doing this completely wrong...",
    "I tried this for 30 days and here's what happened...",
    "This changed my life and it will change yours too...",
    "Stop wasting money on [X]...",
    "The secret that [industry] doesn't want you to know...",
    "I spent $1000 so you don't have to...",
    "This is the ONLY [product] you need...",
    "POV: You just discovered...",
    "Wait for it... 🤯",
    "If you're struggling with [problem], watch this..."
]

class ScriptGenerator:
    """Generates viral video scripts"""
    
    def generate_script(
        self,
        product_name: str,
        product_description: str,
        brand_voice: str,
        hook: str = None,
        duration_seconds: int = 60
    ) -> Dict:
        """
        Generate a viral video script
        """
        
        # Select random hook if not provided
        if not hook:
            import random
            hook = random.choice(VIRAL_HOOKS)
        
        prompt = f"""You are an expert short-form video scriptwriter specializing in viral content.

Create a {duration_seconds}-second video script for:

PRODUCT: {product_name}
DESCRIPTION: {product_description}
BRAND VOICE: {brand_voice}
HOOK: "{hook}"

REQUIREMENTS:
1. Start with the hook (first 3 seconds - must grab attention)
2. Identify a problem the viewer has (10 seconds)
3. Agitate the problem briefly (5 seconds)
4. Present the product as the solution (25 seconds)
5. Show benefits and features naturally (10 seconds)
6. Strong call-to-action (7 seconds)

STYLE:
- Conversational, like talking to a friend
- Short sentences (5-8 words each)
- Active voice
- Include 2-3 moments for visual emphasis (mark with [EMPHASIS])
- Match the brand voice: {brand_voice}

FORMAT: Return JSON:
{{
  "hook": "Opening hook sentence",
  "sentences": [
    "Sentence 1",
    "Sentence 2 [EMPHASIS]",
    ...
  ],
  "cta": "Call to action",
  "estimated_duration": 60,
  "visual_cues": ["cue 1", "cue 2"]
}}

Return ONLY valid JSON."""

        response = client.chat.completions.create(
            model="gpt-4o",
            messages=[
                {
                    "role": "system",
                    "content": "You are a viral short-form video scriptwriter. You understand TikTok, Instagram Reels, and YouTube Shorts."
                },
                {
                    "role": "user",
                    "content": prompt
                }
            ],
            temperature=0.8,  # Higher for creativity
            response_format={"type": "json_object"}
        )
        
        script = json.loads(response.choices[0].message.content)
        
        # Add metadata
        script["product_name"] = product_name
        script["hook_used"] = hook
        script["full_text"] = f"{script['hook']} {' '.join(script['sentences'])} {script['cta']}"
        
        return script
    
    def refine_script(
        self,
        original_script: str,
        feedback: str
    ) -> str:
        """
        Refine script based on feedback
        """
        
        prompt = f"""Original script:
{original_script}

Feedback: {feedback}

Rewrite the script incorporating this feedback. Keep the same structure but improve based on the notes."""

        response = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[
                {"role": "user", "content": prompt}
            ],
            temperature=0.7
        )
        
        return response.choices[0].message.content

# Example usage
if __name__ == "__main__":
    generator = ScriptGenerator()
    
    script = generator.generate_script(
        product_name="SmartWatch X1",
        product_description="Fitness tracking smartwatch with 14-day battery life, heart rate monitor, sleep tracking, and waterproof design",
        brand_voice="Casual, energetic, tech-enthusiast",
        duration_seconds=60
    )
    
    print(json.dumps(script, indent=2))
```

### `backend/app/services/video_generator.py`
```python
import os
import requests
from typing import Dict
from elevenlabs import generate, set_api_key, Voice
import boto3
from datetime import datetime

# Setup
set_api_key(os.getenv("ELEVENLABS_API_KEY"))
DID_API_KEY = os.getenv("DID_API_KEY")

class VideoGenerator:
    """Handles video generation pipeline"""
    
    def __init__(self):
        self.s3_client = boto3.client(
            's3',
            aws_access_key_id=os.getenv("AWS_ACCESS_KEY_ID"),
            aws_secret_access_key=os.getenv("AWS_SECRET_ACCESS_KEY")
        )
        self.bucket_name = os.getenv("AWS_BUCKET_NAME")
    
    def generate_voiceover(
        self,
        script_text: str,
        voice_id: str = "21m00Tcm4TlvDq8ikWAM"  # Default voice
    ) -> str:
        """
        Generate voiceover using ElevenLabs
        Returns: S3 URL of audio file
        """
        
        print(f"Generating voiceover for text: {script_text[:100]}...")
        
        # Generate audio
        audio = generate(
            text=script_text,
            voice=Voice(voice_id=voice_id),
            model="eleven_monolingual_v1"
        )
        
        # Save to temporary file
        temp_file = f"/tmp/voiceover_{datetime.now().timestamp()}.mp3"
        with open(temp_file, 'wb') as f:
            f.write(audio)
        
        # Upload to S3
        s3_key = f"voiceovers/{datetime.now().strftime('%Y/%m/%d')}/{os.path.basename(temp_file)}"
        self.s3_client.upload_file(
            temp_file,
            self.bucket_name,
            s3_key,
            ExtraArgs={'ContentType': 'audio/mpeg'}
        )
        
        # Generate S3 URL
        audio_url = f"https://{self.bucket_name}.s3.amazonaws.com/{s3_key}"
        
        os.remove(temp_file)
        
        return audio_url
    
    def generate_avatar_video(
        self,
        audio_url: str,
        presenter_id: str = "amy-jcwCkr1grs"  # Default D-ID avatar
    ) -> str:
        """
        Generate avatar video using D-ID
        Returns: S3 URL of video file
        """
        
        print(f"Creating avatar video with audio: {audio_url}")
        
        # Create D-ID talk
        url = "https://api.d-id.com/talks"
        headers = {
            "accept": "application/json",
            "content-type": "application/json",
            "authorization": f"Basic {DID_API_KEY}"
        }
        
        payload = {
            "source_url": f"https://create-images-results.d-id.com/DefaultPresenters/{presenter_id}/image.jpeg",
            "script": {
                "type": "audio",
                "audio_url": audio_url
            },
            "config": {
                "fluent": True,
                "pad_audio": 0
            }
        }
        
        # Start generation
        response = requests.post(url, json=payload, headers=headers)
        response.raise_for_status()
        
        talk_id = response.json()["id"]
        print(f"D-ID talk created: {talk_id}")
        
        # Poll for completion (in production, use webhooks)
        import time
        max_attempts = 60  # 5 minutes max
        attempt = 0
        
        while attempt < max_attempts:
            status_response = requests.get(
                f"{url}/{talk_id}",
                headers=headers
            )
            status_data = status_response.json()
            
            if status_data["status"] == "done":
                video_url = status_data["result_url"]
                print(f"Video ready: {video_url}")
                
                # Download and upload to S3
                video_response = requests.get(video_url)
                temp_file = f"/tmp/avatar_{talk_id}.mp4"
                
                with open(temp_file, 'wb') as f:
                    f.write(video_response.content)
                
                s3_key = f"avatars/{datetime.now().strftime('%Y/%m/%d')}/{talk_id}.mp4"
                self.s3_client.upload_file(
                    temp_file,
                    self.bucket_name,
                    s3_key,
                    ExtraArgs={'ContentType': 'video/mp4'}
                )
                
                final_url = f"https://{self.bucket_name}.s3.amazonaws.com/{s3_key}"
                os.remove(temp_file)
                
                return final_url
            
            elif status_data["status"] == "error":
                raise Exception(f"D-ID generation failed: {status_data}")
            
            time.sleep(5)
            attempt += 1
        
        raise TimeoutError("Video generation timed out")
    
    def add_subtitles(
        self,
        video_url: str,
        audio_url: str
    ) -> str:
        """
        Generate subtitles using Whisper and burn into video
        Returns: S3 URL of video with subtitles
        """
        
        from openai import OpenAI
        import ffmpeg
        
        client = OpenAI()
        
        # Download audio
        audio_response = requests.get(audio_url)
        temp_audio = f"/tmp/audio_{datetime.now().timestamp()}.mp3"
        with open(temp_audio, 'wb') as f:
            f.write(audio_response.content)
        
        # Transcribe with Whisper
        with open(temp_audio, 'rb') as audio_file:
            transcript = client.audio.transcriptions.create(
                model="whisper-1",
                file=audio_file,
                response_format="srt"  # Get SRT format
            )
        
        # Save SRT file
        temp_srt = f"/tmp/subtitles_{datetime.now().timestamp()}.srt"
        with open(temp_srt, 'w') as f:
            f.write(transcript)
        
        # Download video
        video_response = requests.get(video_url)
        temp_video_in = f"/tmp/video_in_{datetime.now().timestamp()}.mp4"
        temp_video_out = f"/tmp/video_out_{datetime.now().timestamp()}.mp4"
        
        with open(temp_video_in, 'wb') as f:
            f.write(video_response.content)
        
        # Burn subtitles into video with FFmpeg
        # (This is simplified - you'd want better styling)
        (
            ffmpeg
            .input(temp_video_in)
            .output(
                temp_video_out,
                vf=f"subtitles={temp_srt}:force_style='Fontsize=24,PrimaryColour=&H00FFFF,Bold=1'"
            )
            .overwrite_output()
            .run()
        )
        
        # Upload to S3
        s3_key = f"final_videos/{datetime.now().strftime('%Y/%m/%d')}/{os.path.basename(temp_video_out)}"
        self.s3_client.upload_file(
            temp_video_out,
            self.bucket_name,
            s3_key,
            ExtraArgs={'ContentType': 'video/mp4'}
        )
        
        final_url = f"https://{self.bucket_name}.s3.amazonaws.com/{s3_key}"
        
        # Cleanup
        for f in [temp_audio, temp_srt, temp_video_in, temp_video_out]:
            if os.path.exists(f):
                os.remove(f)
        
        return final_url

# Example usage
if __name__ == "__main__":
    generator = VideoGenerator()
    
    # Test script
    script = "Stop wasting money on expensive fitness trackers. The SmartWatch X1 gives you 14 days of battery life, accurate heart rate monitoring, and costs half the price. Get yours today and start tracking your fitness journey."
    
    # Generate voiceover
    audio_url = generator.generate_voiceover(script)
    print(f"Audio: {audio_url}")
    
    # Generate avatar video
    video_url = generator.generate_avatar_video(audio_url)
    print(f"Avatar video: {video_url}")
    
    # Add subtitles
    final_video = generator.add_subtitles(video_url, audio_url)
    print(f"Final video: {final_video}")
```

---

## PART 5: FRONTEND CODE EXAMPLES

### `frontend/app/onboarding/page.tsx`
```typescript
'use client';

import { useState } from 'react';
import { useRouter } from 'next/navigation';

export default function OnboardingPage() {
  const router = useRouter();
  const [loading, setLoading] = useState(false);
  const [formData, setFormData] = useState({
    brandName: '',
    industry: '',
    websiteUrl: '',
    targetAudience: '',
    toneOfVoice: 'professional',
    products: [
      { name: '', description: '', price: '', imageUrl: '' }
    ]
  });

  const addProduct = () => {
    setFormData({
      ...formData,
      products: [...formData.products, { name: '', description: '', price: '', imageUrl: '' }]
    });
  };

  const updateProduct = (index: number, field: string, value: string) => {
    const newProducts = [...formData.products];
    newProducts[index] = { ...newProducts[index], [field]: value };
    setFormData({ ...formData, products: newProducts });
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);

    try {
      const response = await fetch('/api/brands/onboard', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(formData)
      });

      if (!response.ok) throw new Error('Failed to onboard brand');

      const data = await response.json();
      router.push(`/dashboard?brandId=${data.brandId}`);
    } catch (error) {
      console.error('Onboarding error:', error);
      alert('Failed to onboard brand. Please try again.');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="min-h-screen bg-gray-50 py-12 px-4">
      <div className="max-w-3xl mx-auto">
        <h1 className="text-4xl font-bold mb-8">Setup Your Brand</h1>
        
        <form onSubmit={handleSubmit} className="space-y-6 bg-white p-8 rounded-lg shadow">
          {/* Brand Info */}
          <div>
            <label className="block text-sm font-medium mb-2">Brand Name</label>
            <input
              type="text"
              required
              value={formData.brandName}
              onChange={(e) => setFormData({ ...formData, brandName: e.target.value })}
              className="w-full px-4 py-2 border rounded-lg"
              placeholder="e.g., TechGadgets Pro"
            />
          </div>

          <div>
            <label className="block text-sm font-medium mb-2">Industry</label>
            <select
              required
              value={formData.industry}
              onChange={(e) => setFormData({ ...formData, industry: e.target.value })}
              className="w-full px-4 py-2 border rounded-lg"
            >
              <option value="">Select industry...</option>
              <option value="ecommerce">E-commerce</option>
              <option value="saas">SaaS</option>
              <option value="fashion">Fashion</option>
              <option value="beauty">Beauty</option>
              <option value="fitness">Fitness</option>
              <option value="food">Food & Beverage</option>
              <option value="tech">Technology</option>
              <option value="other">Other</option>
            </select>
          </div>

          <div>
            <label className="block text-sm font-medium mb-2">
              Website URL (optional)
            </label>
            <input
              type="url"
              value={formData.websiteUrl}
              onChange={(e) => setFormData({ ...formData, websiteUrl: e.target.value })}
              className="w-full px-4 py-2 border rounded-lg"
              placeholder="https://yourbrand.com"
            />
            <p className="text-sm text-gray-500 mt-1">
              We'll analyze your website to understand your brand better
            </p>
          </div>

          <div>
            <label className="block text-sm font-medium mb-2">Tone of Voice</label>
            <select
              value={formData.toneOfVoice}
              onChange={(e) => setFormData({ ...formData, toneOfVoice: e.target.value })}
              className="w-full px-4 py-2 border rounded-lg"
            >
              <option value="professional">Professional</option>
              <option value="casual">Casual & Friendly</option>
              <option value="energetic">Energetic & Exciting</option>
              <option value="inspiring">Inspiring & Motivational</option>
              <option value="funny">Funny & Entertaining</option>
              <option value="educational">Educational</option>
            </select>
          </div>

          <div>
            <label className="block text-sm font-medium mb-2">Target Audience</label>
            <textarea
              required
              value={formData.targetAudience}
              onChange={(e) => setFormData({ ...formData, targetAudience: e.target.value })}
              className="w-full px-4 py-2 border rounded-lg"
              rows={3}
              placeholder="e.g., Tech-savvy millennials aged 25-40 who value quality and innovation..."
            />
          </div>

          {/* Products */}
          <div>
            <div className="flex justify-between items-center mb-4">
              <label className="block text-sm font-medium">Products</label>
              <button
                type="button"
                onClick={addProduct}
                className="text-blue-600 hover:text-blue-800"
              >
                + Add Product
              </button>
            </div>

            {formData.products.map((product, index) => (
              <div key={index} className="mb-6 p-4 border rounded-lg">
                <h3 className="font-medium mb-3">Product {index + 1}</h3>
                
                <div className="space-y-3">
                  <input
                    type="text"
                    required
                    value={product.name}
                    onChange={(e) => updateProduct(index, 'name', e.target.value)}
                    className="w-full px-4 py-2 border rounded"
                    placeholder="Product name"
                  />
                  
                  <textarea
                    required
                    value={product.description}
                    onChange={(e) => updateProduct(index, 'description', e.target.value)}
                    className="w-full px-4 py-2 border rounded"
                    rows={2}
                    placeholder="Product description"
                  />
                  
                  <div className="grid grid-cols-2 gap-3">
                    <input
                      type="text"
                      value={product.price}
                      onChange={(e) => updateProduct(index, 'price', e.target.value)}
                      className="w-full px-4 py-2 border rounded"
                      placeholder="Price (e.g., $99)"
                    />
                    
                    <input
                      type="url"
                      value={product.imageUrl}
                      onChange={(e) => updateProduct(index, 'imageUrl', e.target.value)}
                      className="w-full px-4 py-2 border rounded"
                      placeholder="Image URL"
                    />
                  </div>
                </div>
              </div>
            ))}
          </div>

          {/* Submit */}
          <button
            type="submit"
            disabled={loading}
            className="w-full bg-blue-600 text-white py-3 rounded-lg font-medium hover:bg-blue-700 disabled:opacity-50"
          >
            {loading ? 'Setting up your brand...' : 'Complete Setup'}
          </button>
        </form>
      </div>
    </div>
  );
}
```

---

## PART 6: CELERY TASK FOR AUTOMATION

### `backend/app/tasks/generate_video.py`
```python
from celery import Celery
from app.services.script_generator import ScriptGenerator
from app.services.video_generator import VideoGenerator
from app.services.youtube_uploader import YouTubeUploader
from app.models.database import get_db, Videos, Products, Brands
import os
from datetime import datetime

# Setup Celery
celery_app = Celery(
    'viral_ai',
    broker=os.getenv('REDIS_URL'),
    backend=os.getenv('REDIS_URL')
)

@celery_app.task(bind=True, max_retries=3)
def generate_daily_video(self, brand_id: str):
    """
    Main task to generate a video for a brand
    This runs daily at 9am
    """
    
    try:
        db = next(get_db())
        
        # Get brand and select product
        brand = db.query(Brands).filter(Brands.id == brand_id).first()
        if not brand:
            raise ValueError(f"Brand {brand_id} not found")
        
        # Get products (rotate through them)
        products = db.query(Products).filter(
            Products.brand_id == brand_id,
            Products.is_active == True
        ).all()
        
        if not products:
            raise ValueError(f"No active products for brand {brand_id}")
        
        # Simple rotation: get product based on day of year
        day_of_year = datetime.now().timetuple().tm_yday
        product = products[day_of_year % len(products)]
        
        print(f"🎬 Generating video for {brand.name} - {product.name}")
        
        # Initialize services
        script_gen = ScriptGenerator()
        video_gen = VideoGenerator()
        
        # 1. Generate script
        print("📝 Generating script...")
        script = script_gen.generate_script(
            product_name=product.name,
            product_description=product.description,
            brand_voice=brand.brand_voice_profile.get('description', 'professional'),
            duration_seconds=60
        )
        
        # 2. Generate voiceover
        print("🎤 Generating voiceover...")
        audio_url = video_gen.generate_voiceover(
            script_text=script['full_text']
        )
        
        # 3. Generate avatar video
        print("🎥 Generating avatar video...")
        video_url = video_gen.generate_avatar_video(audio_url)
        
        # 4. Add subtitles
        print("📝 Adding subtitles...")
        final_video_url = video_gen.add_subtitles(video_url, audio_url)
        
        # 5. Generate description
        print("✍️ Generating description...")
        description = script_gen.generate_description(
            product_name=product.name,
            script_text=script['full_text'],
            product_url=product.product_url
        )
        
        # 6. Save to database
        video = Videos(
            brand_id=brand_id,
            product_id=product.id,
            final_video_url=final_video_url,
            voiceover_url=audio_url,
            avatar_video_url=video_url,
            title=f"{product.name} - {script['hook'][:50]}",
            description=description['text'],
            hashtags=description['hashtags'],
            status='completed',
            created_at=datetime.now()
        )
        db.add(video)
        db.commit()
        
        print(f"✅ Video generated successfully: {video.id}")
        
        # 7. Auto-upload to YouTube if enabled
        if brand.youtube_auto_post_enabled:
            print("📤 Uploading to YouTube...")
            uploader = YouTubeUploader(brand.youtube_refresh_token)
            youtube_url = uploader.upload_video(
                video_file_url=final_video_url,
                title=video.title,
                description=video.description,
                tags=video.hashtags
            )
            
            video.youtube_url = youtube_url
            video.published_at = datetime.now()
            db.commit()
            
            print(f"✅ Published to YouTube: {youtube_url}")
        
        # 8. Send email notification
        from app.utils.email import send_video_ready_email
        send_video_ready_email(
            user_email=brand.user.email,
            brand_name=brand.name,
            video_url=final_video_url,
            youtube_url=video.youtube_url if video.youtube_url else None
        )
        
        return {
            'status': 'success',
            'video_id': str(video.id),
            'video_url': final_video_url
        }
        
    except Exception as e:
        print(f"❌ Error generating video: {str(e)}")
        
        # Retry logic
        if self.request.retries < self.max_retries:
            raise self.retry(exc=e, countdown=60 * (self.request.retries + 1))
        
        # Final failure - notify user
        from app.utils.email import send_error_email
        send_error_email(
            user_email=brand.user.email,
            error_message=str(e)
        )
        
        return {
            'status': 'failed',
            'error': str(e)
        }

# Scheduler task
@celery_app.task
def run_daily_generation():
    """
    Runs every day at 9am
    Triggers video generation for all active brands
    """
    db = next(get_db())
    
    active_brands = db.query(Brands).filter(
        Brands.is_active == True
    ).all()
    
    print(f"🚀 Starting daily generation for {len(active_brands)} brands")
    
    for brand in active_brands:
        # Queue async task for each brand
        generate_daily_video.delay(str(brand.id))
    
    return f"Queued {len(active_brands)} video generations"

# Setup periodic task (add to celery beat schedule)
from celery.schedules import crontab

celery_app.conf.beat_schedule = {
    'daily-video-generation': {
        'task': 'app.tasks.generate_video.run_daily_generation',
        'schedule': crontab(hour=9, minute=0),  # Every day at 9:00 AM
    },
}
```

---

## PART 7: QUICK START SCRIPTS

### `scripts/setup.sh`
```bash
#!/bin/bash

echo "🚀 Setting up Viral AI MVP..."

# Check prerequisites
command -v node >/dev/null 2>&1 || { echo "❌ Node.js required but not installed. Aborting." >&2; exit 1; }
command -v python3 >/dev/null 2>&1 || { echo "❌ Python3 required but not installed. Aborting." >&2; exit 1; }
command -v psql >/dev/null 2>&1 || { echo "❌ PostgreSQL required but not installed. Aborting." >&2; exit 1; }

echo "✅ Prerequisites check passed"

# Setup backend
echo "📦 Setting up backend..."
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Copy env template
if [ ! -f .env ]; then
    cp .env.example .env
    echo "⚠️  Please fill in .env file with your API keys"
fi

# Setup frontend
echo "📦 Setting up frontend..."
cd ../frontend
npm install

# Copy env template
if [ ! -f .env.local ]; then
    cp .env.local.example .env.local
    echo "⚠️  Please fill in .env.local file"
fi

echo "✅ Setup complete!"
echo ""
echo "Next steps:"
echo "1. Fill in backend/.env with your API keys"
echo "2. Fill in frontend/.env.local with your config"
echo "3. Setup Supabase database (run SQL from Part 3)"
echo "4. Run: ./scripts/dev.sh"
```

### `scripts/dev.sh`
```bash
#!/bin/bash

echo "🚀 Starting Viral AI development servers..."

# Start Redis (needed for Celery)
redis-server --daemonize yes

# Start backend in background
cd backend
source venv/bin/activate
uvicorn app.main:app --reload --port 8000 &
BACKEND_PID=$!

# Start Celery worker
celery -A app.tasks.generate_video worker --loglevel=info &
CELERY_PID=$!

# Start frontend
cd ../frontend
npm run dev &
FRONTEND_PID=$!

echo "✅ All servers started!"
echo "   Frontend: http://localhost:3000"
echo "   Backend:  http://localhost:8000"
echo "   Docs:     http://localhost:8000/docs"
echo ""
echo "Press Ctrl+C to stop all servers"

# Wait for Ctrl+C
trap "kill $BACKEND_PID $CELERY_PID $FRONTEND_PID; exit" INT
wait
```

---

## TESTING THE SYSTEM

### Quick Test Script
```python
# test_e2e.py - Run this to test the full pipeline

from app.services.brand_analyzer import BrandAnalyzer
from app.services.script_generator import ScriptGenerator
from app.services.video_generator import VideoGenerator

def test_full_pipeline():
    print("🧪 Testing full video generation pipeline...\n")
    
    # 1. Brand Analysis
    print("1️⃣ Analyzing brand...")
    analyzer = BrandAnalyzer()
    brand = analyzer.analyze_brand(
        brand_name="Test Brand",
        industry="E-commerce",
        products=[{
            "name": "Test Product",
            "description": "Amazing product that solves problems"
        }]
    )
    print("✅ Brand analyzed")
    print(f"   Voice: {brand['brand_voice_profile'][:100]}...\n")
    
    # 2. Script Generation
    print("2️⃣ Generating script...")
    script_gen = ScriptGenerator()
    script = script_gen.generate_script(
        product_name="Test Product",
        product_description="Amazing product that solves problems",
        brand_voice=brand['brand_voice_profile']
    )
    print("✅ Script generated")
    print(f"   Hook: {script['hook']}")
    print(f"   Length: {len(script['full_text'])} chars\n")
    
    # 3. Video Generation
    print("3️⃣ Generating video (this takes 2-3 minutes)...")
    video_gen = VideoGenerator()
    
    print("   3a. Generating voiceover...")
    audio_url = video_gen.generate_voiceover(script['full_text'])
    print(f"   ✅ Audio: {audio_url}")
    
    print("   3b. Generating avatar video...")
    video_url = video_gen.generate_avatar_video(audio_url)
    print(f"   ✅ Avatar: {video_url}")
    
    print("   3c. Adding subtitles...")
    final_url = video_gen.add_subtitles(video_url, audio_url)
    print(f"   ✅ Final: {final_url}\n")
    
    print("🎉 SUCCESS! Full pipeline completed!")
    print(f"📹 Your video: {final_url}")
    
    return final_url

if __name__ == "__main__":
    test_full_pipeline()
```

---

## DEPLOYMENT CHECKLIST

### Pre-Launch
- [ ] All environment variables set in production
- [ ] Database migrations run
- [ ] S3 bucket created and configured
- [ ] Domain DNS configured
- [ ] SSL certificate active
- [ ] API rate limits configured
- [ ] Error monitoring setup (Sentry)
- [ ] Backup strategy in place

### Launch Day
- [ ] Deploy backend to Railway
- [ ] Deploy frontend to Vercel
- [ ] Test full E2E flow in production
- [ ] Setup monitoring alerts
- [ ] Prepare support email/chat
- [ ] Have rollback plan ready

### Post-Launch
- [ ] Monitor error logs daily
- [ ] Track API costs
- [ ] Collect user feedback
- [ ] Fix critical bugs within 24h
- [ ] Plan week 2 improvements

---

## 🎯 YOU'RE READY!

You now have:
✅ Complete code templates
✅ Database schema
✅ API integration examples
✅ Setup scripts
✅ Testing framework
✅ Deployment checklist

**Next action:** Run `./scripts/setup.sh` and start building!

**Questions? Issues? Need help?**
- Check the main implementation plan
- Review the 90-day checklist
- Test individual components first
- Don't try to build everything at once!

**Remember:** MVP first, perfection later. Ship it! 🚀
