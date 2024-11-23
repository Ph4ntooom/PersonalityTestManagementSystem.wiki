# Secure Personality Test and Score Management System Wiki  

## Introduction  
The **Secure Personality Test and Score Management System** is a console-based application written in **C** that enables users to log in, take personality tests, and securely store their scores. The system also ensures user privacy by masking password input and encrypting user credentials.  

This project helps demonstrate key concepts like user authentication, encryption, file handling, and building a simple console-based interface in C.

---

## Features  

### User Authentication  
- **Secure Login & Registration**:  
  Users can register for an account with a secure password and log in using their credentials.  
  - Passwords are encrypted and stored to ensure data protection.  
  - Password input is masked (displayed as `*`), ensuring privacy while typing.  

### Personality Test  
- **Interactive Quiz**:  
  The system presents users with personality questions based on a set of predefined traits.  
  - Users can answer multiple-choice questions to assess their personality.  
  - Test results (scores) are saved and can be accessed on future logins.  

### Score Management  
- **Save and Retrieve Scores**:  
  The scores are stored persistently and can be retrieved for every login.  
  - Users can track their progress over multiple sessions.  
  - Scores are saved to a file (e.g., `data.txt`) for long-term storage.  

### Password Encryption  
- **Secure Password Storage**:  
  All user passwords are stored using encryption algorithms to prevent unauthorized access.  
  - The system encrypts the password before saving it to the file.  
  - The encryption ensures the security of the stored password, even if the data file is accessed.  

### Two Versions  
- **With UI**:  
  This version includes a user-friendly text-based menu for navigating between actions such as login, taking the test, and viewing scores.  
- **Without UI**:  
  A simplified version without a UI, where the user interacts directly with the program using basic prompts.

---

## How to Use  

### Installation and Setup  

1. Clone the repository:  
   ```bash
   git clone https://github.com/yourusername/SecurePersonalityTest.git
   cd SecurePersonalityTest
   ```

2. Compile the program:  
   - For the version with the UI:  
     ```bash
     gcc -o PersonalityTest_UI "PersonalityTest UI.c" -lm
     ```
   - For the version without the UI:  
     ```bash
     gcc -o PersonalityTest PersonalityTest.c -lm
     ```

3. Run the program:  
   - With UI:  
     ```bash
     ./PersonalityTest_UI
     ```  
   - Without UI:  
     ```bash
     ./PersonalityTest
     ```

---

## File Structure  

The project consists of two main C files, each representing a version of the system:

- `PersonalityTest UI.c`:  
  Contains the code for the version with a text-based user interface. Includes functions to handle user login, password encryption, personality quiz, and score management, with a simple menu to guide the user.

- `PersonalityTest.c`:  
  A simplified version without the UI, directly asking the user to log in and take the test.

- `users.csv`:  
  A file used to store user credentials (passwords) and scores. The file is accessed to save and retrieve user information.  

---

## Code Overview  

### Main Program Flow  
1. **User Login**:  
   Users are prompted to log in by entering a username and password. If they do not have an account, they can register a new account. The password is encrypted before being saved.  
   
2. **Taking the Test**:  
   After successful login, users can proceed to the personality test. The program presents multiple-choice questions and records answers. The user's test score is calculated and stored.

3. **Score Retrieval**:  
   On subsequent logins, the program retrieves the user's previous test scores and displays them.  

4. **Password Masking**:  
   During login and registration, when users enter their password, the input is displayed as `*` to protect the user's privacy.

---

## Learning Insights  

This project provides valuable experience in the following areas:  
- **Password Security**: Implementing encryption to protect sensitive user data.  
- **Console Interface Design**: Building a simple and effective text-based UI for user interaction.  
- **File I/O**: Using file handling in C to persist user data and scores.  
- **Modular Programming**: Structuring the code into logical modules for easier maintenance and readability.  

---

## License  

This project is open-source and licensed under the [MIT License](https://opensource.org/licenses/MIT).

---

Feel free to contribute to the project or raise issues!