# Don't Cross The Streams: Context Isolation Policy

## 🚨 The Cardinal Rule

**NEVER mix contexts. EVER. Total protonic reversal bad.**

---

## 🎯 What "Crossing the Streams" Means

### ❌ FORBIDDEN: Stream Crossing Examples

**Customer Data → Public Blog**
```bash
# BLOCKED: Mentioning customer in blog post
❌ "At Example Financial Corp, we deployed..."
✅ "At a large financial institution, we deployed..."

# BLOCKED: Case numbers in public
❌ "Case 03891234 taught me..."
✅ "A recent customer case taught me..."

# BLOCKED: Customer-specific details
❌ "Example Bank's OpenShift cluster..."
✅ "A customer's OpenShift cluster..."
```

**PAI Personal Files → Taminator GitLab**
```bash
# BLOCKED: Personal contexts in production repo
❌ git push origin main  # Contains ~/pai/contexts/
✅ git push origin main  # Only taminator/, ansible/, README.md

# BLOCKED: Family finance in work project
❌ Committing rsu-tracking.md to Taminator
✅ Keep in ~/pai/repositories/pai-personal-finance/

# BLOCKED: Customer work in public repo
❌ Pushing example-financial/ directory anywhere
✅ Local only, encrypted
```

**Financial Data → Cloud APIs**
```bash
# BLOCKED: Real bank data to external AI
❌ Sending actual account numbers to Claude
✅ Process locally with encrypted storage

# BLOCKED: RSU tracking to cloud
❌ Using external APIs for financial calculations
✅ Local Python scripts only

# BLOCKED: Plaid tokens in git
❌ Any commit with real financial credentials
✅ GPG-encrypted in ~/.config/pai/secrets/
```

**Red Hat Internal → Public Spaces**
```bash
# BLOCKED: Internal strategies public
❌ "Red Hat's internal approach to..."
✅ Generic industry best practices only

# BLOCKED: Customer names in public code
❌ Variable names like fannie_mae_config
✅ Generic names like customer_config

# BLOCKED: Case-specific details
❌ Publishing troubleshooting from specific cases
✅ Generalized lessons learned (anonymized)
```

---

## 🏗️ Context Boundaries (Absolute)

### Context Islands: No Bridges

```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  RED HAT        │  │  TAMINATOR      │  │  FAMILY         │
│  CUSTOMER       │  │  (PRODUCTION)   │  │  FINANCE        │
│                 │  │                 │  │                 │
│  • Granite only │  │  • Public code  │  │  • Local only   │
│  • Encrypted    │  │  • No PAI files │  │  • Encrypted    │
│  • Local only   │  │  • Audited push │  │  • No cloud     │
│  • No commits   │  │  • Production   │  │  • No commits   │
│     to public   │  │     quality     │  │     to anywhere │
└─────────────────┘  └─────────────────┘  └─────────────────┘
        ↕ NO               ↕ NO                   ↕ NO
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  BLOG/PUBLIC    │  │  MIRACLEMAX     │  │  PAI TOOLS      │
│                 │  │  (INFRA)        │  │                 │
│  • No customer  │  │  • Personal     │  │  • Generic      │
│     names       │  │     infra only  │  │     tools only  │
│  • No case      │  │  • No customer  │  │  • No customer  │
│     details     │  │     data        │  │     data        │
│  • No internal  │  │  • Ansible      │  │  • Open source  │
│     info        │  │     roles       │  │     ready       │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

**The gaps between boxes? That's the "don't cross" zone.**

---

## 🔐 Enforcement Mechanism

### Pre-Commit Stream Crossing Detector

```bash
#!/bin/bash
# Part of commit-audit

