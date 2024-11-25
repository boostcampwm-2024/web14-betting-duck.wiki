# SSL 인증서 발급 및 적용

## Certbot 인증서 발급

1. **Certbot 설치(Mac)**
    
    ```bash
    brew install certbot
    ```
    
2. **인증서 발급**
    
    ```bash
    sudo certbot certonly --manual
    ```
    
    **결과**
    
    ```bash
    Saving debug log to /var/log/letsencrypt/letsencrypt.log
    Please enter the domain name(s) you would like on your certificate (comma and/or
    space separated) (Enter 'c' to cancel): dev-betting.duckdns.org
    Requesting a certificate for dev-betting.duckdns.org
    
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Create a file containing just this data:
    
    u4431gK_ICDk2hiJVrg8oH2Hwv5sCYGYqRtWw9MxnBY.Vu9EJpbuPEohJWk5mP69zLWg93TRm6xj8fSlsfVSMOE
    
    And make it available on your web server at this URL:
    
    http://dev-betting.duckdns.org/.well-known/acme-challenge/u4431gK_ICDk2hiJVrg8oH2Hwv5sCYGYqRtWw9MxnBY
    
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Press Enter to Continue
    
    Successfully received certificate.
    Certificate is saved at: /etc/letsencrypt/live/dev-betting.duckdns.org/fullchain.pem
    Key is saved at:         /etc/letsencrypt/live/dev-betting.duckdns.org/privkey.pem
    This certificate expires on 2025-02-23.
    These files will be updated when the certificate renews.
    
    NEXT STEPS:
    - This certificate will not be renewed automatically. Autorenewal of --manual certificates requires the use of an authentication hook script (--manual-auth-hook) but one was not provided. To renew this certificate, repeat this same certbot command before the certificate's expiry date.
    
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    If you like Certbot, please consider supporting our work by:
     * Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
     * Donating to EFF:                    https://eff.org/donate-le
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    ```
    
    `/etc/letsencrypt/live/dev-betting.duckdns.org/` 경로에 인증 파일이 생성된 것을 알 수 있다.
    
    **주의**
    
    ```bash
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    Create a file containing just this data:
    
    u4431gK_ICDk2hiJVrg8oH2Hwv5sCYGYqRtWw9MxnBY.Vu9EJpbuPEohJWk5mP69zLWg93TRm6xj8fSlsfVSMOE
    
    And make it available on your web server at this URL:
    
    http://dev-betting.duckdns.org/.well-known/acme-challenge/u4431gK_ICDk2hiJVrg8oH2Hwv5sCYGYqRtWw9MxnBY
    
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    ```
    
    위의 부분에 나오듯이 [`http://dev-betting.duckdns.org/.well-known/acme-challenge/u4431gK_ICDk2hiJVrg8oH2Hwv5sCYGYqRtWw9MxnBY`](http://dev-betting.duckdns.org/.well-known/acme-challenge/u4431gK_ICDk2hiJVrg8oH2Hwv5sCYGYqRtWw9MxnBY) 에서 `u4431gK_ICDk2hiJVrg8oH2Hwv5sCYGYqRtWw9MxnBY.Vu9EJpbuPEohJWk5mP69zLWg93TRm6xj8fSlsfVSMOE` 파일 내용이 서빙될 수 있도록 해야한다.
    

## Nginx SSL 적용

```bash
 server {
        listen 443 ssl;
        server_name dev-betting.duckdns.org;

        ssl_certificate /ssl/fullchain.pem;
        ssl_certificate_key /ssl/privkey.pem;
        ssl_ciphers 'EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH';
        ssl_prefer_server_ciphers on;
        ssl_protocols TLSv1.2 TLSv1.3;
 }
```

위와 같이 `fullchain.pem`, `privkey.pem`을 지정해주면 된다.

**참고**

```bash
scp -i {pem 경로} {복사할 파일} {서버 유저이름}@{서버 주소}:{서버 경로}
```

`scp` 명령으로 ssh를 이용하여 pem과 같은 파일을 서버로 복사할 수 있다.

**주의**

ssl인증을 통한 https 통신을 위해서는 443 포트 개방이 필요하다.

서버 방화벽 뿐만 아니라 docker 포트도 개방하는 것을 잊지 말자..