# SkillSwap Vapi AI Tutor Implementation Guide

## Overview
This document explains the complete Vapi AI integration for the SkillSwap platform's AI Tutor feature. It covers the setup, architecture, changes made, and how the system works end-to-end.

---

## What is Vapi?

**Vapi** is a voice AI platform that enables real-time voice conversations with AI assistants. Instead of text-based chat, users can speak naturally to learn skills through voice interaction.

**Key Features Used:**
- Real-time voice transcription (speech-to-text)
- AI response generation (text-to-speech)
- Natural conversation handling
- Web SDK for browser-based integration

---

## Architecture

### System Flow

```
User Browser (Client)
    ↓
    └─→ Vapi Web SDK (Import @vapi-ai/web)
        ↓
        ├─→ Authenticates with Public API Key
        ├─→ Starts call with inline Tutor Assistant config
        ├─→ Streams audio (user speech)
        ├─→ Receives transcripts (real-time + final)
        └─→ Displays messages in UI
    ↓
Vapi Cloud (api.vapi.ai)
    ├─→ Routes to GPT-4o-mini LLM
    ├─→ Applies skill-teaching system prompt
    └─→ Routes response to 11labs voice
    ↓
User hears tutor response
```

### Key Components

#### 1. **Client-Side (React)**
- **File:** `/client/src/pages/AITutor.jsx`
- Initializes Vapi instance
- Manages call lifecycle (start/stop)
- Aggregates transcripts
- Displays messages

#### 2. **Server-Side (Express)**
- **File:** `/server/controllers/aiTutorController.js`
- Creates persistent session records
- Tracks usage metrics
- Stores session data (not used for real-time calls)

#### 3. **Environment Config**
- **File:** `/client/.env`
- `VITE_VAPI_PUBLIC_KEY` - Vapi authentication
- `VITE_API_URL` - Backend API endpoint

---

## Implementation Details

### Step 1: Install Vapi Web SDK

```bash
npm install @vapi-ai/web
```

**File Modified:** `/client/package.json`
- Added `@vapi-ai/web` dependency (v2.3.7+)

### Step 2: Environment Configuration

**File:** `/client/.env`
```env
VITE_API_URL=http://localhost:5000/api
VITE_VAPI_PUBLIC_KEY=3abc58a4-82e3-42dc-93f3-622a89633601
```

**Why separate from server?**
- Vite only exposes env vars starting with `VITE_`
- Public key is safe to expose (not secret)
- Server has its own `VAPI_API_KEY` for backend operations

### Step 3: Initialize Vapi Instance

**File:** `/client/src/pages/AITutor.jsx` - `useEffect` hook

```javascript
const vapi = new Vapi(vapiPublicKey);
vapiRef.current = vapi;
```

**Purpose:** Creates Vapi client that manages WebRTC connection to Vapi cloud.

### Step 4: Create Tutor Assistant Dynamically

**File:** `/client/src/pages/AITutor.jsx` - `handleStartCall()` function

```javascript
const tutorAssistant = {
  model: {
    provider: 'openai',
    model: 'gpt-4o-mini',
    messages: [
      {
        role: 'system',
        content: `You are SkillSwap AI Tutor - expert at teaching ${skill}...`
      }
    ],
    temperature: 0.7,
    maxTokens: 500,
  },
  voice: {
    provider: '11labs',
    voiceId: 'sarah',
  },
  firstMessage: `Hi! I'm your ${skill} tutor...`,
  firstMessageMode: 'assistant-speaks-first',
};

await vapiRef.current.start(tutorAssistant);
```

**Why inline config instead of Dashboard ID?**
- Ensures skill-specific behavior every call
- System prompt prevents clinic/scheduling persona bleed
- Dynamically customizes based on selected skill
- Avoids configuration drift

### Step 5: Handle Real-Time Events

**File:** `/client/src/pages/AITutor.jsx`

#### Event Listeners:

1. **call-start**
   - Triggered when audio connection established
   - Sets UI state (call active)
   - Ready to receive transcripts

2. **message (type: 'transcript')**
   - Streams transcript updates in real-time
   - Can be partial or final
   - Aggregated to prevent spam (see below)

3. **call-end**
   - User or system ends call
   - Cleanup: stops audio, closes connection

4. **error**
   - Catches Vapi errors
   - Displays to user via toast

### Step 6: Transcript Aggregation Logic

**Problem:** Vapi sends partial transcripts as user speaks, causing every word to appear as separate message.

**Solution:** Buffer and aggregate transcripts

```javascript
// Store partial transcripts per role
const partialByRoleRef = useRef({ user: '', assistant: '' });