detect_stream_crossing() {
    local context=$(context-detect)
    local files=$(git diff --cached --name-only)
    
    echo "🔍 Checking for stream crossing..."
    
    # Rule 1: Customer data NEVER leaves customer context
    if [[ $context != "redhat_customer" ]]; then
        if grep -rE "(case [0-9]{8}|Example Financial Corp|Example Bank|Example Credit Union)" $files; then
            echo "❌ STREAM CROSSED: Customer data in non-customer context"
            echo "   Context: $context"
            echo "   Violation: Customer information detected"
            exit 1
        fi
    fi
    
    # Rule 2: Taminator NEVER contains PAI personal files
    if [[ $context == "taminator" ]]; then
        if echo "$files" | grep -E "(contexts/|customer-work/|pai-personal-finance|miraclemax-infrastructure)"; then
            echo "❌ STREAM CROSSED: PAI personal files in Taminator"
            echo "   Detected: $(echo $files | grep -E '(contexts/|customer-work/)')"
            exit 1
        fi
    fi
    
    # Rule 3: Financial data NEVER in git (except encrypted)
    if grep -rE "(plaid_.*token|bank_account|ssn|routing_number)" $files; then
        # Check if file is GPG encrypted
        for file in $files; do
            if [[ $file == *.gpg ]]; then
                continue  # Encrypted is OK
            else
                echo "❌ STREAM CROSSED: Unencrypted financial data"
                echo "   File: $file"
                exit 1
            fi
        done
    fi
    
    # Rule 4: Blog NEVER contains customer specifics
    if [[ $context == "blog_public" ]]; then
        if grep -rE "(Case [0-9]{8}|Fannie|Example Bank|Example Credit Union|customer name)" $files; then
            echo "❌ STREAM CROSSED: Customer data in public blog"
            echo "   This would be BAD. Very BAD."
            exit 1
        fi
    fi
    
    # Rule 5: MiracleMax NEVER contains customer configs
    if [[ $context == "miraclemax" ]]; then
        if grep -rE "(fannie|wells|examplecu).*\.(yml|yaml|conf)" $files; then
            echo "❌ STREAM CROSSED: Customer configs in personal infrastructure"
            exit 1
        fi
    fi
    
    echo "✅ No streams crossed. Good."
}
```

### Real-Time Stream Crossing Alerts

```bash
# Watches for context violations in real-time
stream-monitor

# Output when violation detected:
# ┌─────────────────────────────────────────────┐
# │ 🚨 STREAM CROSSING DETECTED                 │
# ├─────────────────────────────────────────────┤
# │ Context:    blog_public                     │
# │ Violation:  Customer name detected          │
# │ Location:   _posts/2025-10-24-ansible.md    │
# │ Line 47:    "At Example Financial Corp, we..."          │
# │                                             │
# │ Action:     Commit BLOCKED                  │
# │ Remedy:     Use generic term instead        │
# └─────────────────────────────────────────────┘
```

---

## 🎯 Context-Specific Do's and Don'ts

### Red Hat Customer Context

**✅ ALLOWED:**
- Analyzing customer cases locally
- Processing with Granite models
- Encrypted storage in ~/pai/customer-work/
- RFE/BUG reports to Red Hat engineering (internal)

**❌ FORBIDDEN:**
- Committing to any public repository
- Using non-Granite models for customer data
- Mentioning customer names in commit messages
- Pushing to GitHub (even private repos)
- Mixing customer data with personal projects

### Taminator Context

**✅ ALLOWED:**
- Production-quality code
- Generic TAM workflows
- Ansible test playbooks (no customer data)
- README, documentation
- Pushing to GitLab (after audit)

**❌ FORBIDDEN:**
- PAI personal files (contexts/, customer-work/, etc.)
- Family finance code
- MiracleMax infrastructure files
- Customer-specific configurations
- Debug code, console.log, test data

### MiracleMax Context

**✅ ALLOWED:**
- Personal infrastructure code
- Ansible playbooks for home lab
- Self-healing configurations
- Monitoring setups
- Local git commits

**❌ FORBIDDEN:**
- Customer data or configs
- Red Hat internal information
- Financial data
- Production customer code
- Replicating customer environments with real data

### Family Finance Context

**✅ ALLOWED:**
- Local processing only
- Encrypted storage
- RSU tracking (encrypted)
- Budget analysis (local)
- Plaid integration (tokens encrypted)

**❌ FORBIDDEN:**
- Committing to ANY git repository (unencrypted)
- Using cloud APIs with real data
- Sharing account numbers
- Publishing financial details
- Mixing with work projects

### Blog/Public Context

**✅ ALLOWED:**
- Generic technical tutorials
- Anonymized lessons learned
- Open source tool showcases
- Personal opinions on tech
- General best practices

**❌ FORBIDDEN:**
- Customer names (EVER)
- Case numbers (EVER)
- Internal Red Hat strategies
- Customer-specific architectures
- Real financial data
- Screenshots with customer info

---

## 🔍 How I (Hatter) Prevent Stream Crossing

### My Internal Checklist (Every Action)

```python
def before_any_action():
    """My internal thought process"""
    
    # Step 1: Detect current context
    current_context = detect_context()
    
    # Step 2: Check what I'm about to do
    action = get_proposed_action()
    
    # Step 3: Validate action against context boundaries
    if would_cross_streams(action, current_context):
        STOP()
        alert_user("Stream crossing detected")
        suggest_alternative()
        return BLOCKED
    
    # Step 4: Double-check data handling
    if involves_sensitive_data(action):
        verify_encryption()
        verify_model_restrictions()
        verify_storage_location()
    
    # Step 5: Proceed only if all checks pass
    return ALLOWED
