Welcome to the user documentation for InterConnect. This document provides instructions on how to install, run and use the app.

---
## Description

InterConnect is an application that runs on Android and iOS aiming at helping people who want to get into a new hobby or skill by connecting them with a volunteer mentor who is already knowledgeable about the given topic. It provides an easy-to-use platform for:

 - One-on-one mentoring.
 - Engaging in communities to share knowledge.

---

## How to Install

**Prerequisites**
 1. Install Node.js v20.18.0
 
    If you have another version of node installed. Update the node using Node Version Manager (NVM) You can update Node using:
    ```bash
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
     
    export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
    
    nvm install node

    nvm use node
    ```

    You can verify the node version using: 
    ```bash
    node -v
    ```

 2. Install Expo Go

    ```bash
    https://expo.dev/go
    ```

**Clone Repository**

  ```bash
  git clone https://github.com/yyu2022-uw/CSE-403.git
  ```
**Install dependencies**

  In the root directory, run the following command:
  ```bash
  npm install
  ```

---

## How to Run

   Run the following command:
   ```bash
    npm start
   ```
   Preview the application by following the instructions outputted on the terminal to open the app in Expo Go.

---

## How to Use

 1. Open the application, and enter your email and password.

 2. If you already have an account, you can click the login button directly. 
    If you do not have an account, click the signup button and enter your profile information. You will be automatically logged in after creating a new account.

 3. Once logged in you will be redirected to the communities page, but you can navigate to any of the following tabs:

    - Community: Each community is matched to one of your interests and each community page contains a group chat that shares information regarding the interest.

    - Matching:

    - Chats: 

    - Profile:
 
 5. 
   
---

## How to Report Bugs

To report a bug, please submit a new GitHub issue with the “bugs” label. Please include the following:

- A detailed description of the input and output associated with the bug (for reproducing the bug). 

- The expected/correct output

- Bug behavior

- Possible solution and what has already been done to try to fix the bug

- Optional: Screenshot(s)

## Known bugs

(None encountered so far)
