## 1. Create a private key
Create a 2048-bit RSA key pair protected with AES256:
```
openssl genrsa -aes256 -out nucleotid-dev.key 2048
openssl rsa -in nucleotid-dev.key -pubout -out nucleotid-dev.pub
```

To get the private key in plain text, use:
```
openssl rsa -in nucleotid-dev.key -check
```

Store the keyfile `nucleotid-dev.key` with mode `600` in a safe place.

## 2. Create a self-signed X509 certificate
In production we would create a Certificate Signing Request (CSR), so that our identity and keypair is signed by a CA. But for development we're good to sign our own X509 certificates directly:
```
openssl req -new -x509 -days 365 -key nucleotid-dev.key -out nucleotid-cert.crt
```