# Ollama + Llama 3 — Complete Setup Guide
### For uniadmissionhelp.com VPS (Ubuntu, Apache, 8GB RAM)

---

## Overview

This guide covers:
1. Install Ollama + Llama 3.1 8B
2. Run as a system service (auto-start)
3. Secure it (firewall + API key)
4. Expose via subdomain `https://ai.uniadmissionhelp.com`
5. Test from local machine and production

---

## Part 1 — Install Ollama

### 1.1 Connect to your VPS

```bash
ssh root@YOUR_VPS_IP
# or
ssh ubuntu@YOUR_VPS_IP
```

### 1.2 Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Verify installation:

```bash
ollama --version
# Expected: ollama version 0.x.x
```

### 1.3 Pull Llama 3.1 8B (quantized — fits in 8GB RAM)

```bash
ollama pull llama3.1:8b-instruct-q4_0
```

This downloads ~4.7 GB. Wait for it to complete.

Verify model is ready:

```bash
ollama list
# Should show: llama3.1:8b-instruct-q4_0
```

### 1.4 Quick test

```bash
ollama run llama3.1:8b-instruct-q4_0 "What universities in Germany offer MSc Computer Science?"
# Type /bye to exit
```

---

## Part 2 — Run as System Service (Auto-start)

### 2.1 Make Ollama listen on all network interfaces

By default Ollama only listens on localhost. Change this:

```bash
sudo systemctl edit ollama
```

An empty editor opens. Paste this exactly:

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
```

Save and close (Ctrl+X → Y → Enter in nano).

### 2.2 Reload and restart

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
sudo systemctl enable ollama
```

### 2.3 Verify it is running and listening

```bash
# Check service status
sudo systemctl status ollama
# Should show: active (running)

# Check it is listening on all interfaces
ss -tlnp | grep 11434
# Should show: 0.0.0.0:11434   (NOT 127.0.0.1:11434)
```

---

## Part 3 — Add a Swap File (Safety Net)

Protects against RAM spikes when Ollama and Django run together.

```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Verify:

```bash
free -h
# Should show swap: 4.0G
```

---

## Part 4 — Secure Ollama

Ollama has no built-in authentication. We secure it at two layers:

- **Layer 1:** Firewall — block direct port access from public
- **Layer 2:** Apache — add API key header check on the subdomain

### 4.1 Firewall rules (UFW)

```bash
# Allow SSH (always keep this or you get locked out)
sudo ufw allow 22/tcp

# Allow web traffic
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Allow Django (if you access it directly)
sudo ufw allow 8000/tcp

# Block port 11434 from public — only allow YOUR laptop IP
sudo ufw deny 11434
sudo ufw allow from YOUR_LAPTOP_IP to any port 11434

# Enable firewall
sudo ufw enable
sudo ufw status
```

Replace YOUR_LAPTOP_IP with your actual home/office IP.
Find your IP by visiting: https://whatismyip.com

### 4.2 Generate a secret API key

```bash
# Generate a strong random key
openssl rand -hex 32
# Example output: a3f8c2e1d4b7...  (copy this — you will use it everywhere)
```

Save this key. You will use it in:
- Apache config (checks incoming requests)
- Django settings (sends it when calling Ollama)
- Your `.env` files

### 4.3 Set the API key in Ollama service

```bash
sudo systemctl edit ollama
```

Update the file to include the API key:

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
Environment="OLLAMA_API_KEY=YOUR_GENERATED_KEY_HERE"
```

Restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

---

## Part 5 — Apache Virtual Host for ai.uniadmissionhelp.com

### 5.1 Enable required Apache modules

```bash
sudo a2enmod proxy proxy_http headers ssl rewrite
sudo systemctl restart apache2
```

### 5.2 Add DNS record first

Go to your domain registrar (or DNS provider) and add:

```
Type:  A
Name:  ai
Value: YOUR_VPS_IP
TTL:   300
```

Wait 5–10 minutes for DNS to propagate. Test:

```bash
ping ai.uniadmissionhelp.com
# Should resolve to your VPS IP
```

### 5.3 Create Apache virtual host (HTTP first)

```bash
sudo nano /etc/apache2/sites-available/ai.uniadmissionhelp.com.conf
```

Paste this:

