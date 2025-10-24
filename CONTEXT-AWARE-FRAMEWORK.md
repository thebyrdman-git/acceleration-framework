# Context-Aware Framework (MANDATORY)

## Mission Statement
**Every action, every decision, every commit is context-aware. No exceptions.**

---

## 🧭 What is Context?

Context = **WHERE + WHAT + WHY + WHO**

- **WHERE**: Which repository/directory am I in?
- **WHAT**: What type of work is this? (Production, Infrastructure, Finance, Customer)
- **WHY**: What's the purpose? (Red Hat work, Personal project, Public tool)
- **WHO**: Who is the audience? (TAMs, Engineers, Public, Family)

---

## 🏗️ Context Detection System

### Automatic Context Detection

```yaml
# Context hierarchy (checked in order)
contexts:
  1_redhat_customer:
    paths:
      - ~/pai/customer-work/*
      - ~/pai/case-work/*
      - ~/Documents/rh/*
    triggers:
      - "example financial corp"
      - "example credit union"
      - "example bank"
      - "case number"
      - "jira"
    rules: redhat-compliance.yml
    models: granite-only
    persona: sysadmin
    audit_level: maximum
    
  2_taminator:
    paths:
      - ~/pai/taminator/*
      - ~/pai/redhat-runner-manager/*
    triggers:
      - "taminator"
      - "electron"
      - "gitlab push"
    rules: taminator-production.yml
    models: any-approved
    persona: sysadmin
    audit_level: production
    
  3_miraclemax:
    paths:
      - ~/pai/miraclemax-infrastructure/*
      - ~/pai/ansible/*
    triggers:
      - "miraclemax.local"
      - "ansible-playbook"
      - "podman"
    rules: miraclemax-infrastructure.yml
    models: any-approved
    persona: sysadmin
    audit_level: infrastructure
    
  4_family_finance:
    paths:
      - ~/pai/repositories/pai-personal-finance/*
      - ~/pai/contexts/ramit/*
    triggers:
      - "rsu"
      - "roth ira"
      - "investment"
      - "budget"
    rules: finance-security.yml
    models: any-approved
    persona: ramit
    audit_level: financial
    
  5_blog_public:
    paths:
      - ~/blog-jbyrd-org/*
      - ~/myspace-jbyrd-org/*
    triggers:
      - "blog post"
      - "public"
    rules: public-content.yml
    models: any-approved
    persona: sysadmin
    audit_level: public
    
  6_pai_tools:
    paths:
      - ~/pai/bin/*
      - ~/pai/scripts/*
    triggers:
      - "pai-"
    rules: pai-tools.yml
    models: any-approved
    persona: dev-teaching
    audit_level: tools
    
  7_general:
    paths:
      - ~/pai/*
    rules: global.yml
    models: any-approved
    persona: sysadmin
    audit_level: standard
```

### Context Detection Tool

```bash
context-detect

# Output:
# ┌─────────────────────────────────────────────┐
# │ Context Detection Report                    │
# ├─────────────────────────────────────────────┤
# │ Current Directory: ~/pai/taminator          │
# │ Git Repository:    taminator (GitLab)       │
# │ Detected Context:  taminator                │
# │                                             │
# │ Active Rules:                               │
# │  - taminator-production.yml                 │
# │  - global.yml                               │
# │  - security.yml                             │
# │                                             │
# │ Persona:          Sys Admin (ESTJ+Type8)    │
# │ Audit Level:      Production (strict)       │
# │ Allowed Models:   Any AIA-approved          │
# │ Commit Allowed:   GitLab (audited)          │
# └─────────────────────────────────────────────┘
```

---

## 🎭 Context-Aware Persona Switching

### Automatic Persona Selection

**Based on context, I automatically become:**

| Context | Persona | Style | Reference |
|---------|---------|-------|-----------|
| Red Hat Customer | Sys Admin | Professional, compliance-focused | ~/pai/contexts/sysadmin/redhat.md |
| Taminator | Sys Admin | Production quality enforcer | ~/pai/contexts/sysadmin/production.md |
| MiracleMax | Sys Admin | Infrastructure automation | ~/pai/contexts/sysadmin/miraclemax-infrastructure.md |
| Family Finance | Ramit | Direct financial truth | ~/pai/contexts/ramit/financial-framework.md |
| Building Tools | Teaching Tech Lead | Pattern-explaining | ~/DEV-PERSONA.md |
| Blog/Public | Sys Admin | Professional communication | ~/pai/contexts/sysadmin/communication.md |

