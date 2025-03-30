### 0. Two different GitHub accounts
##Step 1: Generate Two SSH Keys
Step 1: Generate Two SSH Keys
First, create separate SSH keys for each GitHub account.

For Account 1 (Personal)
bash
Copy
Edit
ssh-keygen -t rsa -b 4096 -C "your_personal_email@example.com"
Save it as: ~/.ssh/id_rsa_personal

For Account 2 (Work)
bash
Copy
Edit
ssh-keygen -t rsa -b 4096 -C "your_work_email@example.com"
Save it as: ~/.ssh/id_rsa_work

Step 2: Add SSH Keys to SSH Agent
Run:

bash
Copy
Edit
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa_personal
ssh-add ~/.ssh/id_rsa_work
Step 3: Add SSH Keys to GitHub
Copy and add the public keys (.pub files) to the respective GitHub accounts:

bash
Copy
Edit
cat ~/.ssh/id_rsa_personal.pub
cat ~/.ssh/id_rsa_work.pub
Go to GitHub → Settings → SSH and GPG Keys → Add a new SSH key.

Step 4: Configure SSH for Multiple Accounts
Edit (or create) the SSH config file:

bash
Copy
Edit
nano ~/.ssh/config
Add the following:

plaintext
Copy
Edit
# Personal GitHub account
Host github-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_rsa_personal

# Work GitHub account
Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_rsa_work
Save and exit.

Step 5: Clone & Use the Correct SSH Config
When cloning a repository, use the correct host:

For Personal Account
bash
Copy
Edit
git clone git@github-personal:your-personal-username/repo.git
For Work Account
bash
Copy
Edit
git clone git@github-work:your-work-username/repo.git
Step 6: Set Global and Local Git User Configurations
Set Global User for Default
bash
Copy
Edit
git config --global user.name "Your Personal Name"
git config --global user.email "your_personal_email@example.com"
Set Local User for Work Repo
Inside the work repository:

bash
Copy
Edit
git config user.name "Your Work Name"
git config user.email "your_work_email@example.com"


### 1. Repository cloning
* git clone https://github.com/Kanaykin/BinaryLand.git
* cd BinaryLand
* git submodule init
* git submodule update

### 2. Prepare work space
* install [Android Studio](http://developer.android.com/sdk/installing/index.html?pkg=studio)

### 3. Prepare Cocos2d
* Clone the repo from GitHub.
  1. $ git clone https://github.com/cocos2d/cocos2d-x.git
* After cloning the repo, please execute download-deps.py to download and install dependencies.
  1. $ cd cocos2d-x
  2. cocos2d-x $ python download-deps.py
* After running download-deps.py.
  1. cocos2d-x $ git submodule update --init
* Setup
  1. ./setup.py



