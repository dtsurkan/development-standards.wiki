### Need:
* scr
* key

### Process:

1. `openssl x509 -inform PEM -in serverCer.crt > public.pem` 
2. `openssl pkcs12 -export -inkey server.key -in public.pem -out iphone_dev.p12`