The goal here is to creaste such an encrypted PMS where neither party knows the other party's half of the plaintext.


1. Format of A and B byte-string.
 
Auditee chooses a 255-byte string A of this form:
(the sign | is a delimiter for easier visual perception)
 
02 | 103-byte-random-non-zero-paddingA | 102-zero-bytes | 000301 | 22-byte-secretA | 24-zero-bytes
 
Auditor chooses a 151-byte string B of this form: (because 104 leading bytes are zeroes)
 
102-byte-random-non-zero-paddingB | 000000 | 22-zero-bytes | 24-byte-secretB
The sum of A+B will look this way:
 
02 | 103random-nonzero-paddA | 102random-nonzero-paddB | 000301 | 22-byte-secretA | 24-byte-secretB
 
 
 
2. Performing RSA(A+B) securely using Paillier.
Let Auditee hold the Paillier private key and the Auditor hold the public key.
Enc() denotes Paillier encryption and Dec() denotes Paillier decryption.
 
We take advantage of the fact that 
RSA(A+B) = (A+B)^65537 mod N = (((((((((A+B)^4)^4)^4)^4)^4)^4)^4)^4) * (A+B) mod N
Omitting mod N for readability.
 
Step 1. Calculating (A+B)^4
 
(A+B)^4 = A^4 + A^3B + A^2B^2 + AB^3 + B^4
Terms:     1      2      3        4     5
 
Auditee passes Enc(A^3), Enc(A^2), Enc(A) and Auditor calculates Enc()-terms 2,3,4,5
and the Enc()-sum of those terms C = Enc(2)*Enc(3)*Enc(4)*Enc(5)
Auditor blinds the encrypted sum by adding the mask D and passes E = C*Enc(D)
Auditee decrypts E, chooses random K and sends plaintext F = Dec(E)+K back,
which Auditor unblinds (F-D) and gets G = Dec(C)+K mod N
Auditee keeps L = A^4-K. 
Adding K to E was necessary,to prevent Auditor from passing Enc(A) 
instead of C and then learning A after unblinding.
At the end of the step we end up with (A+B)^4 transformed into G+L.
 
Step 2. Repeat Step 1 another 7 times. 
Let the resulting values be called X and Y (for Auditee and Auditor)
 
Step 3. Calculating (X+Y)*(A+B)
 
(X+Y) * (A+B) = AX + AY + BX + BY
Terms:           1    2    3    4
 
Auditee passes Enc(A), Enc(X) and Auditor calculates Enc()-terms 2,3,4
and passes back the Enc()-sum of those terms H = Enc(2)*Enc(3)*Enc(4)
Auditee finds RSA(A+B)= Dec(H) + Term 1 mod N
 
 
3. Attack consideration.
 
3.1 Auditor-attacker.
Auditor cannot learn anything by providing rogue Enc() values due to adding random K.
3.2 Auditee-attacker.
Step 1. Even if he passes all Enc(0), he can't even learn B^4 due to blinding.
Step 3. If he passes all Enc(0), he can only learn BY. This doesnt pose a threat.
 
At the end end of the audit or when the server rejects PMS, Auditee must pass the private
key and parties must replay the calculation checking for possible foul play on the other party's side.



