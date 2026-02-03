# OpenClaw Conductor - Development Plan

**Goal:** Build intelligent triage and multi-model orchestration directly into OpenClaw

**Status:** Planning Phase
**Started:** 2026-02-03
**Approach:** Fork OpenClaw and integrate conductor features at the architecture level

---

## 🎯 Executive Summary

We're building **OpenClaw Conductor** - a fork of OpenClaw that adds:

1. **Intelligent Triage** - Auto-classify messages as simple questions vs development tasks
2. **Multi-Model Orchestration** - Route tasks to optimal AI models based on capabilities
3. **Parallel Execution** - Run multiple tasks concurrently across projects
4. **Discord Integration** - Auto-map channels to project workspaces
5. **Autonomous Operation** - No explicit invocation needed

**Why Fork Instead of Skill:**
- Our features are architectural changes, not plugins
- Need direct control over message routing
- Want proper debugging and error handling
- Skill system was causing fundamental integration issues

---

## 📋 Phase 1: Setup & Understanding (Week 1)

### 1.1 Fork Setup ✅
- [x] Fork OpenClaw to github.com/johnsonfarmsus/openclaw-conductor
- [x] Clone locally to `openclaw-conductor/` folder
- [ ] Set up upstream remote for syncing with original OpenClaw
- [ ] Create development branch: `feature/conductor-integration`

### 1.2 Codebase Exploration
**Goal:** Understand OpenClaw's message routing architecture

**Key Files to Study:**
- [ ] Find Discord message handler (likely in `src/channels/discord/`)
- [ ] Locate agent routing logic (how messages get to agents)
- [ ] Understand agent execution flow
- [ ] Find binding resolution (how `skill:` and `agent:` bindings work)
- [ ] Study session management

**Documentation:**
- [ ] Map out message flow: Discord → Gateway → Router → Agent
- [ ] Document current routing decisions
- [ ] Identify integration points for triage layer

### 1.3 Development Environment
- [ ] Install dependencies: `npm install`
- [ ] Build from source: `npm run build`
- [ ] Run local gateway: `npm start gateway -- --dev`
- [ ] Test Discord connection with dev instance
- [ ] Set up TypeScript/debugging tools

---

## 📋 Phase 2: Triage Integration (Week 2)

### 2.1 Triage Module Port
**Goal:** Port our existing triage logic into OpenClaw

**Tasks:**
- [ ] Create `src/triage/` directory
- [ ] Port triage classifier from claw-conductor
- [ ] Add triage configuration to OpenClaw config schema
- [ ] Write TypeScript interfaces for triage results

**Key Files:**
```typescript
src/triage/
├── index.ts           // Main triage entry point
├── classifier.ts      // Classification logic
├── config.ts          // Triage configuration
└── types.ts           // TypeScript interfaces
```

### 2.2 Message Router Integration
**Goal:** Insert triage before agent routing

**Tasks:**
- [ ] Find message routing code (likely in gateway or agent dispatcher)
- [ ] Add triage layer BEFORE agent selection
- [ ] Create two routing paths:
  - Simple: Fast model, quick response
  - Development: Orchestrator path
- [ ] Preserve existing routing for backward compatibility

**Pseudo-code:**
```typescript
async function routeMessage(message: Message): Promise<Response> {
  // NEW: Triage layer
  const classification = await triage.classify(message.content);

  if (classification === 'simple') {
    return await handleSimpleRequest(message);
  } else if (classification === 'development') {
    return await handleDevelopmentRequest(message);
  }

  // Fallback to original routing
  return await originalRouter(message);
}
```

### 2.3 Testing
- [ ] Test simple message routing
- [ ] Test development message routing
- [ ] Test user override triggers (`!simple`, `!dev`)
- [ ] Verify backward compatibility with existing agents

---

## 📋 Phase 3: Orchestrator Integration (Week 3)

### 3.1 Orchestrator Module Port
**Goal:** Integrate our multi-model orchestration engine

**Tasks:**
- [ ] Create `src/orchestrator/` directory
- [ ] Port orchestrator, decomposer, router, worker pool from claw-conductor
- [ ] Convert Python to TypeScript (or keep as subprocess)
- [ ] Add orchestrator configuration

**Decision Point: Python vs TypeScript**

**Option A: Keep Python (Faster)**
- Port existing Python code to `src/orchestrator/python/`
- OpenClaw calls via subprocess
- Reuse all our tested code