// Auto-commit after silence (1 second timeout)
const flushTimersRef = useRef({ user: null, assistant: null });

// Deduplicate final messages
const lastCommittedRef = useRef({ user: '', assistant: '' });

// When transcript received:
if (isFinal) {
  // Commit immediately for final transcripts
  commitTranscript(role, transcript);
} else {
  // Buffer partial, schedule auto-commit in 1s
  flushTimersRef.current[role] = setTimeout(() => {
    commitTranscript(role, partialByRoleRef.current[role]);
  }, 1000);
}
```

**Result:** Full sentences appear as complete blocks, not fragmented.

### Step 7: Session Tracking

**File:** `/server/controllers/aiTutorController.js` - `startAISession()`

Creates session record in database:
```javascript
const session = await Session.create({
  mentor: req.user._id,
  learner: req.user._id,
  skill,
  scheduledAt: new Date(),
  type: 'ai',
});
```

**Purpose:** Track which skills users learned and duration.

---

## Call Lifecycle

### 1. **User selects skill from Dashboard**
```
Dashboard.jsx → onClick = handleAITutor()
  ↓
Navigate to /ai-session with skill state
```

### 2. **AI Tutor page loads**
```javascript
useEffect(() => {
  // Session initialized with database record
  const response = await aiTutorAPI.startSession(skill);
  setSessionId(response.data._id);
});
```

### 3. **User clicks "Start Vapi Call"**
```javascript
handleStartCall()
  → Vapi.start(tutorAssistant)
  → WebRTC connection to Vapi
  → call-start event fires
```

### 4. **Conversation Loop**
```
User speaks
  ↓
Microphone captures audio
  ↓
Vapi sends to speech-to-text
  ↓
Transcript sent to client
  ↓
Client aggregates and displays
  ↓
Transcript sent to GPT-4o-mini + system prompt
  ↓
Response generated
  ↓
Text-to-speech (11labs Sarah voice)
  ↓
Audio streamed to user
```

### 5. **User clicks "End Vapi Call"**
```javascript
handleStopCall()
  → vapi.stop()
  → call-end event fires
  → Cleanup timers
```

---

## What Changed From Original

### Removed (Eliminated Gemini Integration)
- ❌ `server/services/geminiService.js` - Gemini text API
- ❌ `GEMINI_API_KEY` environment variable
- ❌ Text-based `/api/ai/session/:id/message` endpoint usage
- ❌ `sendMessage` from `apiService.js`
- ❌ Database text message storage

### Added (Vapi Voice Integration)
- ✅ `@vapi-ai/web` npm dependency
- ✅ Inline tutor assistant creation
- ✅ Real-time transcript aggregation
- ✅ Voice event listeners (call-start, message, call-end, error)
- ✅ System prompt injection for skill teaching
- ✅ 11labs voice provider integration

### Modified

#### `/client/src/pages/AITutor.jsx`
- Replaced text input form with "Start/Stop Vapi Call" button
- Changed from `handleSendMessage()` form submission to `handleStartCall()` click handler
- Added Vapi event binding (message, call-start, call-end, error)
- Implemented partial transcript buffering with 1s timeout
- Added deduplication of final transcripts
- Dynamic tutor assistant config (skill-specific system prompt)

#### `/client/src/services/apiService.js`
- Removed `sendMessage` API call
- Kept `startSession` for database session tracking
- Enhanced request logging for debugging

#### `/server/controllers/aiTutorController.js`
- Updated `sendAIMessage` controller (now unused in voice flow)
- Changed platform string from 'gemini' to 'vapi'
- Added input validation for future text API use

#### `/server/routes/aiTutorRoutes.js`
- Updated comments from "Gemini" to "Vapi"
- Route structure unchanged (backward compatible)

#### Environment Files
- `/client/.env` - Added `VITE_VAPI_PUBLIC_KEY`
- `/server/.env` - Replaced `GEMINI_API_KEY` with `VAPI_API_KEY` (pre-configured)

---

## System Prompt (The Teaching Brain)

Located in `/client/src/pages/AITutor.jsx` `handleStartCall()`:

```
You are SkillSwap AI Tutor - expert at teaching [SKILL].
Your role:
1. Ask learner's current level and learning goals
2. Explain concepts step-by-step with practical examples
3. Provide real-world use cases and applications
4. Give notes/summaries at the end of explanations
5. Answer questions and guide practice
6. Be encouraging, patient, and clear

