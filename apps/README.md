# Installation for my MX Linux OS


## 1. Google Antigravity

```
sudo mkdir -p /etc/apt/keyrings && curl -fsSL https://us-central1-apt.pkg.dev/doc/repo-signing-key.gpg | sudo gpg --dearmor --yes -o /etc/apt/keyrings/antigravity-repo-key.gpg && echo "deb [signed-by=/etc/apt/keyrings/antigravity-repo-key.gpg] https://us-central1-apt.pkg.dev/projects/antigravity-auto-updater-dev/ antigravity-app-debian main" | sudo tee /etc/apt/sources.list.d/antigravity-app.list > /dev/null && sudo apt update && sudo apt install -y antigravity-app
```

