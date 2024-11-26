# CSE 403 Project - InterConnect

Welcome to the developer documentation for **InterConnect**. This document provides instructions for setting up, building, testing, and maintaining the project.

---

## Table of Contents
- [How to Obtain the Source Code](#how-to-obtain-the-source-code)
- [Layout of the Directory Structure](#layout-of-the-directory-structure)
- [How to Build the Software](#how-to-build-the-software)
- [How to Test the Software](#how-to-test-the-software)
- [How to Add New Tests](#how-to-add-new-tests)
- [How to Build a Release of the Software](#how-to-build-a-release-of-the-software)

---

## How to Obtain the Source Code

To obtain the source code, you’ll need access to the project’s repository on GitHub:

Clone the repository using the following command:

   ```bash
   git clone https://github.com/yyu2022-uw/CSE-403.git
   ```

---

## Layout of the Directory Structure

- `__test__`
 > This directory contains unit tests.

 - `app/`
 > All source code regarding the app
 > - `(home)/`: 
 >   The home screen of the app (directed to the communities page)
 > - `(tabs)/`: 
 >   The tabs of each parts of the app (profile, matching, chat, community)
 > - `channel/`:
 >    The chat channels

 - `assets/`
 > Images and font

 - `components/`: 
  > Small subsets of code that can be used throughout the app.
  > 
  > - `login/`: 
  >    Setup for login and authentication.
  > - `navigation/`: 
  >   Contains components such as `TabbarIcon`.
  > - `profile/`: 
  >   UI and functions for the profile page.
 
- `constants/`
 > Style constants like color, size, and spacing

 - `lib/`
 > Supabase library

 - `hooks/`
 > Color themes

 - `providers/`
 > Fetching the current user data from the backend (Supabase and Stream)

---

## How to Build the Software

1. In the terminal, type in the following commands:

   ```bash
   npm run build
   ```

---

## How to Test the Software

1. Tests will run automatically when pushing/merging to main

2. You can also run the following command to test:

   ```bash
   npm test
   ```

---

## How to Add New Tests

1. Create a test file in the `__test__` folder and give it a descriptive name for the test suite.

   - Follow the format of **function_description.test.js**

   - e.g., interests_getUserInterests.test.js

2. Import the component, mock necessary dependencies, and write test cases using Jest.

3. Create the test using describe() with the description of a specific feature to test

4. Each unit test should be created using test() with a descriptive comment about what the test does.

---

## How to Build a Release of the Software

### Current Scope

At this stage, the project does not include building a release for publishing to app stores. However, the app should eventually be installable by users as an executable or package.

### How to Build Locally

1. Since this is an expo application, we will use EAS (Expo Application Service) to build the app. Run the following command:
    
   ```bash
    eas build
    ```
   - You will need an expo account to log into ESA.
   - The build artifacts will be located in the cloud in your EAS account
   - For future reference, you can upload your application to app stores using the automated submission service in EAS.
