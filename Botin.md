# DevOps Conception Class

- **Student:** Botin
- **Lesson 2:** My CI/CD Pipeline
- **Project:** Flutter App + Laravel API
- **Trigger:** Push code to GitHub main branch
- **Target:** Staging Environment + Test Device

## Pipeline Design

My CI/CD pipeline automates the process of developing, testing, building, releasing, and deploying a Flutter application with a Laravel API.

**Pipeline Flow:**

Code → Test → Build → Release → Deploy

### 1. Code
- **Action:** Write and update Flutter frontend and Laravel backend code.
- **Person:** Developer
- **Output:** Updated source code
- **Type:** Manual

### 2. Test
- **Action:** Run Flutter tests and Laravel tests to check for errors.
- **Person:** Developer / CI System
- **Output:** Test results
- **Type:** Automatic

### 3. Build
- **Action:** Build the Flutter application and prepare the Laravel API for deployment.
- **Person:** CI System
- **Output:** Flutter APK and Laravel build
- **Type:** Automatic

### 4. Release
- **Action:** Review the build and approve the application for release.
- **Person:** Project Owner
- **Output:** Approved release version
- **Type:** Manual

### 5. Deploy
- **Action:** Deploy the Laravel API to the server and install the Flutter application on a test device.
- **Person:** Developer / CI System
- **Output:** Running application
- **Type:** Manual

## Controls

- **On test/build failure:** Stop the pipeline, check errors, fix the code, and run the pipeline again.
- **Release approval by:** Project Owner.
- **After deployment, check:** API response, application login, main features, and database connection.
- **If deployment fails:** Check server logs, configuration, and network connection, then redeploy.
- **Feedback for the next change:** Collect feedback, fix bugs, and improve application performance.

## Conclusion

This CI/CD pipeline helps improve software quality, reduce manual work, detect errors early, and make application deployment easier and more reliable.