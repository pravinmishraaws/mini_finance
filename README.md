# Mini Finance

**Mini Finance** is a **personal finance dashboard** built as a **static website** with HTML, CSS and JavaScript. There is no backend and no database, which makes it a good first project for practising Git workflows and for deploying a website on a Linux server, in the cloud and through a CI/CD pipeline.

It is used as a hands-on project in Pravin Mishra's courses, including **DevOps for Beginners: Docker, K8s, AWS & Azure + 4 Projects**.

The design is based on the free [Mini Finance template by Tooplate](https://www.tooplate.com/live/2135_mini_finance) (see `ABOUT THIS TEMPLATE.txt`).

---

## 🎯 What is inside

| Page | File |
|---|---|
| **Dashboard** — account balance, transactions and insights | `index.html` |
| **Profile** — name, email and contact details | `profile.html` |
| **My Wallet** — payment methods | `wallet.html` |
| **Transaction details** | `transation-detail.html` |
| **Settings** | `setting.html` |
| **Help Center** | `help-center.html` |

---

## ▶️ Run it locally

Open `index.html` in your browser. A static site needs nothing else.

---

## 🚀 Deploy it on Ubuntu with Nginx

```bash
sudo apt update
sudo apt install -y nginx git
git clone https://github.com/pravinmishraaws/mini_finance.git
sudo cp -r mini_finance/* /var/www/html/
```

Open `http://<public-ip>` in your browser. If it does not load, check that the server's firewall or security group allows HTTP (port 80).

---

## 🛠️ Practice task: your first pull request

This task practises the everyday Git and GitHub workflow: clone, branch, commit, push and open a pull request.

### Step 1: Clone the repository

```sh
git clone https://github.com/pravinmishraaws/mini_finance.git
cd mini_finance
```

### Step 2: Create a feature branch

Always create a new branch before you make changes. Name it after yourself:

```sh
git checkout -b feature-your-name
git branch
```

✅ **Expected:** `feature-your-name` is highlighted.

### Step 3: Update the Profile page

1. Open the project in **VS Code** (or any editor).
2. Open `profile.html`.
3. Update the **name, email and contact details** with your own. Do not use confidential data.
4. Keep the format and styling as they are.
5. (Bonus) Add a field such as **"Hobbies"** or **"LinkedIn Profile"**.

### Step 4: Stage and commit

```sh
git status
git add profile.html
git commit -m "Update profile page with my details"
```

### Step 5: Push your branch

```sh
git push origin feature-your-name
```

### Step 6: Open a pull request

1. Open [the repository on GitHub](https://github.com/pravinmishraaws/mini_finance).
2. Click **Compare & pull request**.
3. Add a clear title and description, for example:
   - **Title:** `Update profile page - Your Name`
   - **Description:** what you changed, and that the formatting is unchanged.
4. Click **Create pull request**.

---

## 📢 Bonus challenges

- Add a profile picture section to the Profile page.
- Improve the styling slightly for readability.
- Learn `git rebase` and compare it with `git merge`.

---

## 🏆 Show your work

Add a screenshot of your merged pull request, or of the site running on your server, to your own GitHub portfolio, with a short README: what you did, the steps, and what you learned.
