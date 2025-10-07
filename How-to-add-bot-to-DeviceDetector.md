# 🤖 How to Add a Bot to Matomo Device Detector via Pull Request

If you’ve noticed that your bot (or a bot from a known service) **isn’t being detected** by Device Detector, you can help the community by adding it to the official database. Here’s how to do it properly.

---

## 🛠️ Step-by-Step Guide to Submit a PR

### 1. Check if the bot already exists
Review the current bot list:  
👉 [regexes/bots.yml](https://github.com/matomo-org/device-detector/blob/master/regexes/bots.yml)

Use GitHub’s search to look for the bot name or part of its User-Agent.

---

### 2. Fork the repository
Click **Fork** in the top-right corner on GitHub:  
https://github.com/matomo-org/device-detector

---

### 3. Clone your fork
```bash
git clone https://github.com/YOUR-USERNAME/device-detector.git
cd device-detector
```

---

### 4. Create a new branch
```bash
git checkout -b add-bot-awesomecrawler
```
(Replace `awesomecrawler` with your bot’s name.)

---

### 5. Edit `regexes/bots.yml`

Add your entry **in end order** by bot name:

```yaml
AwesomeCrawler:
  regex: 'AwesomeCrawler\/[0-9\.]+'
```

#### Regex guidelines:
- Match **only what uniquely identifies the bot**.
- Escape special characters: `/`, `.`, `+` → `\/`, `\.` etc.
- Avoid overly generic patterns (e.g., `bot` is **not acceptable**).
- The regex must work with PHP’s `preg_match`.

> 📌 Good example:  
> `'Googlebot\/[0-9\.]+'`  
> ❌ Bad example: `'bot'` — may match browser strings like `Chrome Mobile`.

---

### 6. Add a test (required!)

Open the test file:  
[`Tests/fixtures/bots.yml`](https://github.com/matomo-org/device-detector/blob/master/Tests/fixtures/bots.yml)

Add your test case at the end (in end order):

```yaml
-
  user_agent: 'AwesomeCrawler/2.1'
  bot: 'AwesomeCrawler'
```

Include multiple examples if the bot uses different User-Agent formats.

---

### 7. Run tests locally

Make sure everything works:

```bash
composer install
vendor/bin/phpunit
```

Fix any failing tests before proceeding.

---

### 8. Commit and push

```bash
git add regexes/bots.yml Tests/fixtures/bots.yml
git commit -m "Add AwesomeCrawler bot"
git push origin add-bot-awesomecrawler
```

---

### 9. Open a Pull Request

Go to your fork on GitHub → **Pull requests** → **New pull request**.

- **Base repository**: `matomo-org/device-detector`  
- **Base**: `master`  
- **Head repository**: your fork, your branch

In the PR description, include:
- The bot’s name and purpose.
- A link to official documentation or website.
- Real-world User-Agent examples.

Example description:
> Adds detection for AwesomeCrawler — a public web crawler by example.com.  
> Official site: https://example.com/awesomecrawler  
> User-Agent examples:  
> - `AwesomeCrawler/2.1`  
> - `AwesomeCrawler/3.0 (+https://example.com/bot.html)`

---

### 10. Wait for review

The Matomo team will check:
- Regex accuracy,
- Uniqueness,
- Presence of reliable sources.

---

## 🎉 After merging

Your bot will be:
- Detected in all future Device Detector releases,
- Available to millions of users of Matomo and other projects.

Thank you for contributing to open source! 🙌

---

## Tools
Test and get fixture for test
```
php misc/test.php "user agent"
```
## 🔗 Useful links

- [Official repository](https://github.com/matomo-org/device-detector)
- [Current bot list](https://github.com/matomo-org/device-detector/blob/master/regexes/bots.yml)
- [Bot test fixtures](https://github.com/matomo-org/device-detector/blob/master/Tests/fixtures/bots.yml)
- [Contributing Guide](https://github.com/matomo-org/device-detector/blob/master/CONTRIBUTING.md)

---

> 💡 **Tip**: Before opening a PR, search existing issues — your bot might already be under discussion!