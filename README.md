<h1 align="center" id="top">Complete GitHub Notes</h1>

## Table of Contents

1. [Introduction to Terminal](#1-introduction-to-terminal)
2. [Folder Navigation Commands](#2-folder-navigation-commands)
3. [Create, Copy, Move & Delete Commands](#3-create-copy-move--delete-commands)
4. [Git & GitHub Concepts and Commands](#4-git--github-concepts-and-commands)
   - [What is Git?](#41-what-is-git)
   - [What is GitHub?](#42-what-is-github)
   - [Git vs GitHub](#43-git-vs-github)
   - [Git Configuration](#44-git-configuration)
   - [Repository Commands](#45-repository-commands)
   - [GitHub Push & Pull](#46-github-push--pull)
   - [Undo & Remove Commands](#47-undo--remove-commands)
5. [Node.js & NPM Concepts and Commands](#5-nodejs--npm-concepts-and-commands)
6. [Frontend Development Commands](#6-frontend-development-commands)
7. [VS Code Commands](#7-vs-code-commands)
8. [MacBook System & Network Commands](#8-macbook-system--network-commands)
9. [Important Git Workflow](#9-important-git-workflow)
10. [Important Terminal Shortcuts](#10-important-terminal-shortcuts)
11. [Important Commands Quick Revision](#11-important-commands-quick-revision)
12. [Final Revision Checklist](#12-final-revision-checklist)

---

<a id="1-introduction-to-terminal"></a>
# 1. Introduction to Terminal

Terminal ek command-line application hai, jiske through hum commands type karke computer ko instructions dete hain.

### Common Uses of Terminal

1. Files aur folders create karna.
2. Files aur folders ko copy, move aur delete karna.
3. Git aur GitHub commands run karna.
4. Node.js aur NPM commands run karna.
5. React projects create aur run karna.
6. Computer ki system information check karna.
7. VS Code ko Terminal se open karna.

---

<a id="2-folder-navigation-commands"></a>
# 2. Folder Navigation Commands

Folder Navigation Commands ka use computer ke different folders aur directories ke beech aane-jaane ke liye hota hai.

## 2.1 Current Location Check

**Command:**

```bash
pwd
```

**Use:** Abhi hum Terminal mein kis folder ya directory ke andar hain, uska complete path dekhne ke liye.

## 2.2 Files and Folders Check

**Command:**

```bash
ls
```

**Use:** Current folder ke andar available files aur folders ki list dekhne ke liye.

## 2.3 Hidden Files and Folders Check

**Command:**

```bash
ls -a
```

**Use:** Normal files ke saath hidden files aur folders bhi dekhne ke liye.

## 2.4 Enter into a Folder

**Command:**

```bash
cd folder-name
```

**Use:** Current location se kisi doosre folder ke andar jaane ke liye.

## 2.5 Go One Folder Back

**Command:**

```bash
cd ..
```

**Use:** Current folder se ek directory peeche jaane ke liye.

## 2.6 Go to Home Directory

**Command:**

```bash
cd ~
```

**Use:** Apne user account ki Home Directory mein jaane ke liye.

## 2.7 Go to Previous Directory

**Command:**

```bash
cd -
```

**Use:** Jis directory mein hum pehle kaam kar rahe the, usmein wapas jaane ke liye.

## 2.8 Go to Root Directory

**Command:**

```bash
cd /
```

**Use:** Computer ke file system ki sabse main directory, yani Root Directory mein jaane ke liye.

## 2.9 Go to a Specific Directory

**Command:**

```bash
cd /Users/username/Desktop
```

**Use:** Directly kisi particular location ya folder mein jaane ke liye.

---

<a id="3-create-copy-move--delete-commands"></a>
# 3. Create, Copy, Move & Delete Commands

In commands ka use Terminal ki help se new files aur folders create karne, copy karne, rename karne, move karne aur delete karne ke liye hota hai.

## 3.1 Create a New Folder

```bash
mkdir folder-name
```

**Use:** Computer mein ek naya folder create karne ke liye.

## 3.2 Create Nested Folders

```bash
mkdir -p project/src/assets
```

**Use:** Ek hi command se main folder ke andar multiple subfolders create karne ke liye.

## 3.3 Create a New File

```bash
touch index.html
```

**Use:** Ek nayi empty file create karne ke liye.

## 3.4 Copy a File

```bash
cp file.txt copy.txt
```

**Use:** Kisi existing file ki duplicate copy create karne ke liye.

## 3.5 Display File Content

```bash
cat file.txt
```

**Use:** Kisi file ke andar likha hua text Terminal mein dekhne ke liye.

## 3.6 Copy a Folder

```bash
cp -R folder-name backup-folder
```

**Use:** Kisi complete folder aur uske andar ke contents ki duplicate copy create karne ke liye.

## 3.7 Rename a File

```bash
mv old-name.txt new-name.txt
```

**Use:** Kisi existing file ka naam change karne ke liye.

## 3.8 Move a File into a Folder

```bash
mv file.txt folder-name/
```

**Use:** Kisi file ko uski current location se doosre folder mein move karne ke liye.

## 3.9 Delete an Empty Folder

```bash
rmdir folder-name
```

**Use:** Sirf empty folder ko delete karne ke liye.

## 3.10 Delete a File

```bash
rm file.txt
```

**Use:** Kisi existing file ko delete karne ke liye.

## 3.11 Delete a Folder

```bash
rm -r folder-name
```

**Use:** Kisi folder aur uske andar maujood files aur subfolders ko delete karne ke liye.

**Important Warning:** `rm` se delete ki gayi files aam taur par Trash mein nahi jaati. Isliye command run karne se pehle folder aur file ka naam carefully check karein.

---

<a id="4-git--github-concepts-and-commands"></a>
# 4. Git & GitHub Concepts and Commands

<a id="41-what-is-git"></a>
## 4.1 What is Git?

Git ek Version Control System hai, jo project ke code mein hone wale changes ko track karta hai aur unka record maintain karta hai.

**Example:** Agar humne apne website project mein koi change kiya aur baad mein purane version par wapas jaana chahte hain, toh Git ismein help karta hai.

### Git ke Main Uses

1. Code ke changes track karna.
2. Project ke different versions maintain karna.
3. Purane code versions par wapas jaana.
4. Branches ke through alag-alag features par kaam karna.
5. Team ke saath code development manage karna.

<a id="42-what-is-github"></a>
## 4.2 What is GitHub?

GitHub ek online platform hai jahan hum apne Git repositories ko store, share aur manage kar sakte hain.

**Example:** Hum apne computer par website project banate hain, phir Git aur GitHub ki help se us project ka code online upload kar sakte hain.

### GitHub ke Main Uses

1. Project ka code online store karna.
2. Apna code doosre developers ke saath share karna.
3. Team ke saath milkar project par kaam karna.
4. Project ki history dekhna.
5. Open-source projects mein contribute karna.

<a id="43-git-vs-github"></a>
## 4.3 Difference Between Git and GitHub

| Git | GitHub |
|---|---|
| Git ek Version Control System hai. | GitHub ek online code hosting platform hai. |
| Ye computer par locally kaam karta hai. | Ye internet ke through access hota hai. |
| Code ke changes track karta hai. | Git repositories ko online host karta hai. |
| Commits aur branches manage karta hai. | Code sharing aur collaboration mein help karta hai. |

<a id="44-git-configuration"></a>
## 4.4 Git Configuration Commands

Git Configuration ka use Git ko apni basic information dene ke liye hota hai, jaise username aur email address.

### Check Git Version

```bash
git --version
```

**Use:** Computer mein installed Git ka version check karne ke liye.

### Configure Git Username

```bash
git config --global user.name "Your Name"
```

**Use:** Git mein apna username set karne ke liye, jo commits ke author ke roop mein show hota hai.

### Configure Git Email

```bash
git config --global user.email "your@email.com"
```

**Use:** Git mein apna email address set karne ke liye, jo commits ke saath associate hota hai.

### Unset Git Username

```bash
git config --global --unset-all user.name
```

**Use:** Git ki global username setting remove karne ke liye.

### Unset Git Email

```bash
git config --global --unset-all user.email
```

**Use:** Git ki global email setting remove karne ke liye.

### Check Git Configuration

```bash
git config --list
```

**Use:** Git mein set ki gayi username, email aur doosri configuration settings check karne ke liye.

<a id="45-repository-commands"></a>
## 4.5 Repository Commands

**What is a Git Repository?**

Git Repository ek aisi location hoti hai jahan Git project ke code aur usmein hone wale changes ka record maintain karta hai.

### Initialize Git Repository

```bash
git init
```

**Use:** Current project folder ko Git repository mein convert karne ke liye, taaki Git uske changes track kar sake.

### Check Repository Status

```bash
git status
```

**Use:** Project mein kaun-si files new hain, kaun-si modify hui hain aur kaun-si staging area mein hain, ye check karne ke liye.

### Stage All Files

```bash
git add .
```

**Use:** Current directory ke sabhi changes ko staging area mein add karne ke liye.

### Stage a Specific File

```bash
git add index.html
```

**Use:** Sirf selected file ko staging area mein add karne ke liye.

### Create a Commit

```bash
git commit -m "Initial commit"
```

**Use:** Staging area mein add kiye gaye changes ka ek saved snapshot create karne ke liye.

### Check Commit History

```bash
git log
```

**Use:** Project mein ab tak create hue commits ki detailed history dekhne ke liye.

### Check Short Commit History

```bash
git log --oneline
```

**Use:** Commits ki history ko short format mein dekhne ke liye.

### Check Remote Repository

```bash
git remote -v
```

**Use:** Apne local Git project ke saath connected remote repositories ke URLs check karne ke liye.

### Connect GitHub Repository

```bash
git remote add origin REPOSITORY_URL
```

**Use:** Local Git repository ko GitHub par bani remote repository se connect karne ke liye.

### Check Branches

```bash
git branch
```

**Use:** Current Git repository ki local branches ki list dekhne ke liye.

### Rename Current Branch

```bash
git branch -M main
```

**Use:** Current branch ka naam `main` karne ke liye.

<a id="46-github-push--pull"></a>
## 4.6 GitHub Push & Pull Commands

In commands ka use local computer aur GitHub repository ke beech code aur changes transfer karne ke liye hota hai.

### First Time Push

```bash
git push -u origin main
```

**Use:** Local `main` branch ke commits ko GitHub par upload karne aur future push ke liye upstream tracking set karne ke liye.

### Push Changes

```bash
git push
```

**Use:** Apne local commits ko connected GitHub repository par upload karne ke liye.

### Pull Latest Changes

```bash
git pull
```

**Use:** GitHub repository se latest changes lekar unhe current local branch mein integrate karne ke liye.

### Clone Repository

```bash
git clone REPOSITORY_URL
```

**Use:** GitHub par available repository ki local copy apne computer par download karne ke liye.

### Fetch Remote Changes

```bash
git fetch
```

**Use:** Remote repository se latest changes download karne ke liye, bina unhe automatically current branch mein merge kiye.

<a id="47-undo--remove-commands"></a>
## 4.7 Undo & Remove Commands

In commands ka use Git mein staging, uncommitted changes aur tracking se related operations ko undo ya manage karne ke liye hota hai.

### Unstage a File

```bash
git restore --staged filename
```

**Use:** Staging area se selected file ko remove karne ke liye, bina uske local changes delete kiye.

### Discard Uncommitted File Changes

```bash
git restore filename
```

**Use:** File ke unstaged changes ko discard karke last recorded version restore karne ke liye.

**Warning:** Is command se file ke uncommitted changes permanently lose ho sakte hain.

### Change Last Commit Message

```bash
git commit --amend -m "New message"
```

**Use:** Last commit ka message change karne ke liye. Ye last commit ko replace karta hai, isliye already shared commits par carefully use karein.

### Remove File from Git Tracking

```bash
git rm --cached filename
```

**Use:** Kisi file ko Git tracking se remove karne ke liye, lekin local computer par file ko rakhta hai.

### Remove Folder from Git Tracking

```bash
git rm -r --cached folder-name
```

**Use:** Kisi complete folder ko Git tracking se remove karne ke liye, lekin local computer par folder aur uski files ko rakhta hai.

### Check Repository Status Again

```bash
git status
```

**Use:** Git mein kiye gaye changes ke baad repository ka current status check karne ke liye.

---

<a id="5-nodejs--npm-concepts-and-commands"></a>
# 5. Node.js & NPM Concepts and Commands

## 5.1 What is Node.js?

Node.js ek JavaScript Runtime Environment hai, jo JavaScript code ko browser ke bahar run karne ki facility deta hai.

### Node.js ke Main Uses

1. Backend development karna.
2. Server create karna.
3. APIs develop karna.
4. JavaScript code browser ke bahar run karna.
5. MERN Stack applications develop karna.

## 5.2 What is NPM?

NPM (Node Package Manager) ek package manager hai, jiska use JavaScript packages aur libraries ko install aur manage karne ke liye hota hai.

### Check Node.js Version

```bash
node -v
```

**Use:** Computer mein installed Node.js ka version check karne ke liye.

### Check NPM Version

```bash
npm -v
```

**Use:** Computer mein installed NPM ka version check karne ke liye.

### Initialize Node Project

```bash
npm init
```

**Use:** New Node.js project initialize karne aur project ki basic information ke saath `package.json` file create karne ke liye.

### Automatically Create package.json

```bash
npm init -y
```

**Use:** Default settings ke saath automatically `package.json` file create karne ke liye.

### Install a Package

```bash
npm install package-name
```

**Use:** Apne project mein koi naya package ya library install karne ke liye.

### Install Development Dependency

```bash
npm install -D package-name
```

**Use:** Aise package ko install karne ke liye jo mainly development ke time kaam aata hai, jaise testing ya build tools.

### Uninstall a Package

```bash
npm uninstall package-name
```

**Use:** Project se kisi installed package ko remove karne ke liye.

### Install Project Dependencies

```bash
npm install
```

**Use:** Project ki `package.json` aur lock file ke according required dependencies install karne ke liye.

### Start Development Server

```bash
npm run dev
```

**Use:** Project ka development server start karne ke liye. Iske liye `package.json` mein `dev` script configured hona chahiye.

### Create Production Build

```bash
npm run build
```

**Use:** Application ki optimized production build create karne ke liye, jise deployment ke liye use kiya ja sakta hai.

### Check Available Scripts

```bash
npm run
```

**Use:** Project mein available NPM scripts ki list dekhne ke liye.

---

<a id="6-frontend-development-commands"></a>
# 6. Frontend Development Commands

In commands ka use Vite ki help se React frontend project create karne, dependencies install karne aur application run karne ke liye hota hai.

### Create Vite React Project

```bash
npm create vite@latest
```

**Use:** Vite ki help se ek naya frontend project create karne ke liye.

### Create React Project Directly

```bash
npm create vite@latest my-react-app -- --template react
```

**Use:** `my-react-app` naam se React based project create karne ke liye.

### Create React TypeScript Project

```bash
npm create vite@latest my-react-app -- --template react-ts
```

**Use:** React aur TypeScript ka use karke naya project create karne ke liye.

### Enter into Project Folder

```bash
cd project-name
```

**Use:** Created React project ke folder ke andar jaane ke liye.

### Install Dependencies

```bash
npm install
```

**Use:** React project ko run karne ke liye required packages install karne ke liye.

### Run Development Server

```bash
npm run dev
```

**Use:** React application ko local development server par run karne ke liye.

### Create Production Build

```bash
npm run build
```

**Use:** React application ki optimized production files generate karne ke liye.

### Preview Production Build

```bash
npm run preview
```

**Use:** Production build ko local computer par preview karne ke liye.

---

<a id="7-vs-code-commands"></a>
# 7. VS Code Commands

In commands ka use Terminal ke through Visual Studio Code editor aur uski files ko open karne ke liye hota hai.

### Open Current Folder in VS Code

```bash
code .
```

**Use:** Current directory ko VS Code mein open karne ke liye.

### Open a Specific File

```bash
code index.html
```

**Use:** Kisi particular file ko VS Code mein open karne ke liye.

### Open a New VS Code Window

```bash
code -n .
```

**Use:** Current folder ko VS Code ki ek new window mein open karne ke liye.

### Open a File

```bash
code filename
```

**Use:** Kisi specific file ko VS Code mein open karne ke liye.

**Note:** Agar `code` command work nahi kar rahi hai, toh VS Code mein Command Palette open karke `Shell Command: Install 'code' command in PATH` select karein.

---

<a id="8-macbook-system--network-commands"></a>
# 8. MacBook System & Network Commands

In commands ka use MacBook ki system information, network details, storage aur running processes check karne ke liye hota hai.

### Check Mac IP Address

```bash
ipconfig getifaddr en0
```

**Use:** `en0` network interface ka IPv4 address check karne ke liye.

### Check Network Interfaces

```bash
ifconfig
```

**Use:** Mac ke available network interfaces aur unki configuration dekhne ke liye.

### Check DNS Information

```bash
scutil --dns
```

**Use:** Mac ki DNS settings aur DNS resolver information check karne ke liye.

### Check Mac System Information

```bash
system_profiler SPSoftwareDataType
```

**Use:** macOS version aur software-related system information dekhne ke liye.

### Check Available Disk Space

```bash
df -h
```

**Use:** Mac ki disk storage aur available space check karne ke liye.

### Check Folder Size

```bash
du -sh folder-name
```

**Use:** Kisi particular folder ne kitni storage use ki hai, ye check karne ke liye.

### Check Running Processes

```bash
ps aux
```

**Use:** Mac par currently chal rahe processes ki list dekhne ke liye.

### Monitor Running Processes

```bash
top
```

**Use:** Running processes aur unke CPU aur memory usage ko real time mein monitor karne ke liye.

---

<a id="9-important-git-workflow"></a>
# 9. Important Git Workflow

Git Workflow ka matlab hai project par kaam karte waqt code ko Git mein save karne aur GitHub par upload karne ke steps follow karna.

### Step 1: Initialize Repository

```bash
git init
```

**Use:** Current project ko Git repository banana.

### Step 2: Check Repository Status

```bash
git status
```

**Use:** Project mein hue changes check karna.

### Step 3: Add Files to Staging Area

```bash
git add .
```

**Use:** Sabhi required changes ko staging area mein add karna.

### Step 4: Create Commit

```bash
git commit -m "Add initial project files"
```

**Use:** Staged changes ka snapshot save karna.

### Step 5: Connect GitHub Repository

```bash
git remote add origin REPOSITORY_URL
```

**Use:** Local project ko GitHub repository se connect karna.

### Step 6: Rename Branch

```bash
git branch -M main
```

**Use:** Current branch ka naam `main` karna.

### Step 7: Push Code to GitHub

```bash
git push -u origin main
```

**Use:** Project ke commits ko pehli baar GitHub par upload karna.

### Step 8: Push Future Changes

```bash
git add .
git commit -m "Update project"
git push
```

**Use:** Project mein naye changes save karke GitHub par upload karna.

---

<a id="10-important-terminal-shortcuts"></a>
# 10. Important Terminal Shortcuts

| Shortcut | Use |
|---|---|
| `Control + C` | Running command ko stop karna |
| `Control + L` | Terminal screen clear karna |
| `Tab` | Command ya file name autocomplete karna |
| `Up Arrow` | Previous command dekhna |
| `Down Arrow` | Next command dekhna |
| `Control + A` | Current command line ke beginning mein jaana |
| `Control + E` | Current command line ke end mein jaana |
| `clear` | Terminal screen clear karna |