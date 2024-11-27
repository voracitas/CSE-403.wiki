Welcome to the user documentation for InterConnect. This document provides instructions on how to install, run and use the app.

---

## Table of Contents
- [Description](#description)
- [How to Install](#how-to-install)
- [How to Run](#how-to-run)
- [How to Use](#how-to-use)
- [How to Report Bugs](#how-to-report-bugs)
- [Known bugs](#known-bugs)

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

    **Community**: 

     - You can see all the communities you are in here. Each community is matched to one of your interests and each community page provides a chat room for everyone to share information regarding the interest.

     - Community guidelines: 

       i. Be respectful and inclusive. Harassment, hate speech, and discrimination of any kind will not be tolerated. In addition, avoid posting explicit, violent, or inappropriate content.

       ii. Try keeping discussions relevant to the community's interest. Be punctual, polite, and committed to learning and contributing.

       iii. No spamming or advertisement.

       iv. Be supportive. Constructive feedback is welcome, but avoid criticism that is not helpful or kind.
       
       v. Protect your own and other people's privacy. Do not share anyone’s personal information without their consent.

    **Matching**: 

    - You can match yourself with a mentor in a chosen community here. Once matched, a one-on-one chat will be automatically created for you and the mentor. 

    **Chat**

    - You can see all chat history and find your friends to chat with (matched mentor or mentees) here.

    **Profile**:

    - You can see your name, bio, profile picture, and interests here. You can also modify your profile information.
 
 5. Press the logout button on the profile's tab to log out.
   
---

## How to Report Bugs

To report a bug, please submit a new GitHub issue with the “bugs” label. Please include the following:

- A detailed description of the input and output associated with the bug (for reproducing the bug). 

- The expected/correct output.

- Bug behavior.

- Possible solution and what has already been done to try to fix the bug.

- Optional: Screenshot(s).

## Known bugs

(None encountered so far)
