In this project, I completed the following objectives:
- Created python files to simulate a ransomware scenario:
  - Created a ransomware python file
  - Created a python file to decrypt they key used to encrypt victim files
  - db03(MariaDB Database)
- Configured MariaDB on db01, db02, and db03
- Configured the database servers as a galera cluster
- Created a Simple PHP Web Application that interacts with the databases

# Ransomware
## The Process
Three python files were used in this project. The ransomware file is called zamsomware.py, the key decryptor is called key_decrypt.py, and the file decryptor is is called. The process of file encryption and decryption is as follows:

1. The victim downloads the ransomware file and the attacker's public key.
2. The victim runs the ransomware file
3. The ransomware generates a symmetric key to encrypt the victim's files, and then encrypts the symmetric key so the victim can't decrypt the files.
4. The victim pays the ransom and send the encrypted symmetric key to the Attacker
5. The attacker decrypts the symmetric key
6. The attacker gives the victim the decrypted symmetric key and the file used to decrypt the files
7. The victim runs the file decryption file and their files are decrypted.

## Creating zamsomware.py
The zamzomware.py file is the ransomware in this scenario. The python script generates a random symmetric key in memory that is then used to encrypt file that have a .zam file extension. Encrypted files are given a .getrekt file extension. Then, the symmetric key is encrypted using the attacker's public key and they encrypted symmetric key is stored as a file. Lastly, I have my ransomware remove the attacker's public key from the system, since it is no longer needed.

The code used in zamsomware.py can be found [here](https://github.com/Zacham17/my-tech-journal/blob/master/SEC440/project4/zamsomware.py).

## Creating key_decrypt.py
The key_decrypt.py file is only used on the attacker system. When they victim sends the encrypted symmetric key to the attacker, this file is used to decrypt the symmetric key so that the victim can use it to decrypt their files. The key_decrypt.py file decrypts the symmetric key by using the attacker's private key(since it was encrypted using the attacker's public key). The decrypted symmetric key is output as a file.

The code used in key_decrypt.py can be found [here](https://github.com/Zacham17/my-tech-journal/blob/master/SEC440/project4/key_decrypt.py).

## Creating file_decrypt.py
The file_decrypt.py file decrypts the victims encrypted files. It uses the decrypted symmetric key to decrypt files with the ".getrekt" extension(which is the file extension given to the encrypted files). In order for this file to run, the decrypted symmetric key must be present. Once it runs, the files are decrypted.

The code used in file_decrypt.py can be found [here](https://github.com/Zacham17/my-tech-journal/blob/master/SEC440/project4/file_decrypt.py)
