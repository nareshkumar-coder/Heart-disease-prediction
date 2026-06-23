# Gemini AI Setup Guide

## 🔑 How to Enable AI Features

The Heart Health Guardian application uses Google's Gemini AI to generate clinical insights. To enable this feature, you need to set up an API key.

---

## Step 1: Get Gemini API Key

1. Visit: https://makersuite.google.com/app/apikey
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the key (looks like: `AIzaSy...`)

---

## Step 2: Configure the Application

### Create `.env.local` file:

In your project root (`d:\heart-disease-prediction`), create a file named `.env.local`:

```.env
GEMINI_API_KEY=YOUR_API_KEY_HERE
```

Replace `YOUR_API_KEY_HERE` with your actual API key.

**Example:**
```.env
GEMINI_API_KEY=AIzaSyDp7F3xQm9RkL8nJ2vB6tF1mN4pK8jH7sW
```

---

## Step 3: Restart the Development Server

```bash
# Stop the current server (Ctrl+C)
# Then restart:
npm run dev
```

---

## ✅ How to Verify It's Working

1. Login to the application
2. Go to "New Analysis"
3. Enter patient details and submit
4. **If AI is working:** You'll see detailed clinical insights in the report
5. **If AI is not working:** You'll see basic ML predictions only (fallback mode)

---

## 🔒 Security Notes

- ✅ `.env.local` is automatically ignored by git (see `.gitignore`)
- ✅ Never commit API keys to source control
- ✅ API key is only used in the browser (client-side)
- ⚠️ For production, use server-side API calls

---

## 🛠️ Current Status

### Without API Key:
- ✅ ML Predictions: **Working** (Random Forest algorithm)
- ✅ Risk Classification: **Working** (High/Medium/Low)
- ✅ Feature Importance: **Working**
- ❌ AI Clinical Insights: **Not Working** (falls back to basic explanations)
- ❌ Similar Case Context: **Limited** (RAG works but no AI analysis)

### With API Key:
- ✅ All of the above **PLUS**
- ✅ AI-Generated Differential Diagnosis (4-5 insights)
- ✅ Physician Action Recommendations
- ✅ Historical Case Comparisons
- ✅ Clinical Reasoning Explanations

---

## 🐛 Troubleshooting

### Issue: "AI not generating insights"

**Check:**
1. `.env.local` file exists in project root
2. Variable name is exactly `GEMINI_API_KEY` (case-sensitive)
3. Server was restarted after creating `.env.local`
4. API key is valid (test at https://makersuite.google.com)

### Issue: "API quota exceeded"

Gemini has free tier limits:
- 60 requests per minute
- 1,500 requests per day

**Solution:** Wait or upgrade to paid tier

### Issue: "Model not found"

The app uses `gemini-3-pro-preview`. If this model is unavailable, update `services/geminiService.ts`:

```typescript
model: 'gemini-1.5-flash'  // Alternative model
```

---

## 📊 What Happens Without API Key?

The application will still work! It falls back to:

```typescript
// Fallback explanation (from mlService.ts)
explanation: [
  "Elevated cardiovascular risk detected based on vital parameters",
  "Multiple risk factors present in patient profile",
  "Clinical correlation advised with patient history"
]
guidance: "Recommend comprehensive cardiac workup and specialist consultation"
```

This is functional but less detailed than AI-generated insights.

---

## 💡 Development vs Production

### Development (Current Setup):
- API key in `.env.local`
- Client-side API calls
- Good for testing

### Production (Recommended):
- Create backend API endpoint
- Store API key on server
- Client calls your backend
- Backend calls Gemini
- Better security + rate limiting

---

## 🔗 Useful Links

- Gemini API Docs: https://ai.google.dev/docs
- Get API Key: https://makersuite.google.com/app/apikey
- Pricing: https://ai.google.dev/pricing
- Support: https://developers.google.com/workspace/chat

---

**Current File Location:** `d:\heart-disease-prediction\docs\GEMINI_AI_SETUP.md`  
**Last Updated:** 2026-02-01
