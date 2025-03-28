### 🌈 설정 파일 관리 방식

`/etc/nginx/conf.d/` 경로 하위에 백엔드 서버의 설정 내용을 정리한 `conf`파일을 통해 `nginx.conf` 파일에 `include` 하는 방식으로 설계를 하였습니다.

***

**📌 sites-enabled 방식을 사용하지 않은 이유**

1. 공식 문서에서 conf.d를 이용한 설정을 권장하고 있음
2. sites-enabled 방식은 symlink 생성 작업이 별도로 필요하며, 사용하지 않는 경우 삭제 작업도 해야함.

***

### 🖼 conf 파일 작성 방식

1개의 conf 파일에 모든 설정을 작성하지 않고 카테고리**(정적 파일, API 호출, HTTPS)** 별로 분리해서 작성하고 각각의 파일들을 `include` 하는 방식을 사용했습니다. **이렇게 함으로써 구조가 더욱 명확해지고, 유지 보수를 보다 수월하게 할 수 있습니다.**

1. **static.conf : Vue.js를 통해 빌드된 dist 하위 정적 파일 제공**
    
    ```
    server {
        server_name search-info.n-e.kr;
        server_tokens off;
        
        root /var/www/dist;
        index index.html;
    
        location = / {
            try_files $uri /index.html;
        }
    
        location = /favicon.ico {
            log_not_found off;
            access_log off;
        }
        
        error_page 429 /429.html;
        location = /429.html {
            root /usr/share/nginx/html;
        }
    }
    ```
    
    - **백엔드(WAS)는 API 요청만 처리**하도록 분리하여, **백엔드 서버(WAS)의 리소스를 정적 파일 처리에 낭비하지 않으므로, 서버 비용 절감 및 응답 속도 향상**
    
    ---
    
2. **api.conf : API 요청 제한 및 백엔드 프록시 설정**
    
    ```
    limit_req_zone $binary_remote_addr zone=mylimit:10m rate=3r/s;
    
    server {
        server_name search-info.n-e.kr;
        **# server.forward-headers-strategy=native 설정을 해야** proxy_set_header **식별 가능**
        
    	    **# 기본 RestAPI**
          location ^~ /api/ {
    	      proxy_pass http://localhost:8083;
    	      proxy_set_header Host $host;
    	      proxy_set_header X-Real-IP $remote_addr;
    	      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    	      proxy_set_header X-Forwarded-Proto $scheme;
    		  }
    			
    			**# SSE 통신을 위한 API**  
    		  location = /api/sse/connect {
    		    proxy_pass http://localhost:8083;
    		    proxy_buffering off;
    		    proxy_set_header Host $host;
    		    proxy_set_header X-Real-IP $remote_addr;
    		    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    		    proxy_set_header X-Forwarded-Proto $scheme;
    			}
    			
    	    **# 해당 API에 대해 IP당 호출 수 제한**
    	    location = /api/v1/webs { 
            proxy_pass http://{백엔드 서버 도메인}:8083;
            limit_req zone=mylimit;
            limit_req_status 429;
            proxy_set_header Host $host;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
    ```
    
    - /api/v1/webs 해당 API 요청에 대해 `mylimit` (IP별 요청 횟수 제한)를 적용시키고 만약 제한 초과 시 429 HTTP 상태 코드 반환
    
    ---
    
3. **https.conf : Certbot SSL 인증서 적용 및 HTTPS 리디렉션**
    
    ```
    server {
        listen 80;
        listen [::]:80;
        server_name search-info.n-e.kr;
    
        # $host : 도메인 이름
        # $request_uri : 클라이언트가 요청한 전체 URI
        return 301 https://$host$request_uri;
    }
    server {
        listen [::]:443 ssl;
        listen 443 ssl;
        server_name search-info.n-e.kr;
    
        ssl_certificate /etc/letsencrypt/live/search-info.n-e.kr/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/search-info.n-e.kr/privkey.pem;
        include /etc/letsencrypt/options-ssl-nginx.conf;
        ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
    }
    ```

    ---
    
4. **lb.conf : upstream블럭에 가중치를 기반으로 로드밸런서 기능 정의**

```
http {
    upstream search-info-server {
        server search-info.n-e.kr weight=10;  # 기본 서버 (기본 가중치 높음)
        server 43.201.73.11:8083 weight=0; # 백업 서버 (기본적으로 트래픽 없음)
    }

    server {
        listen 80;

        location / {
            proxy_pass http://search-info-server;
			      proxy_set_header Host $host;
			      proxy_set_header X-Real-IP $remote_addr;
			      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			      proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```
    

