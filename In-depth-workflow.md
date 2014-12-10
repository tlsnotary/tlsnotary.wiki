TLSNotary workflow:

OR == AuditOR. 
EE == AuditEE.
FF == Firefox broser
PMS == TLS pre-master secret
MS == TLS master secret
EK == expanded keys
EPMS == RSA-encrypted PMS. Calculated jointly by OR&EE in such a way that neither learns the other's PMS half.  
N == website's RSA public key modulus
E == website's RSA public key exponent (always 65537)
AS == (audited site) the site for which we are performing the audit
RS == (reliable site) one of the hard-coded sites that is used to check EPMS for any zeroes in padding. If the site responds with a TLS alert during TLS handshake, EPMS is re-calculated by EE&OR until the site responds with no error.
P_hash == either P_md5 or P_sha1 - a value described in RFC 2246 5. HMAC and the pseudorandom function
TLS handshake terms:
CR == client random
SR == server random
CH == client hello
SH == server hello
CERT == certificate
CKE == client key exchange
CCS == change cipher spec
CF == client finished
SF == server finished

 OR and EE exchange their communication keys
 EE establishes a connection to OR and gives OR both N and E of RS
 EE navigates in FF to the page to be audited and presses the audit button
 FF addon sends the HTTP GET/POST headers/body and the AS's certificate to Python
 Python filters out the HTTP gzip header acc.to the config option
 
 Making sure that RSA-padded PMS has no zeroes in the padding:
 
 EE sends to RS a hard-coded CH with only AES ciphersuite and receives SH and CERT
 EE sends to OR both CR and SR for the RS
 OR responds with his RSA-encrypted half of PMS and P_hash used to derive MS
 EE creates EPMS and MS, then derives EK and finishes connection to RS by sending CKE,CCS and CF
 If RS return CCS then EPMS had no zeroes in padding, otherwise repeat the steps for EPMS calculation
 (maybe not repeat, because EE can do it on his own)
 
 The actual audit:
 
 EE sends to OR AS's N and E and OR responds with his RSA-encrypted half of PMS
 EE sends to AS CH and gets SH and CERT
 EE makes sure that CERT matches that certificate which Firefox provided earlier
 (this is because we dont know how to validate the certificate in Python but only Firefox can validate certificates)
 EE constructs CKE giving him all client handshake messages needed to work out the 12 byte verify_data for CF
 EE sends to OR CR, SR, P_hash for master secret, md5 and sha1 of all the handshake messages
 OR responds with P_hash for MS, P_hash for expanded keys (sans the server MAC key), P_hash for verify_data
 EE sends to AS CF and gets back CCS and SF
 EE sends to OR md5 and sha1 of all server handshake messages
 OR responds with P_hash for server verify_data and EE works out server verify_data and makes sure it is correct
 Note: EE cannot MAC-check SF, because server MAC key is secret at this point. EE will mac-check SF later after EE makes a commitment to server response.
 EE sends a request to AS and receives the response
 EE sends to OR a hash commitment for the response and OR releases P_hash for master secret
 EE now has the full MS and EK
 EE decrypts & checks MAC on SF
 EE decrypts & checks MAC on the server response
 EE's Firefox displays the decrypted page in the browser so that EE can be sure what data is being sent to OR (http headers are not shown for the sake of UX)
 EE uploads the sever response, P_hash for MS and IV for application data to a filelocker site and sends link to OR who downloads it
 (IV for app data is needed because the IV from EK is used for encrypting verify_data in CF. It is debatable whether we should send app.data IV as we do now or just send verify_data from CF)
 OR constructs the full MS and EK, decrypts the response and mac-checks it.
 OR makes sure that AS's N and E provided earlier by EE indeed belong to AS.
 
 
 
 
  