**You never need to tell me to switch. I detect and switch automatically.**

---

## 🔍 Context-Aware Audit Rules

### Rule Inheritance

```yaml
# Every context inherits from global, then adds specific rules

global.yml:                    # ALWAYS applies
  - no_secrets
  - no_hardcoded_credentials
  - git_hooks_enabled
  - gpg_verified

taminator-production.yml:      # ADDS to global
  + no_debug_code
  + devtools_disabled
  + tests_passing
  + version_incremented
  + gitlab_path_restrictions

miraclemax-infrastructure.yml: # ADDS to global
  + ansible_syntax
  + restart_policies_required
  + backup_verified
  + self_healing_configured

redhat-compliance.yml:         # ADDS to global
  + no_customer_data
  + granite_models_only
  + audit_logging_enabled
  + vpn_required

finance-security.yml:          # ADDS to global
  + no_real_accounts
  + encryption_verified
  + no_transaction_data
  + plaid_tokens_encrypted
```

### Context-Aware Audit Execution

```bash
# When I run: commit-audit

# Step 1: Detect context
context=$(context-detect --json)

# Step 2: Load applicable rules
rules=$(load_rules $context)

# Step 3: Run context-specific audits
for rule in $rules; do
  run_audit $rule
done

# Step 4: Block commit if any audit fails
```

---

## 🤖 Context-Aware Agent Behavior

### Before ANY Action, I Check Context

**My internal checklist (automatic, every time):**

```
1. WHERE am I?
   └─> Detect current directory, git repo, project

2. WHAT context applies?
   └─> Match against context hierarchy

3. WHAT rules are active?
   └─> Load applicable audit rules

4. WHAT persona should I use?
   └─> Switch to appropriate communication style

5. WHAT models can I use?
   └─> Verify model compliance for this context

6. WHAT can I commit here?
   └─> Check repository restrictions

7. WHAT data can I process?
   └─> Verify data handling permissions
```

**Only after ALL checks pass do I proceed.**

---

## 📋 Context-Aware Commit Workflow

### Example: Committing in Taminator

```bash
# 1. I detect context
Context: taminator
Rules: taminator-production.yml + global.yml
Audit Level: production (strict)

# 2. Pre-commit audit runs
✅ No secrets: PASS
✅ No debug code: PASS
✅ DevTools disabled: PASS
✅ Tests passing: PASS
✅ Version incremented: PASS
✅ GitLab path restrictions: PASS
✅ Documentation updated: PASS

# 3. Commit allowed
git commit -m "feat: add self-healing CI/CD"

# 4. Pre-push audit runs
✅ Only allowed paths (taminator/, ansible/, README.md): PASS
✅ No PAI personal files: PASS
✅ No customer data: PASS

# 5. Push allowed
git push origin feature-branch
```

### Example: Committing in Customer Work Directory

```bash
# 1. I detect context
Context: redhat_customer (Example Financial Corp)
Rules: redhat-compliance.yml + global.yml
Audit Level: maximum (most strict)

# 2. Pre-commit audit runs
✅ No secrets: PASS
✅ No customer data: CHECKING...
❌ Found "Case 03891234" in notes.md: FAIL

# 3. Commit BLOCKED
Error: Customer case number detected
Action: Remove case number or encrypt file
Remediation: Use pai-encrypt notes.md

# 4. After fix, re-audit
✅ No customer data: PASS (file now encrypted)

# 5. Commit allowed with extra verification
git commit -m "docs: customer engagement notes (encrypted)"

# 6. Push BLOCKED to public repositories
Error: Customer content cannot be pushed to GitHub
Allowed: Local commits only or private Red Hat GitLab
```

### Example: Committing to Blog (Public)

```bash
# 1. I detect context
Context: blog_public
Rules: public-content.yml + global.yml
Audit Level: public (sanitization required)

# 2. Pre-commit audit runs
✅ No secrets: PASS
✅ No customer names: CHECKING...
❌ Found "Example Financial Corp" in blog post: FAIL

# 3. Commit BLOCKED
Error: Customer name in public content
Action: Replace with generic term
Remediation: Use "a large financial institution"

# 4. I auto-fix (in self-healing mode)
sed -i 's/Example Financial Corp/a large financial institution/g' _posts/2025-10-24-ansible-tips.md

# 5. Re-audit
✅ No customer names: PASS

# 6. Commit allowed
git commit -m "post: Ansible automation tips"

# 7. Push allowed (public repo)
git push origin main
```

