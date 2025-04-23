# Introduction

This guide outlines how to integrate **Release Guard** with Jira and your CI/CD pipeline to enforce dependency validation based on linked Jira issues. By leveraging custom fields and automation in Jira, combined with API checks in your CI workflows, Release Guard ensures that pull requests are only merged when all related issues are in a resolved state.

The setup also supports special cases like **urgent releases**, allowing bypass via controlled mechanisms. Whether you're using GitHub Actions or a generic CI tool, this documentation provides step-by-step instructions to help you secure your release process with minimal manual intervention.

## **1. Jira Setup**

### **1.1 Create the `hidden-pr-url` Field**

- **Type:** URL Field (exact name: **`hidden-pr-url`**)
- **Location:**
    - **`Jira Settings`** → **`Issues`** → **`Custom Fields`** → **`Add Field`** → **`URL Field`**
    - Name: **`hidden-pr-url`** (lowercase, hyphens)
    - No need to add to screens (can remain hidden).

### **1.2 Set Up Automation *(Clone PR Url to Searchable Field)***

- **Rule Name:** *"Auto-fill PR URL"* (Can be changed to whatever you prefer)
- **Trigger:** **`When: Pull request created`** (via GitHub-Jira integration - Code Feature)
- **Action: `Then: Edit issue fields`**
    - Field: **`hidden-pr-url`**
    - Value: **`{{pullRequest.url}}`**
- **No coding required** — works with built-in Jira automation.

---

## **2. CI/CD Pipeline Integration**

### **2.1 Endpoint Usage**

**Check if an issue is unblocked (using PR URL):**

**`GET /api/jira/issue/block-status?pullRequest=<PR_URL>`**

**Response:**

- **`true`** → Safe to merge (no blockers)
- **`false`** → Blocked (unresolved dependencies)

### **2.2 Pipeline Examples**

### **GitHub Actions**

```yaml
- name: Check Block Status
  run: |
    RESPONSE=$(curl -s "$RELEASE_GUARD_URL/api/jira/issue/block-status?pullRequest=${{ github.event.pull_request.html_url }}")
    if [ "$RESPONSE" != "true" ]; then
      echo "❌ Blocked: Linked Jira issue has unresolved dependencies."
      exit 1
    fi
```

### **Generic cURL (Any CI Tool)**

```bash
# Using PR URL
RESPONSE=$(curl -s "http://release-guard:8080/api/jira/issue/block-status?pullRequest=$PR_URL")# Using Jira Key
RESPONSE=$(curl -s "http://release-guard:8080/api/jira/issue/block-status?key=$JIRA_KEY")if [ "$RESPONSE" != "true" ]; then
  echo "Merge blocked. Check linked Jira issue."
  exit 1
fi
```

---

## **3. Special Cases & Best Practices**

### **3.1 Urgent Issues (Bypass Checks)**

- Prefix Jira key with **`!`** (e.g., **`!PROJ-123`**) → Always returns **`true`**.
- Use for **critical hotfixes only**.

### **3.2 Error Handling**

| **Status Code** | **Meaning** | **Action** |
| --- | --- | --- |
| **`400`** | Missing **`key`** or **`pullRequest`** | Check CI script |
| **`404`** | Issue not found | Verify Jira-GitHub sync |
| **`500`** | Release Guard error | Check server logs |