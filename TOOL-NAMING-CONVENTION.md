# Tool Naming Convention (MANDATORY)

## ❌ DO NOT USE "pai-" PREFIX

**The "pai-" prefix was NOT the user's idea and should NOT be used.**

---

## ✅ Naming Rules

### For New Tools

**Use clear, descriptive names without artificial prefixes:**

```bash
# Good naming:
stream-check           # What it does
commit-audit          # What it does
context-detect        # What it does
self-heal             # What it does

# Bad naming (DO NOT USE):
stream-check      # Unnecessary prefix
commit-audit      # Unnecessary prefix
context-detect    # Unnecessary prefix
```

### For Existing Tools

**Existing tools in ~/pai/bin/ with "pai-" prefix:**
- Keep them as-is for now (don't break existing workflows)
- New tools should NOT use the prefix
- Future refactor can rename if needed

---

## 🎯 Tool Naming Guidelines

### Format
```bash
<action>-<target>
```

**Examples:**
- `check-streams` - Checks for stream crossing
- `audit-commit` - Audits commits
- `detect-context` - Detects current context
- `heal-service` - Heals failed services
- `sanitize-data` - Sanitizes sensitive data

### Style
- All lowercase
- Hyphen-separated words
- Verb-noun format preferred
- Clear and descriptive
- No artificial prefixes

---

## 📋 Acceleration Framework Tools (Rename)

**Current names (with prefix):**
- ❌ `stream-check`
- ❌ `commit-audit`
- ❌ `context-detect`
- ❌ `stream-sanitize`

**Should be:**
- ✅ `stream-check`
- ✅ `commit-audit`
- ✅ `context-detect`
- ✅ `stream-sanitize`

---

## 🔄 Migration Plan

### Immediate (New Development)
- All NEW tools use the new naming convention
- No "pai-" prefix on anything new

### Existing Tools
- Keep existing "pai-" tools working (backward compatibility)
- User can decide if/when to rename them
- Document both names during transition

---

*This rule applies immediately to all future development.*
*No more "pai-" prefix. Clear, descriptive names only.*

