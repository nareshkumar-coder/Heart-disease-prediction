# 🔧 Troubleshooting Guide - Heart Health Guardian

## Common Issues & Solutions

---

## Issue 1: AI Not Working / Generic Predictions

### ❌ Symptom:
- Reports show basic explanations like "Elevated cardiovascular risk detected"
- No detailed clinical insights
- Missing AI-generated recommendations

### ✅ Solution:
**You need to set up Gemini API key!**

1. **Get API Key:**
   - Visit: https://makersuite.google.com/app/apikey
   - Sign in and create an API key

2. **Create `.env.local` file** in project root:
   ```
   GEMINI_API_KEY=your_api_key_here
   ```

3. **Restart server:**
   ```bash
   # Press Ctrl+C to stop
   npm run dev
   ```

📖 **Detailed Guide:** See `docs/GEMINI_AI_SETUP.md`

**Good News:** The app works WITHOUT the API key, just with limited AI features!

---

## Issue 2: "Start Analysis Session" Button Not Working

### ❌ Symptom:
- Button doesn't respond
- Form doesn't submit
- No report generated

### ✅ Checklist:
1. **Patient Name filled?** (Required field)
2. **All numeric fields valid?** (Age, BP, Cholesterol, etc.)
3. **Logged in?** Must be authenticated to create reports
4. **Check browser console** for errors (F12 → Console tab)

### Common Fixes:
- **Refresh the page** and try again
- **Clear localStorage:** Browser console → `localStorage.clear()`
- **Check terminal** for errors

---

## Issue 3: Page is Blank / White Screen

### ✅ Solution:
1. **Check if dev server is running:**
   ```bash
   npm run dev
   ```

2. **Clear browser cache:**
   - Ctrl+Shift+Delete (Chrome/Edge)
   - Clear cached images and files

3. **Check terminal for build errors**

---

## Issue 4: Login Not Working

### ❌ Symptom:
- "Credentials not found" error
- Can't access dashboard

### ✅ Solutions:

**Use Demo Account:**
```
Email: dr.jenkins@hospital.org
Password: password
```

**Or Your Registered Account:**
```
Email: gokul@0rg
Password: password123
```

**Register New Account:**
- Click "Apply for Credentials" on login page

---

## Issue 5: Reports Not Saving

### ✅ Solution:
- Reports are saved in **browser localStorage**
- **Don't clear browser data** if you want to keep reports
- Export important reports before clearing cache

---

## Issue 6: Case Library Not Loading

### ❌ Symptom:
- "Load from Diagnostic Reference Library" shows no cases

### ✅ Check:
1. **File exists:** `src/data/heart_cases.json`
2. **Import working:** Check browser console for errors
3. **Try refreshing** the page

---

## Issue 7: Slow Performance

### ✅ Solutions:
- **Close other tabs** to free memory
- **Use Chrome or Edge** (better performance)
- **Clear old reports:**
  ```javascript
  // In browser console:
  localStorage.removeItem('hg_reports')
  localStorage.removeItem('hg_blockchain')
  ```

---

## Issue 8: Port 3000 Already in Use

### ❌ Error:
```
Port 3000 is already in use
```

### ✅ Solution:
**Option 1:** Stop other process using port 3000
```bash
# Windows:
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

**Option 2:** Use different port
```bash
# Edit vite.config.ts, change port to 3001
```

---

## Issue 9: TypeScript Errors

### ✅ Solution:
```bash
# Reinstall dependencies
npm install

# Clear cache and rebuild
npm run build
```

---

## Issue 10: Can't See New Analysis Page

### ❌ Symptom:
- Redirected to login
- 404 error

### ✅ Solution:
1. **Make sure you're logged in**
2. **Use sidebar** to navigate: "New Analysis"
3. **Direct URL:** http://localhost:3000/#/new-analysis

---

## 🎯 Quick Diagnosis

**Copy this into browser console (F12) to check system status:**

```javascript
console.log('=== Heart Health Guardian Status ===');
console.log('Logged In:', !!localStorage.getItem('hg_session'));
console.log('Reports Count:', JSON.parse(localStorage.getItem('hg_reports') || '[]').length);
console.log('API Key Set:', !!import.meta.env.VITE_GEMINI_API_KEY);
console.log('Current Page:', window.location.hash);
```

---

## 📞 Still Having Issues?

1. **Check terminal output** for errors
2. **Check browser console** (F12 → Console tab)
3. **Try these steps:**
   - Clear browser cache
   - Restart dev server
   - Clear localStorage
   - Re-login

---

## ✅ Verification Checklist

After fixing issues, verify:
- [ ] Can login successfully
- [ ] Can navigate to New Analysis
- [ ] Can fill patient form
- [ ] "Start Analysis Session" button works
- [ ] Report is generated
- [ ] Report shows in Medical Archive
- [ ] Can view report details

---

**File Location:** `d:\heart-disease-prediction\docs\TROUBLESHOOTING.md`  
**Last Updated:** 2026-02-01
