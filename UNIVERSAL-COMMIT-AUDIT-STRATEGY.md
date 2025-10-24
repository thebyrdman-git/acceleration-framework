# Universal Pre-Commit Audit Strategy

## Mission Statement
**NOTHING gets committed to ANY repository without passing comprehensive accuracy audits.**

---

## 🏗️ Architecture

### Three-Layer System

1. **Universal Git Hook** (`~/.config/git/hooks/pre-commit`)
   - Installed once, works everywhere
   - Calls PAI audit controller
   - Blocks commit on failure

2. **PAI Audit Controller** (`commit-audit`)
   - Context detection (which project?)
   - Rule loading (which audits apply?)
   - Result aggregation and reporting
   - Agent compliance verification

3. **Audit Rule Sets**
   - Global rules (apply everywhere)
   - Project-specific rules (Taminator, MiracleMax, etc.)
   - Context-specific rules (RedHat, Personal, Finance)

---

## 🔍 Audit Categories

### 1. **Security Audit** (ALL contexts)
```yaml
security:
  - no_secrets: true          # No API keys, tokens, passwords
  - no_customer_data: true    # No case numbers, customer names
  - no_personal_data: true    # No SSN, account numbers, PII
  - gpg_check: true           # Verify GPG-encrypted secrets only
```

### 2. **Content Audit** (Context-aware)
```yaml
content:
  taminator:
    - no_debug_code: true     # No console.log, test data
    - devtools_disabled: true # Verify main.js DevTools check
    - tests_passing: true     # Run test suite
    - version_incremented: true
  
  miraclemax:
    - ansible_syntax: true    # ansible-playbook --syntax-check
    - yaml_lint: true         # yamllint
    - restart_policies: true  # Verify self-healing
    - backup_verified: true   # Backup exists before changes
  
  family_finance:
    - no_real_accounts: true  # Only test/demo accounts
    - encryption_verified: true
    - no_transaction_data: true
```

### 3. **Documentation Audit** (ALL contexts)
```yaml
documentation:
  - readme_updated: true      # README reflects changes
  - changelog_entry: true     # CHANGELOG or commit message
  - inline_comments: true     # Complex code documented
```

### 4. **Repository Safety Audit** (Project-specific)
```yaml
repository:
  taminator_gitlab:
    - only_allowed_paths: true  # ONLY taminator/, ansible/, README.md
    - no_pai_leakage: true      # No personal PAI files
    - no_contexts: true         # No contexts/ directory
    - no_customer_work: true    # No customer-work/ directory
  
  github_public:
    - no_private_info: true     # Blog posts, public tools only
    - license_included: true    # Verify LICENSE file
```

### 5. **Quality Audit** (Context-aware)
```yaml
quality:
  production_projects:  # Taminator, public tools
    - lint_passing: true
    - no_warnings: true
    - code_formatted: true
  
  infrastructure:  # MiracleMax, Ansible
    - check_mode_passing: true  # --check --diff
    - idempotency_verified: true
```

---

## 🤖 Agent Behavior Rules

### Mandatory Pre-Commit Workflow

**I (Hatter) MUST follow this sequence for EVERY commit:**

```bash
# Step 1: Prepare changes
git add <files>

# Step 2: Run audit (automatic via hook, but I check manually first)
commit-audit --verbose

# Step 3: If audit fails → FIX, don't ask permission
# Step 4: Re-run audit until passing
# Step 5: Only then: git commit
```

### Audit Failure Response

**When audit fails, I will:**
1. ✅ **Show full audit report** to user
2. ✅ **Identify root cause** (which rule failed, why)
3. ✅ **Propose fix** (what needs to change)
4. ✅ **Apply fix** (if user approves strategy)
5. ✅ **Re-audit** (verify fix worked)
6. ✅ **Commit only after passing**

### Never Bypass

**I will NEVER:**
- ❌ Use `--no-verify` to skip hooks
- ❌ Commit without audit passing
- ❌ Suggest workarounds to avoid audits
- ❌ Make excuses for failing audits

---

## 📂 File Structure

```
~/.config/git/
  └── hooks/
      └── pre-commit                 # Universal hook (symlinked)

~/pai/
  ├── bin/
  │   └── commit-audit          # Main audit controller
  │
  ├── audit-rules/
  │   ├── global.yml                # Apply everywhere
  │   ├── security.yml              # Security rules
  │   ├── redhat.yml                # Red Hat compliance
  │   ├── taminator.yml             # Taminator-specific
  │   ├── miraclemax.yml            # MiracleMax-specific
  │   └── finance.yml               # Family finance rules
  │
  └── audit-scripts/
      ├── check-secrets.sh          # Scan for exposed secrets
      ├── check-customer-data.sh    # Scan for case numbers
      ├── check-devtools.sh         # Taminator DevTools check
      ├── check-restart-policies.sh # MiracleMax self-healing
      └── check-gitlab-paths.sh     # Taminator GitLab rules
```

