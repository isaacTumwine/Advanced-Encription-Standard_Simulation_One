
AES-256 Encryption & Decryption GUI in Python
A simple Python Tkinter application that allows users to encrypt and decrypt messages using AES-256 with password-based key derivation (PBKDF2). This tool provides both confidentiality and data integrity through AES in EAX mode.
Features
•	AES-256 Encryption using a password and random salt.
•	PBKDF2 Key Derivation ensures strong cryptographic keys from user passwords.
•	EAX Mode provides both encryption and authentication.
•	GUI built with Tkinter for ease of use.
•	Copy and paste messages easily for secure communication.
•	Displays encrypted metadata (salt, nonce, ciphertext, tag) in Base64 format.
•	Decryption verifies integrity; alerts users if password is incorrect or data is tampered.



Installation
1.	Clone this repository:
git clone https://github.com/yourusername/aes256-tkinter.git](https://github.com/isaacTumwine/Advanced-Encription-Standard_Simulation_One.git
cd aes256-tkinter

3.	Install required Python packages:
   
**pip install pycryptodome**

Note: pycryptodome provides the Crypto module used for AES and PBKDF2.

5.	Run the application:
python aes_gui.py




Usage
1.	Enter a password in the password field.
2.	Type the message you want to encrypt.
3.	Click Encrypt Message to generate the encrypted output.
4.	Copy the encrypted data or keep it in the text box.
5.	To decrypt, enter the same password and click Decrypt Message.
6.	If the password is correct and the data is intact, the original message will appear.
Code Structure


•	generate_key(password, salt) → Generates a 256-bit AES key using PBKDF2.

•	encrypt_message(password, message) → Encrypts the message and returns a dictionary with salt, nonce, ciphertext, and tag.

•	decrypt_message(password, encrypted_data) → Decrypts and verifies the encrypted data.

•	GUI components: password entry, message entry, encrypted metadata display, decrypted output, encrypt/decrypt buttons.

Security Notes
•	Never use weak passwords; PBKDF2 strengthens them but cannot compensate for very weak choices.

•	Always keep your encrypted metadata safe; losing the salt or nonce prevents decryption.

•	AES EAX mode ensures both confidentiality and integrity; tampered messages will fail decryption.