```apache
<VirtualHost *:80>
    ServerName ai.uniadmissionhelp.com

    # Security: check API key header on all requests
    <Location />
        RequestHeader set X-API-Key "placeholder"
        
        # Block requests without correct API key
        RewriteEngine On
        RewriteCond %{HTTP:X-Ollama-Key} !^YOUR_GENERATED_KEY_HERE$
        RewriteRule .* - [F,L]
    </Location>

    # Proxy to Ollama
    ProxyPreserveHost On
    ProxyPass / http://127.0.0.1:11434/
    ProxyPassReverse / http://127.0.0.1:11434/

    # Timeout for long AI responses
    ProxyTimeout 300

    # CORS headers
    Header always set Access-Control-Allow-Origin "https://www.admin.uniadmissionhelp.com"
    Header always set Access-Control-Allow-Methods "GET, POST, OPTIONS"
    Header always set Access-Control-Allow-Headers "Content-Type, X-Ollama-Key"

    ErrorLog ${APACHE_LOG_DIR}/ai_error.log
    CustomLog ${APACHE_LOG_DIR}/ai_access.log combined
</VirtualHost>
```

Enable the site:

```bash
sudo a2ensite ai.uniadmissionhelp.com.conf
sudo systemctl reload apache2
```

### 5.4 Add SSL with Certbot (free HTTPS)

```bash
sudo apt install certbot python3-certbot-apache -y
sudo certbot --apache -d ai.uniadmissionhelp.com
```

Follow the prompts. Certbot auto-updates your Apache config with SSL.

Certbot auto-renews every 90 days. Test renewal:

```bash
sudo certbot renew --dry-run
```

### 5.5 Final Apache config after SSL (Certbot adds these lines automatically)

Your config will look like this after certbot runs:

```apache
<VirtualHost *:443>
    ServerName ai.uniadmissionhelp.com

    <Location />
        RewriteEngine On
        RewriteCond %{HTTP:X-Ollama-Key} !^YOUR_GENERATED_KEY_HERE$
        RewriteRule .* - [F,L]
    </Location>

    ProxyPreserveHost On
    ProxyPass / http://127.0.0.1:11434/
    ProxyPassReverse / http://127.0.0.1:11434/
    ProxyTimeout 300

    Header always set Access-Control-Allow-Origin "https://www.admin.uniadmissionhelp.com"
    Header always set Access-Control-Allow-Methods "GET, POST, OPTIONS"
    Header always set Access-Control-Allow-Headers "Content-Type, X-Ollama-Key"

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/ai.uniadmissionhelp.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/ai.uniadmissionhelp.com/privkey.pem

    ErrorLog ${APACHE_LOG_DIR}/ai_error.log
    CustomLog ${APACHE_LOG_DIR}/ai_access.log combined
</VirtualHost>
```

---

## Part 6 — Django Settings

### 6.1 Install Python Ollama client

```bash
source /path/to/your/venv/bin/activate
pip install ollama
```

### 6.2 Add to Django settings.py

```python
# settings.py
import os

# Ollama — uses internal localhost (never the public domain)
OLLAMA_HOST = os.getenv('OLLAMA_HOST', 'http://localhost:11434')
OLLAMA_MODEL = os.getenv('OLLAMA_MODEL', 'llama3.1:8b-instruct-q4_0')
OLLAMA_API_KEY = os.getenv('OLLAMA_API_KEY', '')
```

### 6.3 VPS .env file

```bash
# /var/www/your-project/.env  (on VPS)
OLLAMA_HOST=http://localhost:11434
OLLAMA_MODEL=llama3.1:8b-instruct-q4_0
OLLAMA_API_KEY=YOUR_GENERATED_KEY_HERE
```

### 6.4 Django usage in views.py

```python
# views.py
import ollama
from django.conf import settings

def get_ollama_client():
    return ollama.Client(host=settings.OLLAMA_HOST)

def chat_view(request):
    if request.method == 'POST':
        data = json.loads(request.body)
        user_message = data.get('message')
        history = data.get('history', [])

        client = get_ollama_client()

        system_prompt = """You are UniGuide, an expert university admission counselor.
You help students find the best programs from 150,000+ university records.
Ask questions ONE at a time naturally. Collect: country, degree level,
subject, budget, CGPA (for MSc/PhD), English test and score.
Once you have enough info respond with: READY_TO_SEARCH
Then add JSON: {"country":"...","degree":"...","subject":"...","budget":0,"cgpa":0.0,"english":"IELTS","score":0.0}"""

        messages = [{'role': 'system', 'content': system_prompt}]
        messages += history
        messages.append({'role': 'user', 'content': user_message})

        response = client.chat(
            model=settings.OLLAMA_MODEL,
            messages=messages
        )

        reply = response['message']['content']
        return JsonResponse({'reply': reply, 'status': 'ok'})
```

