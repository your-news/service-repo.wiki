# Data Bulk Insert Loader - SSL certificate 오류 해결

## 오류 상황
 Elasticsearch 서버에 SSL/TLS 보안 설정을 마무리하고 난 후 데이터를 넣으려고 시도했으나 다음과 같은 오류 발생

![image](https://user-images.githubusercontent.com/84966961/192759067-c5f600bf-545f-4394-812f-34421678a81c.png)

```
  File "C:\Users\ldu\AppData\Local\Programs\Python\Python39\lib\ssl.py", line 501, in wrap_socket
    return self.sslsocket_class._create(
  File "C:\Users\ldu\AppData\Local\Programs\Python\Python39\lib\ssl.py", line 1041, in _create
    self.do_handshake()
  File "C:\Users\ldu\AppData\Local\Programs\Python\Python39\lib\ssl.py", line 1310, in do_handshake
    self._sslobj.do_handshake()
ssl.SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self signed certificate in certificate chain (_ssl.c:1129)
```

## 원인

 SSL/TLS는 서버의 인증서를 받아 검증하고, 검증이 통과한 이 후 통신이 가능하게 되는데 그 전에 SSL 인증이 실패한 경우인 것으로 추정된다. 구글링을 해보니 서버의 인증서를 올바르게 검증하지 못하는 상황이 발생할 경우에 발생한다고 하는데, 현 환경에서는 **공식적으로 신뢰되는 인증기관**에서 인증서를 받아 사용하는 것이 아니고 직접 elasticsearch의 툴을 사용하여 CA 인증서를 발급받아 사용하기 때문에 python에서 문제가 생긴 것으로 파악했다.

## 해결 방법

 파이썬에서는 이를 라이브러리로 해결할 수 있다. 직접 SSL/TLS 서버의 ROOT 인증서를 전달 받아 직접 클라이언트 코드에 신뢰한다는 설정을 해주면 된다.