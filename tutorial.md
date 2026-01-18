1. adım 1

```bash
openssl genrsa -out ca.key 2048
openssl req -x509 -new -nodes -key ca.key -sha256 -days 365 -out ca.crt  -addext "basicConstraints=critical,CA:TRUE" -addext "keyUsage=critical,keyCertSign,cRLSign" -addext "subjectKeyIdentifier=hash"
```

ikinci komutta common name soruluyor, ona ne yazdığımız önemli. `isnetai` yazdım

2. adım 2

```bash
openssl genrsa -out mongodb.key 2048
openssl req -new -key mongodb.key -out mongodb.csr -addext "subjectAltName=IP:192.168.1.21,DNS:localhost"
openssl x509 -req -in mongodb.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out mongodb.crt -days 365 -sha256 -extfile <(printf "subjectAltName=IP:192.168.1.21,DNS:localhost")
```

şifre koymamız isteniyor, test için `Test!123` koydum.

3. adım üç

```bash
cat mongodb.key mongodb.crt > mongodb.pem
```