IMPORTANT: Teach ONLY [SKILL]. 
Never act as clinic staff, scheduler, or support agent. 
Politely redirect unrelated topics back to [SKILL].
```

**Why this matters:**
- Enforces skill-only behavior regardless of Vapi dashboard config
- Prevents persona bleed (clinic assistant → tutor)
- Dynamically customized for each skill
- Clear boundaries prevent off-topic responses

---

## Configuration Reference

### Vapi Assistant Config (Inline)

```javascript
{
  model: {
    provider: 'openai',           // Must be 'openai'
    model: 'gpt-4o-mini',         // Fast, cost-effective LLM
    messages: [{ system prompt }], // Controls behavior
    temperature: 0.7,             // Creativity (0-1, higher = more creative)
    maxTokens: 500,               // Max response length
  },
  voice: {
    provider: '11labs',           // Text-to-speech provider
    voiceId: 'sarah',             // Female voice, clear pronunciation
  },
  firstMessage: '...',            // Initial greeting
  firstMessageMode: 'assistant-speaks-first',
}
```

### Environment Variables

| Variable | Location | Purpose | Example |
|----------|----------|---------|---------|
| `VITE_VAPI_PUBLIC_KEY` | `.env` | Frontend authentication | `3abc58a4-82e3-42dc-93f3-622a89633601` |
| `VAPI_API_KEY` | Server `.env` | Backend authentication | `9c6d9c06-f1ec-4c48-ad50-dcd8ef2bb29e` |
| `VITE_API_URL` | `.env` | Backend endpoint | `http://localhost:5000/api` |

---

## How to Use

### Start Development Servers

```bash
# Terminal 1 - Backend
cd server
npm run dev

# Terminal 2 - Frontend
cd client
npm run dev
```

### Access AI Tutor

1. Login to http://localhost:5173
2. Go to Dashboard
3. Select a skill (e.g., "React", "JavaScript")
4. Click "Start AI Session"
5. Click "Start Vapi Call" button
6. Grant microphone permission
7. Speak naturally to tutor
8. Listen for voice response
9. Click "End Vapi Call" when done

---

## Error Handling

### Common Issues

#### 1. **"Missing Vapi config: VITE_VAPI_PUBLIC_KEY"**
- **Cause:** Public key not in `/client/.env`
- **Fix:** Add `VITE_VAPI_PUBLIC_KEY=<key>` to `.env`

#### 2. **POST /call/web 400 (Bad Request)**
- **Cause:** Invalid assistant config payload
- **Fix:** Verify assistant object has required `model` and `voice` fields

#### 3. **No microphone input**
- **Cause:** Browser permission denied
- **Fix:** Check browser settings → Allow microphone for localhost

#### 4. **Assistant still speaking as clinic staff**
- **Cause:** Old session credentials cached
- **Fix:** Hard refresh browser (Cmd+Shift+R) and restart call

---

## Performance Notes

- **Transcript Delay:** ~200-500ms (speech-to-text latency)
- **Response Time:** ~1-2s (LLM generation + TTS)
- **Aggregation Timeout:** 1 second (balances responsiveness vs. spam)
- **Max Response:** 500 tokens (~350 words)
- **Voice:** 11labs Sarah (natural, clear, fast)

---

## Future Enhancements

1. **Multi-turn memory** - Store conversation history across sessions
2. **Notes export** - Let users download tutor notes
3. **Progress tracking** - Record learned concepts per user
4. **Custom voices** - Allow users to pick voice preference
5. **Offline fallback** - Text-based chat if call fails
6. **Screen sharing** - Show code examples during React lessons
7. **Skill certificates** - Auto-generate completion badges

---

## References

- **Vapi Docs:** https://docs.vapi.ai
- **Web SDK:** https://github.com/VapiAI/web
- **11labs Voices:** https://elevenlabs.io/docs/voices
- **OpenAI Models:** https://platform.openai.com/docs/models

---

## Support

For issues or questions:
1. Check `/client/src/pages/AITutor.jsx` console logs (F12)
2. Verify environment variables in `.env`
3. Review browser Network tab for Vapi API calls
4. Test microphone access: https://recordrtc.org

---

**Last Updated:** March 6, 2026
**Status:** Production Ready ✅