**Option B: Rewrite in TypeScript (Cleaner)**
- Full TypeScript integration
- Better type safety
- Slower initial development

**Recommendation:** Option A for MVP, Option B for long-term

### 3.2 Model Registry Integration
**Goal:** Use our agent-registry.json for model capabilities

**Tasks:**
- [ ] Port agent-registry.json to OpenClaw config
- [ ] Add model capability scoring system
- [ ] Integrate with OpenClaw's existing model configuration
- [ ] Support both OpenClaw models and our registry

### 3.3 Task Execution
**Goal:** Execute orchestrated tasks using OpenClaw's agent system

**Tasks:**
- [ ] Create task execution wrapper
- [ ] Use OpenClaw's agent execution for each task
- [ ] Implement parallel execution (worker pool)
- [ ] Add task dependency resolution
- [ ] Handle task failures and retries

---

## 📋 Phase 4: Discord Channel Mapping (Week 4)

### 4.1 Channel Detection
**Goal:** Auto-map Discord channels to project workspaces

**Tasks:**
- [ ] Port channel-workspace-map.json system
- [ ] Integrate with Discord message metadata
- [ ] Auto-detect project from channel name
- [ ] Create workspace if doesn't exist

### 4.2 Project Management
**Goal:** Automatic project initialization

**Tasks:**
- [ ] Auto-create `/root/projects/{channel-name}/`
- [ ] Initialize git repository
- [ ] Create GitHub repo (optional)
- [ ] Set up project metadata

---

## 📋 Phase 5: Response Handling (Week 5)

### 5.1 Simple Response Flow
**Goal:** Fast responses for questions

**Tasks:**
- [ ] Configure fast model for simple requests
- [ ] Add project context to prompts
- [ ] Format responses for Discord
- [ ] Handle errors gracefully

### 5.2 Development Response Flow
**Goal:** Progress updates during orchestration

**Tasks:**
- [ ] Send initial "Starting orchestration..." message
- [ ] Stream progress updates (optional)
- [ ] Send completion summary with:
  - Tasks completed
  - Files modified
  - GitHub link
  - Execution time

### 5.3 Error Handling
**Goal:** Clear, actionable error messages

**Tasks:**
- [ ] Replace "503 status code (no body)" with real errors
- [ ] Add debug logging throughout
- [ ] Create error recovery strategies
- [ ] User-friendly error messages in Discord

---

## 📋 Phase 6: Testing & Deployment (Week 6)

### 6.1 Testing
**Integration Tests:**
- [ ] Simple message → Fast response
- [ ] Development request → Full orchestration
- [ ] Channel auto-mapping
- [ ] Multi-project concurrent execution
- [ ] Error scenarios

**Load Tests:**
- [ ] 10 concurrent requests
- [ ] Large project decomposition (20+ tasks)
- [ ] Long-running orchestration

### 6.2 VPS Deployment
**Goal:** Deploy custom OpenClaw build to VPS

**Tasks:**
- [ ] Build production bundle
- [ ] Deploy to VPS (89.167.17.203)
- [ ] Migrate configuration
- [ ] Stop old OpenClaw, start Conductor
- [ ] Monitor for issues

### 6.3 Migration
**Data Migration:**
- [ ] Import existing channel mappings
- [ ] Preserve project workspaces
- [ ] Migrate agent configurations

---

## 🔧 Technical Architecture

### Message Flow (Proposed)

```
Discord Message
    ↓
OpenClaw Gateway
    ↓
[NEW] Triage Layer ────→ Classification: SIMPLE or DEVELOPMENT
    ↓                           ↓
    ├─ SIMPLE ──────────→ Fast Model ──→ Quick Response
    │                     (GPT-4o-mini, Haiku, etc.)
    │
    └─ DEVELOPMENT ─────→ Orchestrator
                              ↓
                         Decomposer (breaks into tasks)
                              ↓
                         Router (assigns models)
                              ↓
                         Worker Pool (parallel execution)
                              ↓
                         Consolidator
                              ↓
                         Response with summary
```

### Key Integration Points

1. **Message Router** (`src/gateway/router.ts` or similar)
   - Insert triage before agent selection
   - Add orchestrator path

2. **Agent Executor** (where agents run)
   - Use for task execution
   - Leverage existing model integrations

