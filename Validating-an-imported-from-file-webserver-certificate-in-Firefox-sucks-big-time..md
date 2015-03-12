It was proposed that the auditee also passes the server cert to the auditor, in case where the auditor does not get the same cert in his browser to check the the pubkey (different geolocation may get different certificates from the webserver).
It turns out that FF has no straightforward functionality of importing a webserver certificate.


The Certificate Manager's Servers tab functions this way acc to a chat on mozilla.org's #security  
dveditz> when you import a cert Firefox thinks you're trying to import a root certificate  
dveditz> because we don't need to import server certs  
dveditz> and then that server cert won't have the CA=true bits internally so you won't be able to 
set trust bits on it


Because it becomes impossible to set the certificate as trusted even through API calls, FF will refuse to even begin validating the cert.


I thought that I could reuse the functionality of the Add Security Exception dialog where FF gets a cert from the server and tells you if it was verified ok.
What happens there is FF simply waits for a badCert-like exception from the underlying NSS socket to signal verification result which means that we cannot simply feed the certificate as a file but have to set up a webserver and feed the cert as part of a real TLS handshake. But then again we will not be able to finish the handshake because we dont know the server cert's privkey needed to send server_finished. It may be that NSS throws an exception as soon as TLS's Certificate message is processed which would work for our purposes but it requires inordinate amount of effort to understand how the code works and then it is risky to base TLSNotary's security on some flimsy uneducated assumption about how exactly NSS works.
