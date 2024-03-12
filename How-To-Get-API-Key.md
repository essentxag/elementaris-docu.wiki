Contains the guidance to get an API key for the Elementaris Service. Please be aware that you first need to be onboarded by your customer before getting an API key.

# How to optain API Key to access Elementaris Service API

## Generate your GPG public key and send it to the Elementaris Support Team
In case you already got a GPG public key go to step 10.

### 1. Install GPG:

If you haven't already, you'll need to install GPG on your system. You can download and install GPG from the official GPG website or by using your system's package manager.

### 2. Generate a PGP Key Pair:
Open a command prompt or terminal and use the gpg command to generate a PGP key pair. You can use the following command in a bash shell: 

gpg --full-generate-key

This command will initiate the key generation process.

### 3. Select Key Type and Size:

You will be prompted to select the key type and size. Typically, you can choose the default (RSA and RSA) key type, which is widely supported. You can also choose the key size, we recoomend 2048 or 4096 bits for enhanced security.

### 4. Set Key Expiration (Optional):

You may be asked if you want to set an expiration date for your key. This is optional and depends on your preferences. If you set an expiration date, you'll need to renew your key in the future.

### 5. Enter Your Name and Email Address:

You'll be asked to enter your full name and an email address associated with your key. This information is used to identify the key's owner.

### 6. Create a Passphrase:

You'll need to create a passphrase to protect your private key. Make sure to use a strong and memorable passphrase. You'll need it to use your key.

### 7. Key Pair Generation:

GPG will then generate your PGP key pair. This process may take a few moments, especially if you chose a larger key size.

### 8. Key ID and Fingerprint:

After the key pair is generated, GPG will display your key's ID and fingerprint. Make sure to save this information as it's essential for sharing your public key with others.

### 9. Export Your Public Key:

To share your public key with others, you can export it using the following command:

gpg --armor --output my_public_key.asc --export your_email@example.com

Replace your_email@example.com with the email address you used when generating the key. The --armor option ensures the key is exported in an ASCII-armored format, which is easier to share.

Now you have your PGP public key (my_public_key.asc) that you can share with others. Your private key is stored securely on your system and should not be shared with anyone.

### 10. Send the public key to the Support Team

Send the public key file attached by e-mail to the Elementaris Support Team mail address which is stated in the onboarding letter. The Support Team will provide you the API Key encrypted by your public key.

### 11. Receive and decrpyt the API Key

Check your e-mail mailbox for the encrypted API Key and save the file in your system. Use this command for decryption:

gpg --decrypt encrypted_key.gpg

This will produce the original API Key which you can use now in the communication to the API. Keep the API Key always protected.