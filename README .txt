
AES Encryption Implementation: CBC and CTR Modes

	A C++ implementation of AES encryption/decryption using both CBC (Cipher Block Chaining) and CTR (Counter) modes.


Project Overview :

This project implements AES encryption and decryption for both CBC and CTR modes using the Crypto++ library. It demonstrates the differences between block cipher modes, including their encryption/decryption behavior and avalanche effects.

Features :

- CBC Mode**: Cipher Block Chaining encryption/decryption
- CTR Mode**: Counter mode encryption/decryption
- File-based I/O: Encrypt and decrypt files
- Key Management: Support for 128-bit AES keys
- Avalanche Effect Analysis: Comparison of byte changes between modes


Key Findings :

Avalanche Effect Analysis:
- CBC Mode: 32 bytes different (MSG1 vs MSG2), 16 bytes different (MSG1 vs MSG3)
- CTR Mode: 2 bytes different (MSG1 vs MSG2), 1 byte different (MSG1 vs MSG3)

Technologies Used :

- C++
- Crypto++ Library
- AES-128 Encryption
- File I/O Operations

Course:

CEG 6750 - Information Security (Wright State University)



FILES SUBMITTED:
  aes_encode_CBC_SP2026.cpp  (Task 1 - encoder)
  aes_decode_CBC_SP2026.cpp  (Task 1 - decoder)
  aes_encode_CTR_SP2026.cpp  (Task 2 - encoder)
  aes_decode_CTR_SP2026.cpp  (Task 2 - decoder)

STEP 1: Setting up compiler alias (run every time you log into fry)

alias cryptog++='srun singularity exec /home/containers/cryptopp.sif g++'

STEP 2: Compile 

cryptog++ aes_encode_CBC_SP2026.cpp -lcryptopp -o aes_enc_cbc
cryptog++ aes_decode_CBC_SP2026.cpp -lcryptopp -o aes_dec_cbc
cryptog++ aes_encode_CTR_SP2026.cpp -lcryptopp -o aes_enc_ctr
cryptog++ aes_decode_CTR_SP2026.cpp -lcryptopp -o aes_dec_ctr

STEP 3: TASK 1 - CBC Encrypt

./aes_enc_cbc MSG1 MSG1.e mysecretkey12345
./aes_enc_cbc MSG2 MSG2.e mysecretkey12345
./aes_enc_cbc MSG3 MSG3.e mysecretkey12345
./aes_enc_cbc text1 text1.e mysecretkey12345

STEP 4: TASK 1 - CBC Decrypt 

./aes_dec_cbc MSG1.e MSG1.d mysecretkey12345
./aes_dec_cbc MSG2.e MSG2.d mysecretkey12345
./aes_dec_cbc MSG3.e MSG3.d mysecretkey12345
./aes_dec_cbc text1.e text1.d mysecretkey12345

STEP 5: Verifing decryption

diff MSG1 MSG1.d
diff MSG2 MSG2.d
diff MSG3 MSG3.d
diff text1 text1.d

STEP 6: View encrypted bytes

od -b MSG1.e
od -b MSG2.e
od -b MSG3.e

STEP 7: Count differing bytes (avalanche effect)

cmp -l MSG1.e MSG2.e | wc -l
cmp -l MSG1.e MSG3.e | wc -l


STEP 8:  CTR Encrypt

./aes_enc_ctr MSG1 MSG1.ee mysecretkey12345
./aes_enc_ctr MSG2 MSG2.ee mysecretkey12345
./aes_enc_ctr MSG3 MSG3.ee mysecretkey12345
./aes_enc_ctr text1 text1.ee mysecretkey12345

STEP 9: CTR Decrypt 

./aes_dec_ctr MSG1.ee MSG1.dd mysecretkey12345
./aes_dec_ctr MSG2.ee MSG2.dd mysecretkey12345
./aes_dec_ctr MSG3.ee MSG3.dd mysecretkey12345
./aes_dec_ctr text1.ee text1.dd mysecretkey12345

 STEP 10: Verify CTR decryption

diff MSG1 MSG1.dd
diff MSG2 MSG2.dd
diff MSG3 MSG3.dd
diff text1 text1.dd

STEP 11: CTR avalanche effect 

od -b MSG1.ee
od -b MSG2.ee
od -b MSG3.ee

cmp -l MSG1.ee MSG2.ee | wc -l
cmp -l MSG1.ee MSG3.ee | wc -l