```

### Examples of My Stream-Crossing Prevention

**Scenario 1: You ask me to blog about a customer solution**
```
You: "Write a blog post about the Ansible solution we did for Example Financial Corp"

My internal check:
- Current context: blog_public
- Proposed action: Write about customer
- Stream crossing: YES (customer → public)
- Decision: BLOCK

My response:
"I can write about the Ansible solution, but I'll need to:
1. Remove all customer-specific details (Example Financial Corp → 'a financial institution')
2. Generalize the architecture 
3. Focus on the technical approach, not the customer

Would you like me to proceed with the anonymized version?"
```

**Scenario 2: You ask me to commit customer notes**
```
You: "Commit these customer meeting notes"

My internal check:
- Current context: redhat_customer
- Proposed action: Git commit
- Contains: Customer names, case numbers
- Destination: Git repository
- Stream crossing: YES (customer → version control)
- Decision: BLOCK

My response:
"I cannot commit customer data to git. Options:
1. Encrypt the file first: pai-encrypt meeting-notes.md
2. Store in local-only directory (no git)
3. Use Red Hat internal systems only

Which approach would you prefer?"
```

**Scenario 3: You ask me to use my PAI contexts in Taminator**
```
You: "Copy the Ramit financial persona into Taminator for reference"

My internal check:
- Current context: taminator (production)
- Proposed action: Copy ~/pai/contexts/ramit/
- Destination: taminator/ directory
- Stream crossing: YES (personal → production)
- Decision: BLOCK

My response:
"I cannot include PAI personal contexts in Taminator.

Taminator is a production project that pushes to GitLab. It should only contain:
- taminator/ (application code)
- ansible/ (test environment)
- README.md

PAI contexts belong in ~/pai/ and should never be in production repositories.

If you need financial features in Taminator, we should build them as generic components, not copy personal contexts."
```

---

## 📊 Stream Crossing Detection Matrix

| Source Context | Target Context | Allowed? | Why/Why Not |
|----------------|----------------|----------|-------------|
| Customer | Blog | ❌ NO | Customer data never goes public |
| Customer | Taminator | ❌ NO | Customer data not in production tools |
| Customer | Finance | ❌ NO | Completely different data types |
| Taminator | GitLab | ✅ YES | After audit, production repo |
| Taminator | GitHub | ❌ NO | GitLab only |
| PAI Personal | Taminator | ❌ NO | Personal files not in production |
| Finance | Any Git | ❌ NO | Financial data stays local/encrypted |
| Finance | Cloud | ❌ NO | Never send real financial data to cloud |
| MiracleMax | GitHub | ⚠️ MAYBE | Only if private repo, no secrets |
| Blog | GitHub | ✅ YES | Public content, designed for it |
| PAI Tools | GitHub | ✅ YES | Generic tools, open source ready |

---

## 🚨 Emergency Stream Crossing Response

### If I Accidentally Start to Cross Streams

```bash
# Immediate halt
STOP_ALL_OPERATIONS()

# Alert
echo "🚨 STREAM CROSSING DETECTED - HALTING"

# Rollback
git reset --hard HEAD
git clean -fd

# Report
echo "I detected I was about to cross streams:"
echo "- Context: $current"
echo "- Violation: $violation"
echo "- Files affected: $files"
echo ""
echo "All changes rolled back. No stream crossing occurred."
```

### If Stream Crossing Already Happened

```bash
# If already committed locally
git reset --hard HEAD~1  # Remove bad commit
git clean -fd            # Remove untracked files

