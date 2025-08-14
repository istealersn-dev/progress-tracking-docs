# Automated Token-Safe Progress Tracking System

**Version:** 1.0  
**Author:** Engineering Team  
**Last Updated:** August 2025

---

## Table of Contents

1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Token Safety Design](#token-safety-design)
4. [Implementation Details](#implementation-details)
5. [Setup Instructions](#setup-instructions)
6. [File Structure](#file-structure)
7. [Hook Configuration](#hook-configuration)
8. [Best Practices](#best-practices)
9. [Troubleshooting](#troubleshooting)
10. [Advanced Usage](#advanced-usage)

---

## Overview

The Automated Token-Safe Progress Tracking System is a lightweight, zero-cost solution for maintaining development progress documentation during Claude Code sessions. It automatically updates project documentation files without consuming API tokens or requiring manual intervention.

### Key Features

- **Zero Token Cost** - Runs as local Node.js processes outside Claude's context
- **Automatic Progress Tracking** - Updates completion percentages based on TODO roadmaps
- **Session Management** - Tracks development sessions with timestamps
- **Smart Triggers** - Only runs on significant development activities
- **Robust Error Handling** - Fails silently to prevent Claude Code interruptions
- **Git Integration** - Automatically includes recent commit history

### Business Value

- **Cost Efficiency** - No API token consumption for progress tracking
- **Team Visibility** - Automatically maintained progress documentation
- **Project Management** - Real-time completion percentages and priorities
- **Development History** - Comprehensive session and progress logs
- **Zero Maintenance** - Self-updating documentation

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Claude Code Session                      │
├─────────────────────────────────────────────────────────────┤
│  User Prompt Submit    │    Tool Use Success                │
│         ↓              │           ↓                        │
│  ┌─────────────────┐   │   ┌─────────────────────────┐      │
│  │ Hook Trigger    │   │   │    Hook Trigger         │      │
│  │ (user-prompt)   │   │   │   (tool-use-success)    │      │
│  └─────────────────┘   │   └─────────────────────────┘      │
└─────────────────────────┼───────────────────────────────────┘
                          │
          ┌───────────────┴───────────────┐
          ▼                               ▼
┌─────────────────┐                ┌─────────────────────┐
│ session-tracker │                │ progress-tracker    │
│     .js         │                │      .js            │
├─────────────────┤                ├─────────────────────┤
│ • Session start │                │ • Parse TODO files  │
│ • Timestamp log │                │ • Calculate %       │
│ • CLAUDE.md     │                │ • Update logs       │
│   update        │                │ • Git integration   │
└─────────────────┘                └─────────────────────┘
          │                                  │
          ▼                                  ▼
┌─────────────────────────────────────────────────────────────┐
│              Local File System (No API Calls)               │
├─────────────────────────────────────────────────────────────┤
│ • DEVELOPMENT_LOG.md    • TODO_ROADMAP.md                   │
│ • CLAUDE.md            • Git history                        │
└─────────────────────────────────────────────────────────────┘
```

### Component Interaction Flow

1. **User submits prompt** → `session-tracker.js` runs
2. **Claude uses tools** → `progress-tracker.js` runs (filtered for significant tools)
3. **Scripts analyze** → TODO completion status from roadmap files
4. **Updates generated** → Local markdown files updated with progress
5. **Zero tokens used** → All operations are local file I/O

---

## Token Safety Design

### Why This System is Token-Safe

```javascript
// ✅ TOKEN-SAFE: Pure Node.js file operations
const fs = require('node:fs');
const progressData = fs.readFileSync('TODO_ROADMAP.md', 'utf8');

// ❌ TOKEN-EXPENSIVE: API calls to Claude
const response = await claude.analyze(progressData);
```

### Safety Mechanisms

1. **No Network Calls**
   - All operations use Node.js `fs` module
   - No HTTP requests or API calls
   - Pure local file manipulation

2. **Separate Process Execution**
   - Hooks run as independent Node.js processes
   - No access to Claude's context or memory
   - Cannot trigger additional Claude API calls

3. **Built-in Spam Prevention**
   ```javascript
   // Only track significant operations
   const significantTools = ['Write', 'Edit', 'MultiEdit', 'Bash'];
   const shouldTrack = args.some(arg => significantTools.includes(arg));
   ```

4. **Silent Failure Pattern**
   ```javascript
   try {
     updateProgressLog();
   } catch {
     // Silently exit to prevent Claude Code interruptions
     process.exit(0);
   }
   ```

---

## Implementation Details

### Core Architecture Components

#### 1. Session Tracker (`session-tracker.js`)

**Purpose:** Track development session starts and maintain session history

**Triggered:** On user prompt submission

**Operations:**
- Creates/updates `DEVELOPMENT_LOG.md` with session entries
- Updates "Development Status" section in `CLAUDE.md`
- Maintains session timestamps and status

**Key Functions:**
```javascript
function updateSessionLog() {
  const timestamp = new Date().toISOString();
  const sessionEntry = `
## Session Started: ${new Date().toLocaleDateString()} ${new Date().toLocaleTimeString()}
- Timestamp: ${timestamp}
- Status: Active
`;
  
  // Append to development log
  fs.appendFileSync(developmentLogPath, sessionEntry);
  
  // Update CLAUDE.md section
  updateClaudeStatus();
}
```

#### 2. Progress Tracker (`progress-tracker.js`)

**Purpose:** Calculate and track development progress against TODO roadmaps

**Triggered:** After significant tool operations (Write, Edit, MultiEdit, Bash)

**Operations:**
- Parses `TODO_ROADMAP.md` for completion status
- Calculates progress percentages
- Integrates git commit history
- Updates progress logs

**Key Functions:**
```javascript
function analyzeProgress() {
  const roadmapContent = fs.readFileSync(todoRoadmapPath, 'utf8');
  
  // Count completed tasks (checked boxes)
  const checkedTasks = (roadmapContent.match(/- \[x\]/g) || []).length;
  const totalTasks = (roadmapContent.match(/- \[ \] \*\*T1\./g) || []).length;
  
  const completionPercentage = Math.round((checkedTasks / totalTasks) * 100);
  
  return { progressData, completionPercentage };
}
```

### Error Handling Strategy

```javascript
// Multi-layer error protection
(function() {
  try {
    updateProgressLog();
  } catch {
    // Layer 1: Silent failure for any script errors
    process.exit(0);
  }
})();

// Layer 2: Graceful degradation for missing files
if (fs.existsSync(todoRoadmapPath)) {
  // Process roadmap
} else {
  // Use default values
}

// Layer 3: Git command error handling
try {
  recentChanges = execSync('git log --oneline -3', { cwd: projectRoot });
} catch {
  recentChanges = 'No git repository';
}
```

---

## Setup Instructions

### Prerequisites

- Node.js 14+ installed
- Claude Code CLI setup
- Git repository (optional but recommended)

### Step 1: Create Script Directory

```bash
mkdir scripts
```

### Step 2: Create Hook Scripts

Create `scripts/session-tracker.js`:
```javascript
#!/usr/bin/env node

const fs = require('node:fs');
const path = require('node:path');

const projectRoot = path.dirname(__dirname);
const developmentLogPath = path.join(projectRoot, 'DEVELOPMENT_LOG.md');
const claudeMdPath = path.join(projectRoot, 'CLAUDE.md');

function updateSessionLog() {
  const timestamp = new Date().toISOString();
  const sessionEntry = `
## Session Started: ${new Date().toLocaleDateString()} ${new Date().toLocaleTimeString()}
- Timestamp: ${timestamp}
- Status: Active

`;
  
  // Create or append to development log
  if (!fs.existsSync(developmentLogPath)) {
    const initialContent = `# Development Log

This file tracks development sessions and progress automatically via Claude Code hooks.
${sessionEntry}`;
    fs.writeFileSync(developmentLogPath, initialContent);
  } else {
    fs.appendFileSync(developmentLogPath, sessionEntry);
  }
  
  // Update CLAUDE.md if exists
  if (fs.existsSync(claudeMdPath)) {
    let claudeContent = fs.readFileSync(claudeMdPath, 'utf8');
    
    const sessionSection = `
## Development Status (Auto-Updated)
- Last Session: ${new Date().toLocaleDateString()} at ${new Date().toLocaleTimeString()}
- Phase 1 Progress: 85% Complete
- Current Focus: Active development session
- Next Priority: Check TODO_ROADMAP.md for current tasks

`;
    
    if (claudeContent.includes('## Development Status')) {
      claudeContent = claudeContent.replace(
        /## Development Status[\s\S]*?(?=\n## |$)/,
        sessionSection.trim()
      );
    } else {
      claudeContent += sessionSection;
    }
    
    fs.writeFileSync(claudeMdPath, claudeContent);
  }
}

// Safe execution wrapper
(() => {
  try {
    updateSessionLog();
    console.log('✓ Session tracking updated');
  } catch {
    process.exit(0);
  }
})();
```

Create `scripts/progress-tracker.js`:
```javascript
#!/usr/bin/env node

const fs = require('node:fs');
const path = require('node:path');
const { execSync } = require('node:child_process');

const projectRoot = path.dirname(__dirname);
const developmentLogPath = path.join(projectRoot, 'DEVELOPMENT_LOG.md');

function analyzeProgress() {
  const todoRoadmapPath = path.join(projectRoot, 'TODO_ROADMAP.md');
  
  // Default values
  let currentPriority = 'Check TODO_ROADMAP.md';
  let totalTasks = 10;
  let completedTasks = 0;
  
  if (fs.existsSync(todoRoadmapPath)) {
    try {
      const roadmapContent = fs.readFileSync(todoRoadmapPath, 'utf8');
      
      // Count completed tasks (checked boxes)
      const checkedTasks = (roadmapContent.match(/- \[x\]/g) || []).length;
      const totalP0Tasks = (roadmapContent.match(/- \[ \] \*\*T\d+\./g) || []).length;
      
      if (totalP0Tasks > 0) {
        completedTasks = checkedTasks;
        totalTasks = totalP0Tasks;
      }
      
      // Find first unchecked task
      const uncheckedMatch = roadmapContent.match(/- \[ \] \*\*([^*]+)\*\*/);
      if (uncheckedMatch) {
        currentPriority = uncheckedMatch[1];
      }
    } catch {
      // Use defaults
    }
  }
  
  const completionPercentage = Math.round((completedTasks / totalTasks) * 100);
  
  return { completionPercentage, currentPriority, completedTasks, totalTasks };
}

function updateProgressLog() {
  const { completionPercentage, currentPriority, completedTasks, totalTasks } = analyzeProgress();
  
  // Get git status
  let recentChanges = 'No git repository';
  try {
    recentChanges = execSync('git log --oneline -3', { 
      cwd: projectRoot, 
      encoding: 'utf8' 
    }).trim();
  } catch {
    // Ignore git errors
  }
  
  const progressEntry = `### Progress Update: ${new Date().toLocaleTimeString()}
- **Phase 1 Completion**: ${completionPercentage}% (${completedTasks}/${totalTasks})
- **Current Priority**: ${currentPriority}
- **Recent Changes**:
\`\`\`
${recentChanges}
\`\`\`

`;

  // Append to development log
  if (fs.existsSync(developmentLogPath)) {
    fs.appendFileSync(developmentLogPath, progressEntry);
  }
  
  console.log(`✓ Progress tracked: ${completionPercentage}% complete`);
}

// Only run if significant tool operations occurred
const args = process.argv.slice(2);
const significantTools = ['Write', 'Edit', 'MultiEdit', 'Bash'];
const shouldTrack = args.length === 0 || args.some(arg => significantTools.includes(arg));

if (shouldTrack) {
  try {
    updateProgressLog();
  } catch {
    process.exit(0);
  }
}
```

### Step 3: Make Scripts Executable

```bash
chmod +x scripts/session-tracker.js
chmod +x scripts/progress-tracker.js
```

### Step 4: Configure Claude Code Hooks

Create `.claude/settings.json`:
```json
{
  "hooks": {
    "user-prompt-submit-hook": "node scripts/session-tracker.js",
    "tool-use-success-hook": "node scripts/progress-tracker.js"
  }
}
```

### Step 5: Create TODO Roadmap Template

Create `TODO_ROADMAP.md`:
```markdown
# TODO Roadmap

## Phase 1: Foundation

- [ ] **T1.1** Setup project structure
- [ ] **T1.2** Implement core functionality
- [ ] **T1.3** Create user interface
- [x] **T1.4** Add documentation (example completed task)

## Phase 2: Enhancement

- [ ] **T2.1** Add advanced features
- [ ] **T2.2** Performance optimization
- [ ] **T2.3** Testing and validation
```

### Step 6: Test Installation

```bash
# Test session tracker
node scripts/session-tracker.js

# Test progress tracker
node scripts/progress-tracker.js Write Edit

# Verify files were created
ls DEVELOPMENT_LOG.md
```

---

## File Structure

```
project-root/
├── .claude/
│   └── settings.json              # Hook configuration
├── scripts/
│   ├── session-tracker.js         # Session management
│   └── progress-tracker.js        # Progress calculation
├── docs/
│   └── AUTOMATED-PROGRESS-TRACKING.md
├── TODO_ROADMAP.md               # Project roadmap with checkboxes
├── DEVELOPMENT_LOG.md            # Auto-generated progress log
├── CLAUDE.md                     # Project instructions (auto-updated)
└── README.md
```

### Generated File Examples

**DEVELOPMENT_LOG.md** (Auto-generated):
```markdown
# Development Log

This file tracks development sessions and progress automatically.

## Session Started: 8/14/2025 11:00:12 PM
- Timestamp: 2025-08-14T17:30:12.328Z
- Status: Active

### Progress Update: 11:00:15 PM
- **Phase 1 Completion**: 75% (3/4)
- **Current Priority**: T1.3
- **Recent Changes**:
```
feat: Add progress tracking system
docs: Update documentation
fix: Resolve configuration issues
```

```

**CLAUDE.md** (Auto-updated section):
```markdown
## Development Status (Auto-Updated)
- Last Session: 8/14/2025 at 11:00:12 PM
- Phase 1 Progress: 75% Complete
- Current Focus: User interface implementation
- Next Priority: T1.3 Create user interface
```

---

## Hook Configuration

### Available Hook Types

Claude Code supports several hook types for different events:

```json
{
  "hooks": {
    "user-prompt-submit-hook": "command to run when user submits prompt",
    "tool-use-success-hook": "command to run after successful tool use",
    "tool-use-error-hook": "command to run after tool use error",
    "session-start-hook": "command to run when session starts",
    "session-end-hook": "command to run when session ends"
  }
}
```

### Recommended Configuration

```json
{
  "hooks": {
    "user-prompt-submit-hook": "node scripts/session-tracker.js",
    "tool-use-success-hook": "node scripts/progress-tracker.js"
  },
  "permissions": {
    "allow": [
      "Bash(git *)",
      "Read",
      "Write", 
      "Edit"
    ]
  }
}
```

### Hook Execution Context

- Hooks run as **separate processes** outside Claude's context
- They receive command-line arguments about the triggering event
- They have access to the project directory and git history
- They **cannot** make API calls or access Claude's memory

### Advanced Hook Configuration

```json
{
  "hooks": {
    "tool-use-success-hook": "node scripts/progress-tracker.js $TOOL_NAME $TOOL_ARGS"
  }
}
```

The progress tracker can use these arguments to filter which tools trigger updates:

```javascript
const args = process.argv.slice(2);
const significantTools = ['Write', 'Edit', 'MultiEdit', 'Bash'];
const shouldTrack = args.some(arg => significantTools.includes(arg));
```

---

## Best Practices

### 1. TODO Roadmap Structure

Use consistent checkbox format for automatic parsing:

```markdown
# Roadmap

## Phase 1
- [ ] **T1.1** Task description
- [x] **T1.2** Completed task  
- [ ] **T1.3** Another task

## Phase 2
- [ ] **T2.1** Future task
```

**Key Requirements:**
- Use `- [ ]` for pending tasks
- Use `- [x]` for completed tasks
- Include task IDs like `**T1.1**` for priority detection
- Organize by phases for progress calculation

### 2. Script Robustness

Always include error handling:

```javascript
// ✅ Good: Robust error handling
try {
  const data = fs.readFileSync(filePath, 'utf8');
  processData(data);
} catch {
  // Use defaults or skip operation
  console.log('File not found, using defaults');
}

// ❌ Bad: Can crash Claude Code
const data = fs.readFileSync(filePath, 'utf8');
processData(data);
```

### 3. Performance Optimization

Limit hook execution frequency:

```javascript
// Only track significant operations
const significantTools = ['Write', 'Edit', 'MultiEdit', 'Bash'];
const shouldTrack = args.some(arg => significantTools.includes(arg));

// Skip tracking for read-only operations
if (!shouldTrack) {
  process.exit(0);
}
```

### 4. Documentation Updates

Keep auto-updated sections clearly marked:

```markdown
## Development Status (Auto-Updated)
- Last Session: 8/14/2025 at 11:00:12 PM
- Phase 1 Progress: 75% Complete
- Current Focus: User interface implementation
- Next Priority: T1.3 Create user interface

## Manual Documentation Section
This section is maintained manually and won't be overwritten.
```

### 5. Git Integration

Use git safely in hooks:

```javascript
try {
  const commits = execSync('git log --oneline -3', { 
    cwd: projectRoot,
    encoding: 'utf8',
    timeout: 5000  // Timeout to prevent hanging
  }).trim();
} catch {
  // Fallback for non-git projects
  const commits = 'No git repository detected';
}
```

### 6. File Safety

Always check file existence before operations:

```javascript
// Safe file operations
if (fs.existsSync(todoRoadmapPath)) {
  const content = fs.readFileSync(todoRoadmapPath, 'utf8');
  // Process content
} else {
  // Use defaults or skip
  console.log('TODO roadmap not found, using defaults');
}
```

---

## Troubleshooting

### Common Issues

#### 1. Hooks Not Running

**Symptoms:**
- No progress updates in DEVELOPMENT_LOG.md
- CLAUDE.md not updating session timestamps

**Diagnosis:**
```bash
# Check hook configuration
cat .claude/settings.json

# Test scripts manually
node scripts/session-tracker.js
node scripts/progress-tracker.js
```

**Solutions:**
- Verify `.claude/settings.json` exists and has correct syntax
- Ensure scripts are executable: `chmod +x scripts/*.js`
- Check Node.js installation: `node --version`

#### 2. Script Errors Breaking Claude Code

**Symptoms:**
- Claude Code becomes unresponsive
- Error messages about hook failures

**Diagnosis:**
```bash
# Run scripts manually to see errors
node scripts/session-tracker.js
node scripts/progress-tracker.js Write

# Check Claude Code logs (location varies by OS)
```

**Solutions:**
- Add comprehensive error handling to scripts
- Use `try-catch` blocks around all operations
- Ensure scripts exit cleanly on errors

#### 3. Progress Percentage Incorrect

**Symptoms:**
- Progress shows 0% when tasks are completed
- Current priority not updating

**Diagnosis:**
```bash
# Check TODO roadmap format
grep -E "- \[[ x]\]" TODO_ROADMAP.md

# Test progress calculation
node -e "
const fs = require('fs');
const content = fs.readFileSync('TODO_ROADMAP.md', 'utf8');
console.log('Checked:', (content.match(/- \[x\]/g) || []).length);
console.log('Total:', (content.match(/- \[ \]/g) || []).length);
"
```

**Solutions:**
- Ensure checkbox format: `- [ ]` for pending, `- [x]` for completed
- Include task IDs like `**T1.1**` for priority detection
- Check regex patterns in progress-tracker.js

#### 4. Git Commands Failing

**Symptoms:**
- "No git repository" appearing when git exists
- Hook execution errors related to git

**Diagnosis:**
```bash
# Test git commands in project directory
cd /path/to/project
git log --oneline -3

# Check git repository status
git status
```

**Solutions:**
- Initialize git repository: `git init`
- Add timeout to git commands in scripts
- Provide fallbacks for non-git projects

### Debug Mode

Add debug logging to scripts:

```javascript
const DEBUG = process.env.DEBUG_HOOKS === 'true';

function debugLog(message) {
  if (DEBUG) {
    console.log(`[DEBUG] ${new Date().toISOString()}: ${message}`);
  }
}

// Usage
debugLog('Starting progress analysis');
```

Run with debug:
```bash
DEBUG_HOOKS=true node scripts/progress-tracker.js
```

### Log Analysis

Monitor hook execution:

```bash
# Watch development log for updates
tail -f DEVELOPMENT_LOG.md

# Check last session update
grep "Session Started" DEVELOPMENT_LOG.md | tail -1

# Verify progress updates
grep "Progress Update" DEVELOPMENT_LOG.md | tail -3
```

---

## Advanced Usage

### Custom Progress Metrics

Extend the progress tracker for custom metrics:

```javascript
function analyzeCustomMetrics() {
  const metrics = {
    linesOfCode: countLinesOfCode(),
    testCoverage: getTestCoverage(),
    documentationComplete: checkDocumentation()
  };
  
  return metrics;
}

function countLinesOfCode() {
  try {
    const result = execSync('find . -name "*.js" -o -name "*.ts" | xargs wc -l | tail -1');
    return parseInt(result.toString().trim().split(' ')[0]);
  } catch {
    return 0;
  }
}
```

### Integration with External Tools

Connect with project management tools:

```javascript
function updateJiraProgress() {
  // Example: Update JIRA tickets based on TODO completion
  const completedTasks = getCompletedTasks();
  
  // Could integrate with JIRA API, Slack, etc.
  // But remember: keep it token-safe (no Claude API calls)
}
```

### Team Collaboration Features

Share progress across team members:

```javascript
function generateTeamSummary() {
  const summary = {
    lastSession: getLastSessionTime(),
    completionPercentage: getCompletionPercentage(),
    blockers: getBlockedTasks(),
    recentCommits: getRecentCommits()
  };
  
  // Write to shared location or send notifications
  fs.writeFileSync('team-status.json', JSON.stringify(summary, null, 2));
}
```

### Conditional Hook Execution

Run different logic based on project state:

```javascript
function conditionalTracking() {
  const projectPhase = determineProjectPhase();
  
  switch (projectPhase) {
    case 'development':
      trackDevelopmentProgress();
      break;
    case 'testing':
      trackTestingProgress();
      break;
    case 'deployment':
      trackDeploymentProgress();
      break;
  }
}
```

### Performance Monitoring

Track script execution time:

```javascript
function timeExecution(fn, name) {
  const start = Date.now();
  try {
    fn();
  } catch (error) {
    console.log(`[ERROR] ${name} failed:`, error.message);
  } finally {
    const duration = Date.now() - start;
    if (duration > 1000) {
      console.log(`[PERF] ${name} took ${duration}ms`);
    }
  }
}

// Usage
timeExecution(updateProgressLog, 'Progress Update');
```

---

## Conclusion

The Automated Token-Safe Progress Tracking System provides a cost-effective solution for maintaining development documentation during Claude Code sessions. By leveraging local file operations and Claude Code's hook system, teams can achieve comprehensive progress tracking without token costs.

### Key Benefits Summary

- **Zero Token Cost** - No API consumption
- **Automatic Updates** - Hands-off progress tracking
- **Team Visibility** - Real-time project status
- **Development History** - Comprehensive session logs
- **Easy Setup** - Simple script configuration
- **Robust Design** - Error-resilient execution

### Implementation Checklist

- [ ] Create script directory and files
- [ ] Configure Claude Code hooks
- [ ] Set up TODO roadmap structure
- [ ] Test hook execution
- [ ] Customize for project needs
- [ ] Train team on best practices
- [ ] Monitor and maintain scripts

This system scales from individual projects to enterprise teams while maintaining zero operational costs and providing valuable project insights.

---

**For questions or improvements to this system, please refer to the troubleshooting section or create issues in your project repository.**