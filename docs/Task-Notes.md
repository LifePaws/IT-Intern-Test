## Task1: Run a local WordPress site on your computer

### Process:

- Go to Docker official website & download Docker.dmg file
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/7835ba90-fd4e-4fa7-8771-69337d4720d2" />
- Check if docker is installed successfully
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/af4ef064-b51c-4f0a-9ad2-c35d1f4a211f" />
- In my branch intern/Chris-Sun, prepare docker-compose.yml to create an environment for wordpress running
  - <img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/72eb0e93-cf6d-4e99-83b0-93097d92edaa" />
- Under lifepaws-wp dir, excute command to start docker container
  - <img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/803b8a99-e424-4668-a4a3-4b5688c0d003" />
- Access http://localhost:8080, finish user registration and login in my own account
  - <img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/ea2d6684-a264-4908-b036-3fdba92565f3" />

## Task2: Install and activate the All-in-One WP Migration plugin

### Process:

- Search All-in-One WP Migration plugin
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/776c263e-a1cb-41b7-b517-4d60918547af" />
- Install and activate the All-in-One WP Migration plugin
  - <img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/e11c2756-79b6-4446-9d5a-4349b09b5f7e" />

## Task3: Import this backup: lifepaws-demo.wpress

### Process:

- Download lifepaws-demo.wpress
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/c02de30a-1a27-4422-8454-cefc71ec275a" />
- Import lifepaws-demo.wpress through All-in-One WP Migration plugin
  - <img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/7ea53b3c-d29e-4102-ae0d-66e3b589d3a5" />
- Error1: Upload size limit
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/98fd372f-854e-4836-8232-bda318e0e7d0" />
- Solution: Go in container lifepaws-wp-wordpress-1 & Write a uploads.ini file into WordPress php environment to modify the upload limit
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/2a5f2e79-3d4e-46f2-87fa-c901dedd9aa7" />
- Result: Reupload lifepaws-demo.wpress successfully
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/6a24a819-56ec-412f-a4fb-4077119d743d" />
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/55332a05-bc07-4bb0-9c6e-e618e04ff4eb" />

## Task4: Find the user intern_test and reset the password so you can log in

### Process:

- Go in the container lifepaws-wp-db-1 & Log in the mysql in the container
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/52533ce4-736d-495e-b180-9129a78c3220" />
- Switch current database to wordpress & Verify the intern_test user exists
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/0bf96e28-1ccd-44fe-98f8-90fd6bc6cf7d" />
- Modify the password of user intern_test
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/241370a6-3c53-4465-8971-ee37c55c54eb" />
- Try to log in as user intern_test with new password & successfuly got into dashboard (path: /wp-admin)
- Error2: In user intern_test's dashboard, got a white screen and popped an authority error (forgot to screenshot this page):
  > Sorry, you are not allowed to access this page.
- Solution: Start to elevate user intern_test's permission
  - Step1: Go in the container and mysql & Ensure current database is wordpress
    - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/3177e218-831c-4a5b-acda-dc660af5cc28" />
  - Step2: Delete old authority configuration of user intern_test in wp_usermeta table & Set user intern_test to administrator and highest user_level
    - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/3a473793-fd10-40fe-bfd2-94ba5bc8aba6" />
- Result: Retry logging in as user intern_test with the password I set before & Got into dashboard as user intern_test successfully
  - <img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/5126232f-90ed-4464-854c-cd88f118bd1e" />

## Task5: Document your steps and how you fixed any issues in /docs, or add screenshots of your solutions in /screenshots

- My steps and how I fixed any issues in /docs/Task-Notes.md
- Screenshots also put in /screenshots
- Any scripts or commands I used in /scripts