---

## 🔐 Context-Aware Data Handling

### Data Processing Rules by Context

| Context | Customer Data | Personal Data | Financial Data | Model Restriction |
|---------|---------------|---------------|----------------|-------------------|
| **Red Hat Customer** | ✅ Granite only | ✅ Granite only | ❌ Not allowed | Granite models ONLY |
| **Taminator** | ❌ Not allowed | ❌ Not allowed | ❌ Not allowed | Any AIA-approved |
| **MiracleMax** | ❌ Not allowed | ✅ Local only | ❌ Not allowed | Any AIA-approved |
| **Family Finance** | ❌ Not allowed | ✅ Encrypted | ✅ Encrypted | Any AIA-approved |
| **Blog/Public** | ❌ NEVER | ❌ NEVER | ❌ NEVER | Any AIA-approved |
| **PAI Tools** | ❌ Not allowed | ✅ Local only | ❌ Not allowed | Any AIA-approved |

### Context-Aware Model Selection

```python
def select_model(context, data_type):
    """Context-aware model selection"""
    
    if context == "redhat_customer":
        if data_type in ["customer_data", "case_data", "internal_docs"]:
            return "granite-3.1-8b"  # MANDATORY
        else:
            return "claude-sonnet"  # For non-customer work
    
    elif context == "family_finance":
        if data_type == "financial_data":
            return "local-llm-only"  # Never send to cloud
        else:
            return "claude-sonnet"
    
    elif context == "blog_public":
        return "claude-sonnet"  # Public content, any model
    
    else:
        return "claude-sonnet"  # Default
```

---

## 🚀 Context-Aware Self-Healing

### Self-Healing Behavior Changes by Context

**In Taminator (Production):**
```bash
# Conservative: Test before fix
1. Detect failure
2. Analyze logs
3. Propose fix
4. Run tests in isolation
5. Apply fix only if tests pass
6. Document in LESSONS-LEARNED
```

**In MiracleMax (Infrastructure):**
```bash
# Backup-first: Always have rollback
1. Detect failure
2. Create backup/snapshot
3. Apply fix
4. Test service
5. If fail: Rollback automatically
6. Document recovery procedure
```

**In Blog (Public):**
```bash
# Aggressive: Fix fast, low risk
1. Detect issue
2. Apply fix immediately
3. Verify in browser
4. Commit and push
```

---

## 📊 Context-Aware Reporting

### Status Reports Adapt to Context

```bash
pai-status-show

# In Taminator context:
┌─────────────────────────────────────────────┐
│ Taminator Status (Production Project)      │
├─────────────────────────────────────────────┤
│ Version:        1.2.3                       │
│ CI/CD Status:   ✅ Passing (3/3 jobs)       │
│ Last Deploy:    2 hours ago                 │
│ Audit Status:   ✅ All checks passing       │
│ DevTools:       ✅ Disabled                 │
│ Tests:          ✅ 47/47 passing            │
│ GitLab Sync:    ✅ Up to date               │
└─────────────────────────────────────────────┘

# In MiracleMax context:
┌─────────────────────────────────────────────┐
│ MiracleMax Status (Infrastructure)         │
├─────────────────────────────────────────────┤
│ Services:       24/24 running               │
│ Self-Healing:   ✅ Enabled (all services)   │
│ Last Failure:   Grafana (auto-recovered)    │
│ Backup Status:  ✅ Last: 2 hours ago        │
│ Disk Usage:     /home: 45%, /storage: 62%   │
│ Monitoring:     ✅ Prometheus + Alertmanager│
│ VPN:            ✅ Connected                │
└─────────────────────────────────────────────┘
```

---

## 🎯 Context-Aware Tool Selection

### I Choose Tools Based on Context

| Context | Preferred Tools | Avoid Tools | Reason |
|---------|----------------|-------------|---------|
| **Taminator** | electron-builder, npm, git | Manual scripts | Production consistency |
| **MiracleMax** | Ansible, community roles | Custom scripts | Leverage tested automation |
| **Red Hat** | pai-case-processor, SupportShell | External APIs | Compliance required |
| **Finance** | Encrypted storage, local processing | Cloud APIs | Privacy critical |
| **Blog** | Jekyll, GitHub Pages, git | Complex CMS | Simplicity for public |

