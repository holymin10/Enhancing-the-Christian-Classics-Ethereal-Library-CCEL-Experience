# Security & Privacy Guidelines

## ⚠️ IMPORTANT: What NOT to Commit to GitHub

Never commit the following to version control:

### 1. API Keys & Secrets
- ❌ `ANTHROPIC_API_KEY` - Claude API credentials
- ❌ `SLA_API_URL` - Smart Library Assistant endpoint
- ❌ Database passwords
- ❌ Session tokens
- ❌ Private certificates or keys

### 2. Configuration Files
- ❌ `.env` (actual file with real values)
- ❌ `config/secrets.php`
- ❌ `config/database.php` (with credentials)
- ❌ Any file containing credentials

### 3. User Data
- ❌ Session IDs and user tokens
- ❌ User IP addresses or location data
- ❌ Personal information
- ❌ Authentication tokens

### 4. Generated Files
- ❌ `/vendor/` (dependencies)
- ❌ `/node_modules/` (dependencies)
- ❌ `/storage/logs/` (application logs)
- ❌ `/storage/cache/` (cache files)
- ❌ `.DS_Store` (system files)

---

## ✅ WHAT IS SAFE TO COMMIT

### Safe to include:

✅ Application code and business logic
✅ Function/method implementations
✅ Route definitions and controller names
✅ Comments and documentation
✅ Configuration structure (without secrets)
✅ Frontend JavaScript and CSS
✅ Test files
✅ README and documentation
✅ Architecture diagrams

---

## 🛡️ Setup .gitignore

Create a `.gitignore` file in your repository root:

```
# ===================
# Environment & Secrets
# ===================
.env
.env.local
.env.*.local
.env.production
.env.production.local

# ===================
# Configuration Files with Credentials
# ===================
config/secrets.php
config/database.php (if contains credentials)

# ===================
# Dependencies
# ===================
vendor/
node_modules/
composer.lock
package-lock.json

# ===================
# Logs & Temporary Files
# ===================
storage/logs/
storage/cache/
storage/tmp/
*.log
*.sqlite

# ===================
# IDE & System Files
# ===================
.DS_Store
Thumbs.db
.vscode/settings.json
.idea/
*.swp
*.swo
*~

# ===================
# Build Files
# ===================
dist/
build/
.next/

# ===================
# Testing
# ===================
coverage/
.phpunit.result.cache
```

---

## 🛡️ Setup .env.example

Create a `.env.example` file as a template for developers:

```
# ============================================================================
# CLAUDE API CONFIGURATION
# ============================================================================
# Get your API key from: https://console.anthropic.com/
ANTHROPIC_API_KEY=your_claude_api_key_here

# ============================================================================
# SLA QUERY AGENT CONFIGURATION
# ============================================================================
# URL of the Smart Library Assistant service
SLA_API_URL=https://sla-service-endpoint.example.com
SLA_API_KEY=your_sla_api_key_here

# ============================================================================
# DATABASE CONFIGURATION
# ============================================================================
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ccel_db
DB_USERNAME=ccel_user
DB_PASSWORD=your_db_password_here

# ============================================================================
# CACHE CONFIGURATION
# ============================================================================
# Options: file, redis, memcached, database
CACHE_DRIVER=redis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

# ============================================================================
# SESSION CONFIGURATION
# ============================================================================
SESSION_DRIVER=redis
SESSION_LIFETIME=120

# ============================================================================
# LOGGING
# ============================================================================
LOG_CHANNEL=stack
LOG_LEVEL=debug

# ============================================================================
# APPLICATION CONFIGURATION
# ============================================================================
APP_NAME=CCEL
APP_ENV=local
APP_DEBUG=true
APP_KEY=base64:your_app_key_here
APP_URL=http://localhost

# ============================================================================
# RATE LIMITING
# ============================================================================
# Requests per hour
RATE_LIMIT_CHATBOT=50
RATE_LIMIT_READER_TOOLS=200
```

---

## 🔐 Environment Variable Best Practices

### In Your Code:

```php
// ✅ GOOD: Load from environment
$apiKey = env('ANTHROPIC_API_KEY');
if (!$apiKey) {
    throw new \Exception('ANTHROPIC_API_KEY not configured');
}

// ❌ BAD: Hardcoded values
$apiKey = 'sk-ant-1234567890abcdef...';
```

### In Laravel Config Files:

```php
// ✅ GOOD: config/services.php
return [
    'anthropic' => [
        'key' => env('ANTHROPIC_API_KEY'),
        'model' => 'claude-3-5-sonnet-20241022',
    ],
    'sla' => [
        'url' => env('SLA_API_URL'),
        'key' => env('SLA_API_KEY'),
    ],
];

// Then use in your code:
$apiKey = config('services.anthropic.key');
```

---

## 🔍 How to Check What Will Be Committed

Before committing:

```bash
# See what files will be committed
git status

# Verify .gitignore is working
git check-ignore -v <filename>

# Show cached files that should be ignored
git ls-files -o -i --exclude-standard
```

---

## 🚨 If You Accidentally Committed Secrets

If you accidentally committed an API key or secret:

1. **Immediately rotate the key/secret** (generate a new one)
2. **Remove from history**:

```bash
# Remove file from all history (careful!)
git filter-branch --tree-filter 'rm -f <file>' HEAD

# Or use BFG Repo-Cleaner (easier)
bfg --delete-files <filename>
```

3. **Commit and push**:

```bash
git push origin --force
```

4. **Notify your team** to pull the updated repository

---

## ✅ To Deploy to GitHub Safely

1. **Create `.env.example`** ✓
2. **Create `.gitignore`** ✓
3. **Review files before committing**:
   ```bash
   git diff --cached
   ```
4. **Commit with message**:
   ```bash
   git commit -m "docs: add code documentation (secrets in .env)"
   ```
5. **Push to GitHub**:
   ```bash
   git push origin main
   ```

---

## 📋 Checklist Before Pushing

- [ ] `.env` file is in `.gitignore`
- [ ] `.env.example` exists with template values
- [ ] No API keys in code comments
- [ ] No hardcoded credentials anywhere
- [ ] `.gitignore` includes `vendor/`, `node_modules/`, `storage/logs/`
- [ ] Run `git status` to verify only expected files are staged
- [ ] Test the setup locally works
- [ ] Document in README how to set up environment

---

## 🔗 Related Files

- **`.env.example`** - Template for environment variables
- **`.gitignore`** - File exclusion rules
- **`README.md`** - Should include setup instructions
- **`SECURITY.md`** - Security best practices (optional)

---

**Last Updated**: May 8, 2025
**Status**: CRITICAL - Review Before Any Public Repository Push