---

## Part 7 — Local Laptop Testing

### 7.1 Laptop .env file

In your React project on your laptop:

```bash
# .env.development  (laptop only)
REACT_APP_API_URL=https://www.admin.uniadmissionhelp.com
REACT_APP_OLLAMA_URL=https://ai.uniadmissionhelp.com
REACT_APP_OLLAMA_KEY=YOUR_GENERATED_KEY_HERE
```

### 7.2 Test Ollama API from laptop terminal

```bash
# Test 1: Check models available
curl https://ai.uniadmissionhelp.com/api/tags \
  -H "X-Ollama-Key: YOUR_GENERATED_KEY_HERE"

# Expected response:
# {"models":[{"name":"llama3.1:8b-instruct-q4_0",...}]}

# Test 2: Generate a response
curl https://ai.uniadmissionhelp.com/api/generate \
  -H "X-Ollama-Key: YOUR_GENERATED_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.1:8b-instruct-q4_0",
    "prompt": "Name 3 universities in Germany for MSc Computer Science",
    "stream": false
  }'

# Test 3: Chat format
curl https://ai.uniadmissionhelp.com/api/chat \
  -H "X-Ollama-Key: YOUR_GENERATED_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.1:8b-instruct-q4_0",
    "messages": [{"role":"user","content":"Hello, I want to study in Germany"}],
    "stream": false
  }'
```

### 7.3 Test blocked (no key — should return 403)

```bash
curl https://ai.uniadmissionhelp.com/api/tags
# Expected: 403 Forbidden  ✓ security working
```

---

## Part 8 — Monitor and Maintain

### Check Ollama logs

```bash
sudo journalctl -u ollama -f
# Live logs — useful for debugging slow responses
```

### Check RAM usage

```bash
watch -n 3 free -h
# Updates every 3 seconds
```

### Check Apache error logs

```bash
sudo tail -f /var/log/apache2/ai_error.log
```

### Restart Ollama if it crashes

```bash
sudo systemctl restart ollama
```

### Update Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
sudo systemctl restart ollama
```

### Pull a newer/different model later

```bash
ollama pull llama3.2:3b              # lighter option
ollama pull llama3.1:8b-instruct-q4_0  # re-pull to update
ollama list                          # see all installed models
ollama rm llama3.2:3b               # remove a model to free space
```

---

## Part 9 — Summary Checklist

```
[ ] SSH into VPS
[ ] curl -fsSL https://ollama.com/install.sh | sh
[ ] ollama pull llama3.1:8b-instruct-q4_0
[ ] sudo systemctl edit ollama  →  add OLLAMA_HOST=0.0.0.0:11434
[ ] sudo systemctl enable ollama && sudo systemctl restart ollama
[ ] Add 4GB swap file
[ ] sudo ufw deny 11434
[ ] sudo ufw allow from YOUR_LAPTOP_IP to any port 11434
[ ] openssl rand -hex 32  →  save as YOUR_API_KEY
[ ] Add DNS A record: ai → YOUR_VPS_IP
[ ] Create Apache vhost for ai.uniadmissionhelp.com
[ ] sudo a2ensite ai.uniadmissionhelp.com.conf
[ ] sudo certbot --apache -d ai.uniadmissionhelp.com
[ ] pip install ollama  (in Django venv)
[ ] Add OLLAMA_HOST / OLLAMA_MODEL / OLLAMA_API_KEY to .env
[ ] Test: curl with X-Ollama-Key header  →  expect response
[ ] Test: curl without header  →  expect 403
```

---

## Quick Reference

| What | URL / Value |
|------|-------------|
| Public Ollama API | `https://ai.uniadmissionhelp.com` |
| Required header | `X-Ollama-Key: YOUR_KEY` |
| Internal (Django) | `http://localhost:11434` |
| Direct test (laptop) | `http://YOUR_VPS_IP:11434` |
| Model name | `llama3.1:8b-instruct-q4_0` |
| Django API | `https://www.admin.uniadmissionhelp.com` |
| Frontend | `https://www.uniadmissionhelp.com` |
