## Task1: Run a local WordPress site on your computer

### Process:

- Go to Docker official website & download Docker.dmg file
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/9ffb4abd-f977-4094-953a-e51695285afb" />
- Check if docker is installed successfully
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/24354cd3-bda1-459b-864a-e9914d067d9e" />
- In my branch intern/Chris-Sun, prepare docker-compose.yml to create an environment for wordpress running
  - <img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/6ffb9a06-c29f-4410-8d38-1814a7da26b4" />
- Under lifepaws-wp dir, excute command to start docker container
  - <img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/1858d088-9a67-4c67-aa26-5d39f7276c5e" />
- Access http://localhost:8080, finish user registration and login in my own account
  - <img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/915aff98-fdf1-473c-9c8e-6824d95d1bab" />

## Task2: Install and activate the All-in-One WP Migration plugin

### Process:

- Search All-in-One WP Migration plugin
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/abfe7e9a-0cb7-485a-b50e-aa798f58895c" />
- Install and activate the All-in-One WP Migration plugin
  - <img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/dcd7c2d1-4696-48f2-a52e-c45c88ce2526" />

## Task3: Import this backup: lifepaws-demo.wpress

### Process:

- Download lifepaws-demo.wpress
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/e6699996-b1c2-4e41-a9f4-edd5e1e84889" />
- Import lifepaws-demo.wpress through All-in-One WP Migration plugin
  - <img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/048704d2-2d8c-4d73-af84-451b7b83b61d" />
- Error1: Upload size limit
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/25a2d000-03a7-4358-b1ca-ebacd3b97e4f" />
- Solution: Go in container lifepaws-wp-wordpress-1 & Write a uploads.ini file into WordPress php environment to modify the upload limit
  - <img width="400" height="210" alt="image" src="https://github.com/user-attachments/assets/e400e4f1-da20-473f-a976-21ec1d98da2a" />
- Result: Reupload lifepaws-demo.wpress successfully
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/15b716ce-a487-4180-84ef-b8436eb2b9f3" />
  - <img width="400" height="206" alt="image" src="https://github.com/user-attachments/assets/c9e0f6fe-0b10-4574-aa3d-943d7ab7cd33" />

## Task4: Find the user intern_test and reset the password so you can log in

### Process:

- Go in the container lifepaws-wp-db-1 & Log in the mysql in the container
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/3a2f6052-41e6-4ba1-955f-2e96049c3102" />
- Switch current database to wordpress & Verify the intern_test user exists
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/78ec592e-ff97-40b1-aa30-47c91cfaf5cb" />
- Modify the password of user intern_test
  - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/843cac41-2327-4a0b-9b70-9303cd941af4" />
- Try to log in as user intern_test with new password & successfuly got into dashboard (path: /wp-admin)
- Error2: In user intern_test's dashboard, got a white screen and popped an authority error (forgot to screenshot this page):
  > Sorry, you are not allowed to access this page.
- Solution: Start to elevate user intern_test's permission
  - Step1: Go in the container and mysql & Ensure current database is wordpress
    - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/6005fb0a-2668-4db9-a7fa-a0eba716d241" />
  - Step2: Delete old authority configuration of user intern_test in wp_usermeta table & Set user intern_test to administrator and highest user_level
    - <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/0417d8cb-9573-47dc-bec9-6273e43c1c5b" />
- Result: Retry logging in as user intern_test with the password I set before & Got into dashboard as user intern_test successfully
  - <img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/a00edc31-a313-4b25-9a5b-77a1f17d4bea" />

## Task5: Document your steps and how you fixed any issues in /docs, or add screenshots of your solutions in /screenshots

- My steps and how I fixed any issues in /docs/Task-Notes.md
- Screenshots also put in /screenshots
- Any scripts or commands I used in /scripts
