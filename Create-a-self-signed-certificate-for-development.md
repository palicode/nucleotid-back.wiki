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
openssl req -new -x509 -days 365 -key nucleotid-dev.key -out nucleotid-dev.crt
```

## 3. Create an unprotected private key file
```
openssl rsa -in nucleotid-dev.key -check -out nucleotid-dev-open.key
```
Set file permissions to `600`.

## 4. Configure SSL server
Move `nucleotid-dev-open.key` and `nucleotid-dev.crt` to `info/`. Then set `https` options in `src/server`:
```JavaScript
const ssl_options = {
  key: fs.readFileSync('info/nucleotid-dev-open.key'),
  cert: fs.readFileSync('info/nucleotid-dev.crt')
};
var server = https.createServer(ssl_options,https_app);
```