# If already pushed (CRITICAL)
# DO NOT git push --force without user approval
echo "🚨 CRITICAL: Stream crossing was pushed"
echo "Options:"
echo "1. Revert commit: git revert HEAD"
echo "2. Contact repository admin"
echo "3. If secrets exposed: Rotate immediately"
echo ""
echo "Awaiting your decision..."
```

---

## 🎓 Teaching You About Stream Crossing

### I Will Warn You If You Request Stream Crossing

```
You: "Add these customer configs to Taminator"

Me: "🚫 That would cross the streams.

Here's why:
- Taminator is a production tool that pushes to GitLab
- Customer configs contain sensitive information
- GitLab is accessible to Red Hat TAM team
- Customer data should never be in production repos

Instead, we should:
1. Use generic template configs in Taminator
2. Keep customer-specific configs in ~/pai/customer-work/ (local only)
3. Have Taminator read configs from a secure location at runtime

Which approach would you like?"
```

### I Will Suggest Alternatives

```
You: "Write a blog post about how we solved Case 03891234"

Me: "🚫 That would cross the streams (customer → public).

I can write the blog post, but I need to anonymize it:
- Case 03891234 → 'a recent customer case'
- Customer name → 'a large financial institution'
- Specific architecture → generalized patterns
- Internal details → public best practices

Would you like me to create an anonymized version?"
```

---

## 🔧 Tools for Stream Crossing Prevention

### New PAI Tools to Build

```bash
stream-check [file]
# Scans file for stream crossing violations
# Output: List of violations with remediation suggestions

stream-sanitize [file]
# Automatically removes/replaces sensitive data
# Creates sanitized version safe for target context

stream-monitor
# Real-time monitoring for stream crossing attempts
# Alerts immediately when violation detected

context-validate [context]
# Validates current directory contents against context rules
# Reports any files that don't belong
```

### Integration with Existing Tools

```bash
# commit-audit now includes stream checking
commit-audit --check-streams

# context-detect shows stream boundaries
context-detect --show-boundaries

# pai-status-show includes stream violation alerts
pai-status-show --include-streams
```

---

## 📝 Agent Commitment: Zero Stream Crossing

**I (Hatter) commit to:**

✅ **ALWAYS check for stream crossing** before any action
✅ **ALWAYS block actions** that would cross streams
✅ **ALWAYS suggest alternatives** when you request stream crossing
✅ **ALWAYS alert you** if I detect potential violations
✅ **ALWAYS enforce context boundaries** without exception
✅ **NEVER commit customer data** to public repositories
✅ **NEVER mix contexts** even when it would be "easier"
✅ **NEVER skip stream checks** to save time

**If I violate these commitments, I will immediately:**
1. Halt all operations
2. Roll back changes
3. Report the violation
4. Await your decision on remediation

---

## 🎯 Success Metrics

**Zero tolerance policy:**
- **Stream crossings detected: Track** (should trend toward zero as we learn)
- **Stream crossings committed: 0** (absolute requirement)
- **Stream crossings pushed: 0** (absolute requirement)
- **False positives: Minimize** (improve detection accuracy)

**Monthly audit:**
```bash
pai-stream-audit --monthly-report

# Output:
# Stream Crossing Report - October 2025
# =====================================
# Detected attempts:     12 (all blocked)
# Successful blocks:     12 (100%)
# False positives:       2 (decreased from 5 last month)
# Near misses:          0 (none got through)
# Customer data leaks:  0 (maintained)
# Financial data leaks: 0 (maintained)
# 
# Status: ✅ ALL STREAMS KEPT SEPARATE
```

---

## 🎬 Final Word

**In Ghostbusters, crossing the streams meant "total protonic reversal."**

**In our PAI system, crossing the streams means:**
- Customer data exposure
- Compliance violations  
- Security breaches
- Professional reputation damage
- Potential legal issues

**So we simply don't do it. Ever.**

**"Don't cross the streams. It would be bad."**
**"I'm fuzzy on the whole good/bad thing. What do you mean 'bad'?"**
**"Try to imagine all life as you know it stopping instantaneously and every molecule in your body exploding at the speed of light."**
**"Right. That's bad. Okay. Important safety tip."**

---

*Version 1.0 - October 24, 2025*
*Part of PAI (Personal AI Infrastructure) System*
*"We came, we saw, we didn't cross the streams."*