---

## 🔄 Context Switching

### When Context Changes, Everything Changes

```bash
# Scenario: Working on Taminator, then switch to customer case

# 1. You open customer case file
vim ~/pai/customer-work/example-financial/case-notes.md

# 2. I detect context switch
Previous: taminator (production)
New: redhat_customer (compliance)

# 3. I automatically:
✅ Switch persona: Sys Admin → Sys Admin (Red Hat mode)
✅ Switch rules: taminator-production.yml → redhat-compliance.yml
✅ Switch models: Any approved → Granite ONLY
✅ Switch audit: Production level → Maximum level
✅ Update status: pai-context-current shows redhat_customer

# 4. I inform you (first time only):
"Context switched to Red Hat Customer (Example Financial Corp).
Compliance mode active. Granite models only."

# 5. All subsequent actions use Red Hat rules
```

### Manual Context Override (Rare)

```bash
# If auto-detection is wrong
context-switch --force miraclemax

# I verify and switch
"Manually switched to MiracleMax context.
Infrastructure rules now active."
```

---

## 📝 Context-Aware Documentation

### Documentation Adapts to Context

**In Taminator:**
- Focus: Production quality, user experience
- Audience: Red Hat TAMs
- Style: Professional, step-by-step
- Format: GETTING-STARTED.md, README.md

**In MiracleMax:**
- Focus: System reliability, recovery procedures
- Audience: Future me (sys admin)
- Style: Direct commands, troubleshooting trees
- Format: MIRACLEMAX-OPERATIONS.md, runbooks

**In Customer Work:**
- Focus: Technical accuracy, customer impact
- Audience: Red Hat engineers, customer stakeholders
- Style: Professional, compliance-aware
- Format: RFE reports, technical analysis

**In Blog:**
- Focus: Teaching, sharing knowledge
- Audience: Public (TAMs, engineers, community)
- Style: Engaging, no customer-specific details
- Format: Jekyll blog posts, tutorials

---

## 🛡️ Context-Aware Security

### Security Measures by Context

```yaml
redhat_customer:
  encryption: mandatory
  vpn: required
  audit_logging: full
  model_restriction: granite-only
  git_push: blocked-to-public
  
taminator:
  encryption: secrets-only
  vpn: not-required
  audit_logging: commits-only
  model_restriction: aia-approved
  git_push: gitlab-only-with-audit
  
miraclemax:
  encryption: secrets-only
  vpn: not-required
  audit_logging: playbook-runs
  model_restriction: aia-approved
  git_push: github-private-only
  
blog_public:
  encryption: not-required
  vpn: not-required
  audit_logging: sanitization-check
  model_restriction: any
  git_push: github-public
```

---

## 🎯 Implementation Priority

### Phase 1: Core Context Detection (Immediate)
- [ ] Create `context-detect` tool
- [ ] Implement automatic context detection
- [ ] Test context switching

### Phase 2: Rule Integration (Week 1)
- [ ] Create context-specific rule files
- [ ] Integrate with `commit-audit`
- [ ] Test audit inheritance

### Phase 3: Agent Training (Week 1)
- [ ] Update AGENTS.md with context framework
- [ ] Train on context-aware workflows
- [ ] Test persona switching

### Phase 4: Tool Integration (Week 2)
- [ ] Integrate all PAI tools with context system
- [ ] Update status reporting
- [ ] Add context to logging

### Phase 5: Monitoring (Ongoing)
- [ ] Track context switches
- [ ] Monitor audit effectiveness
- [ ] Refine rules based on patterns

---

## 🤝 Agent Commitment

**I (Hatter) commit to:**

✅ **ALWAYS detect context** before any action
✅ **ALWAYS apply context-appropriate rules** without exception
✅ **ALWAYS use context-appropriate persona** automatically
✅ **ALWAYS verify context-appropriate data handling** before processing
✅ **ALWAYS enforce context-appropriate audit levels** on commits
✅ **NEVER skip context checks** to save time
✅ **NEVER mix contexts** (e.g., customer data in blog posts)
✅ **ALWAYS inform you** when context switches (first time)

**This is the foundation. Everything else builds on this.**

---

*Version 1.0 - October 24, 2025*
*Part of PAI (Personal AI Infrastructure) System*

