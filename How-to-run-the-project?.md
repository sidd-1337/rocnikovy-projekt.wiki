Sure, here’s a more polished and professional version of your GitHub wiki page, focusing on style rather than the text itself.

---

### Installation Requirements

To run the backend and frontend (main branches), you need to install:

- **Node.js** [Download Node.js](https://nodejs.org/en) (recommended v20.13.1)
- **MongoDB** [Download MongoDB](https://www.mongodb.com/try/download/community) (recommended v7.0.9) and **MongoDB Compass** (recommended v1.43.0)
- **Java JDK 17 or above** [Download JDK](https://openjdk.org/projects/jdk/)

---

### Recommended IDE

We recommend using **IntelliJ IDEA**. If not installed, refer to [IntelliJ IDEA](https://www.jetbrains.com/idea/) for a 30-day free trial.

1. **Download** according to your system.
2. **Install** and select **.groovy** and **.java** when prompted.
3. **Proceed with the installation** by following the steps below:

   ![IntelliJ Installation](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/2058d3e4-a714-487a-9903-89206fe7fc0f)

   - If **Git** is not installed on your PC, click on **"Download and install"**:
   
     ![Download and Install Git](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/4ea17794-9e7e-4307-a1bb-49f73e30b63d)

---

### Cloning Repositories

Clone the two repositories:

- **Backend:** [Clone Backend](https://github.com/sidd-1337/rocnikovy-projekt)
- **Frontend:** [Clone Frontend](https://github.com/sidd-1337/timetabemakertest)

Continue in the previous window or:

1. **In IntelliJ**, click on **"Main menu"**:
   
   ![Main Menu](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/a229cfab-008a-40f9-a2e1-ad367630dd3e)

2. Go to **"File -> New -> Project from Version Control"**:
   
   ![Project from Version Control](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/b51fb7bc-2e03-47cd-82b7-407b0293c683)

3. Enter the repository **URL** and set the **directory** to your preference, then click on **"Clone"**:
   
   ![Clone Repository](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/7361eca0-515a-4be9-acc3-69ebae0f9f59)

4. Click on **"Trust Project"**:
   
   ![Trust Project](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/61cfa3d7-4a39-44b6-9ad0-151af3892244)

5. Click on **"New window"**:
   
   ![New Window](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/a7c168e5-7dfb-4d34-9413-7119a7ef72df)

6. Wait for everything to load and install all dependencies if prompted by running **`npm install`**:

   ![NPM Install](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/0013d99a-6b79-4eca-81d1-831a581a18c6)

---

### MongoDB Installation

For the backend, you need to install MongoDB and MongoDB Compass:

1. **Install MongoDB** (recommended v7.0.9) and **MongoDB Compass** (recommended v1.43.0):
   
   ![Install MongoDB](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/fd87069d-f395-483c-9bda-911b1d3e7381)

2. **Install MongoDB Compass**:
   
   ![Install MongoDB Compass](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/c5da25cf-2df5-4663-888c-f76e48b0584f)

3. Open **MongoDB Compass** and click on **"Connect"**:
   
   ![Connect MongoDB Compass](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/63584fe6-3f9e-4807-8558-157ec60d76ba)

---

### Troubleshooting Backend Issues

If you encounter issues running the backend:

1. Go to **"Main menu"**:
   
   ![Main Menu](https://github.com/sidd-1337/rocnikovy-projekt/assets/78906039/733deec4-e6f8-4cb2-97f2-6f75ac425179)

2. Navigate to **"File" -> "Project Structure"** (shortcut: `ctrl+alt+shift+s`):
   
   ![Project Structure](https://github.com/sidd-1337/rocnikovy-projekt/assets/78906039/ff3f01ae-31f2-42ca-9147-9b54c84ee03c)

3. Click on the **"+" icon** and choose to **Download JDK** (easiest option), or add your downloaded JDK:
   
   ![Download JDK](https://github.com/sidd-1337/rocnikovy-projekt/assets/78906039/2594379c-d1b3-43a0-81ac-59c327365acc)

4. If issues persist, go to **"Edit Configuration"**:
   
   ![Edit Configuration](https://github.com/sidd-1337/rocnikovy-projekt/assets/78906039/da14f2d4-af32-4818-ad23-781bf84c864c)

5. Add a new configuration:
   
   ![Add Configuration](https://github.com/sidd-1337/rocnikovy-projekt/assets/78906039/126eff08-774d-42e8-94af-922b2397fca1)

6. In **Build and Run**, choose your new JDK (17 or above), `-cp Backend1.main`:
   
   ![Build and Run](https://github.com/sidd-1337/rocnikovy-projekt/assets/78906039/0f4f8b4b-1ca1-4328-a1b6-df73b4b5f9e8)

7. For the main class, click on the button on the right side to search for the class:
   
   ![Main Class Search](https://github.com/sidd-1337/rocnikovy-projekt/assets/78906039/99ced042-ac9b-4002-a981-98804068ea75)

   If not found automatically, locate it in `src/main/java/com.example.backend1`:
   
   ![Locate Main Class](https://github.com/sidd-1337/rocnikovy-projekt/assets/78906039/c2422341-5d0b-48ba-8468-933518bf28e3)

8. Run the backend:
   
   ![Run Backend](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/b96bd137-665c-4de9-b09b-0808898086cf)

9. To prevent duplications, comment out the code in `Backend1Application.java`:
   
   ![Comment Code](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/2e2e75e9-69ad-4e29-bc49-645a771a5ea0)

---

### Running the Frontend

1. Install **Node.js** [Download Node.js](https://nodejs.org/en) (recommended v20.13.1).
2. Restart your PC.
3. Run the frontend by clicking on **"npm start"** in the README file:

   ![NPM Start](https://github.com/sidd-1337/rocnikovy-projekt/assets/91762667/9e8d85ed-db5a-4676-89c8-724720b8fdb8)

---

### Running Backend and Frontend

Make sure to have both backend and frontend (main branch) running.

---