3. **Discord Handler** (channel message processor)
   - Extract channel metadata
   - Map to project workspace

4. **Configuration** (`~/.openclaw/openclaw.json`)
   - Add triage settings
   - Add orchestrator settings
   - Add channel mappings

---

## 📁 Project Structure (Proposed)

```
openclaw-conductor/
├── src/
│   ├── triage/              # NEW: Message classification
│   │   ├── index.ts
│   │   ├── classifier.ts
│   │   └── config.ts
│   │
│   ├── orchestrator/        # NEW: Multi-model orchestration
│   │   ├── index.ts
│   │   ├── decomposer.ts
│   │   ├── router.ts
│   │   ├── worker-pool.ts
│   │   └── python/          # Python code from claw-conductor
│   │       ├── orchestrator.py
│   │       ├── decomposer.py
│   │       └── router.py
│   │
│   ├── channels/
│   │   └── discord/
│   │       └── handler.ts   # MODIFIED: Add channel mapping
│   │
│   ├── gateway/
│   │   └── router.ts        # MODIFIED: Add triage layer
│   │
│   └── ... (existing OpenClaw code)
│
├── config/
│   ├── agent-registry.json  # NEW: From claw-conductor
│   └── channel-map.json     # NEW: Discord channel mappings
│
└── docs/
    ├── CONDUCTOR-DEVELOPMENT-PLAN.md  # This file
    ├── ARCHITECTURE.md               # Architecture documentation
    └── MIGRATION.md                  # Migration guide
```

---

## 🎯 Success Criteria

### MVP (Minimum Viable Product)

**Must Have:**
- ✅ Triage working (simple vs development)
- ✅ Simple requests get fast responses
- ✅ Development requests trigger orchestration
- ✅ Channel-to-workspace mapping
- ✅ Basic error handling

**Nice to Have:**
- Progress updates during orchestration
- Streaming responses
- Advanced error recovery

### Full Release

**All MVP features plus:**
- Comprehensive testing
- Production-ready error handling
- Performance optimization
- Documentation
- Migration guide for existing OpenClaw users

---

## 🚀 Quick Start (Once Built)

**Install:**
```bash
npm install -g openclaw-conductor
```

**Configure:**
```bash
openclaw-conductor setup
# Adds triage and orchestrator settings to config
```

**Run:**
```bash
openclaw-conductor gateway
# Start with conductor features enabled
```

**Discord Message:**
```
User: Can you build a todo app?
Conductor: 🔧 Starting orchestration...
          [Decomposes into 5 tasks, routes to models, executes]
          ✅ Todo app completed!
          📦 5 tasks finished in 3m 42s
          🔗 GitHub: github.com/user/todo-app
```

---

## 📚 Resources

**Claw Conductor (Original):**
- Code: `/Users/trevorjohnson/Documents/Projects/hetzner-jf1/claw-conductor/`
- All orchestration logic already built and tested

**OpenClaw (Upstream):**
- GitHub: https://github.com/anthropics/openclaw
- Docs: https://docs.openclaw.ai

**Our Fork:**
- GitHub: https://github.com/johnsonfarmsus/openclaw-conductor
- Local: `/Users/trevorjohnson/Documents/Projects/hetzner-jf1/openclaw-conductor/`

---

## 🤔 Open Questions

1. **Python vs TypeScript for orchestrator?**
   - Lean toward Python initially (reuse existing code)
   - Consider TypeScript rewrite for v2.0

2. **Backward compatibility?**
   - Keep existing OpenClaw behavior as default
   - Conductor features opt-in via config

3. **Configuration approach?**
   - Extend `~/.openclaw/openclaw.json`
   - Or separate `~/.openclaw/conductor.json`?

4. **Release strategy?**
   - Separate npm package: `openclaw-conductor`
   - Or PR back to OpenClaw as experimental feature?

---

## 📝 Next Steps

**Immediate (Today):**
1. ✅ Create this development plan
2. ✅ Clone fork locally
3. ⏳ Set up development environment
4. ⏳ Start codebase exploration

**This Week:**
- Map OpenClaw message routing architecture
- Identify exact integration points
- Create Phase 1 task breakdown
- Start triage integration

**Next Week:**
- Complete triage layer
- Begin orchestrator integration
- First end-to-end test

---

*This plan will evolve as we learn more about OpenClaw's internals. Updates will be tracked here.*