---

## 🚀 Implementation Plan

### Phase 1: Core Infrastructure (Week 1)
- [ ] Create `commit-audit` controller
- [ ] Write universal git hook
- [ ] Implement global security rules
- [ ] Test on all active repositories

### Phase 2: Context Rules (Week 2)
- [ ] Taminator audit rules
- [ ] MiracleMax audit rules
- [ ] Family finance audit rules
- [ ] Red Hat compliance rules

### Phase 3: Agent Integration (Week 3)
- [ ] Update AGENTS.md with audit workflow
- [ ] Train on failure scenarios
- [ ] Document fix patterns
- [ ] Create audit bypass emergency procedure (requires explicit user override)

### Phase 4: Monitoring & Reporting (Week 4)
- [ ] Audit log aggregation
- [ ] Success/failure metrics
- [ ] Monthly audit report
- [ ] Integration with pai-status-show

---

## 📊 Success Metrics

### Targets
- **100%** of commits pass audit before push
- **0** secrets exposed in repositories
- **0** customer data leaks
- **0** production code with debug artifacts
- **100%** agent compliance (I follow rules)

### Monitoring
```bash
# Check audit stats
commit-audit --stats

# Output:
# Total commits: 150
# Audits passed: 150 (100%)
# Audits blocked: 12 (fixed before commit)
# Average fix time: 3 minutes
# Most common failures: debug_code (5), documentation (4), secrets (3)
```

---

## 🔐 Security Guarantees

**With this system:**
- ✅ No secrets in Git history (caught before commit)
- ✅ No customer data exposure (scanned before commit)
- ✅ No PII leakage (validated before commit)
- ✅ Repository isolation (Taminator != PAI personal)
- ✅ Compliance verification (Red Hat policies enforced)

**Emergency Override:**
User must explicitly run: `git commit --no-verify` (logged and reported)

---

## 🎯 Context-Specific Examples

### Example 1: Taminator Commit
```bash
# I prepare commit
git add taminator/main.js

# Hook runs commit-audit
# Detects: console.log on line 47
# Audit fails: debug_code rule

# I automatically:
# 1. Remove console.log
# 2. Re-run audit
# 3. Pass → commit allowed
git commit -m "fix: remove debug logging"
```

### Example 2: MiracleMax Commit
```bash
# I prepare commit
git add ansible/playbooks/deploy-grafana.yml

# Hook runs commit-audit
# Detects: No restart policy in container definition
# Audit fails: restart_policies rule

# I automatically:
# 1. Add restart: unless-stopped
# 2. Re-run audit
# 3. Pass → commit allowed
git commit -m "feat: deploy Grafana with self-healing"
```

### Example 3: Blog Post Commit
```bash
# I prepare commit
git add _posts/2025-10-24-ansible-tips.md

# Hook runs commit-audit
# Detects: Customer name "Example Financial Corp" in post
# Audit fails: no_customer_data rule

# I automatically:
# 1. Replace with generic "Financial Institution"
# 2. Re-run audit
# 3. Pass → commit allowed
git commit -m "post: Ansible automation tips"
```

---

## 🔄 Integration with Self-Healing

**When combined with self-healing mode:**

```bash
# User: "Fix and deploy with self-healing audit"

# I will:
1. Make changes
2. Run audit (fail on debug code)
3. Auto-fix debug code
4. Re-run audit (fail on missing docs)
5. Auto-update docs
6. Re-run audit (pass)
7. Commit
8. Push
9. Monitor CI/CD
10. If CI fails → diagnose → fix → re-audit → push → repeat
```

**Result:** Fully autonomous, audit-compliant deployment pipeline

---

## 📝 Agent Commitment

**I (Hatter) commit to:**
- ✅ ALWAYS run audit before commit
- ✅ NEVER bypass audit without explicit user override
- ✅ FIX audit failures automatically when in self-healing mode
- ✅ REPORT audit results clearly
- ✅ LEARN from audit patterns (update rules as needed)
- ✅ PROTECT user from accidental data exposure

**This is non-negotiable. No exceptions.**

---

*Version 1.0 - October 24, 2025*
*Part of PAI (Personal AI Infrastructure) System*

