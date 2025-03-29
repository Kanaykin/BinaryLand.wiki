### 0. Two different GitHub accounts
##Step 1: Generate Two SSH Keys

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



