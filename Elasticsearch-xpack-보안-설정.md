
# Elasticsearch xpack 보안 설정

 7.1 이전의 버전에서는 보안 기능이 유료 라이센스를 통해 사용했어야 하기에 무료로 사용하려면 별도로 보안이 적용된 프록시를 구축하거나 네트워크 정책 등을 이용해 접근을 제어해야 했었다. 하지만, 프로젝트에서 사용하는 7.10.1 버전과 같이 6.8, 7.1 버전 이후 부터는 무료로 제공되는 베이직 라이센스에서 보안기능을 사용할 수 있다.

 xpack 보안 기능 설정을 사용하기 위해 Elasticsearch server에서 `config/elasticsearch.yml`파일을 vi모드로 켜 `xpack.security.enabled: true`로 설정해주도록 하자.

![](https://i.imgur.com/5DLXOHp.png)

8.x 버전 대에서는 사진과 같이 나오지 않고 기본적으로 보안 설정이 켜져있으므로 `elasticsearch.yml` 파일이 다를 수 있다.

## 인증서

 전송 계층 통신에서 사용할 인증서를 만드는 과정이다. elasticsearch는 자체 인증서 생성용 도구를 제공하므로 `elasticsearch-certutil`을 사용하여 CA(Certificate Authority) 인증서를 만들도록 하자.
 
 > CA란?
 > CA(Certificate Authority)는 인증서를 생성하고 관리하는 기관이다. 
 > 인증 기관에서 만든 인증서를 사용할 수도 있지만, 현재 과정처럼 별도의 인증서를 직접 생성하여 노드간, 노드-키바나, 노드-브라우저간 통신에 사용할 수 있다.

### `bin/elasticsearch-certutil` 사용하여 인증서 생성

 이제 bin 디렉토리 내부의 `elasticsearch-certutil`을 사용하요 인증서를 생성해보자. 명령어는 다음과 같다.
 
```
bin/elasticsearch-certutil ca
```

 먼저 명령어를 입력하면 인증서 파일 이름을 요구한다. 설정을 안하게 되면 `elastic-stack-ca.p12`라는 파일 이름으로 만들어지게 된다. 본인은 `yournews` 프로젝트 ELK 스택에 사용할 인증서이므로 다음 사진과 같이 이름을 지어주었다. 그 다음으로는 인증서의 비밀번호를 입력하게 된다. 입력하는 비밀번호는 표시되지 않으며 이 비밀번호를 통해 각 노드와 애플리케이션에서 보안을 활성화할 것이므로 반드시 기억해두자. 공부 중이라면 편의상 `1234`로 설정하여 분실을 방지하자.

![](https://i.imgur.com/E3Pnr5Y.png)


### 노드 별 인증서 발급

 CA 인증서가 생성되었으니 각 노드와 통신하기 위한 노드별 인증서를 발급받도록 하자.
 
 현재 프로젝트는 마스터 노드 1개, 데이터 노드 2개, 키바나 1개로 총 4번의 작업이 필요하다.

 인증서 발급 명령어는 다음과 같다.
 
```
bin/elasticsearch-certutil cert --ca [발급받은 CA 인증서 파일명].p12
```

 먼저, CA 인증서 비밀번호를 확인한다. 그 다음 원하는 아웃풋 파일명을 입력하며 마지막으로 이 인증서에 대한 비밀번호를 입력하게 되면 파일이 작성되게 된다. 비밀번호의 경우 입력을 원하지 않는다면 빈 상태로 enter를 눌러 넘기면 된다.

![](https://i.imgur.com/VD9CKLc.png)
 
 본인은 각각 `es01.p12`, `es02.p12`, `es03.p12`, `kibana.p12`로 파일을 명명하여 4번 반복해주었다.

![](https://i.imgur.com/rKAQo83.png)

 한 개의 CA를 사용해 4개를 만들어 줌으로서 서로 신뢰할 수 있는 인증을 진행할 수 있도록 설정해준 것이다.

### 적절한 위치로 인증서 이동

 이제 인증서들을 사용할 node와 kibana로 옴겨주어야 할 것이다. elasticsearch는 처음 만들었던 CA 인증서도 함께 넣어주어야 하지만, kibana는 필요하지 않다.
 
 본인은 `config` 디렉토리 내부에 `certs`라는 디렉토리를 만들어 각각 보관을 해주었다.
 
 ![](https://i.imgur.com/NunbTKj.png)

 위 사진은 server1에 존재하는 master node, data node, kibana에 각각 파일을 이동해준 모습이다.
 
 만약 클러스터를 한 서버에서 구성해주었다면 위처럼 해야하며 `yournews` 프로젝트처럼 여러 개의 서버를 사용하고 있다면 각 서버의 디렉토리 위치에 놓아야 할 것이다.

## HTTP 암호화용 인증서 생성
 
 엘라스틱서치는 HTTP 보안 기능을 강화하기 위한 생성 툴도 제공한다. 첫번째 node에서 생성할 것이다.
 
 명령어는 다음과 같다.
 
 ```
 bin/elasticsearch-certutil http
 ```
 
 실행하게 되면 여러 설정을 해야한다.
 
 ### CSR 사용 여부
 
 첫번째로 인증서 서명 요청(CSR - Certificate Signing Request)을 생성할지 여부를 선택하게 된다.
 
 ![](https://i.imgur.com/eap9vS5.png)

 CSR은 인증 기관을 통해 인증서를 발급받을 때 필요하며, 현재는 위의 [첫번째 과정(인증서 생성)](https://hackmd.io/83v0FQeQQZmSlSNW3NDXig#%EC%9D%B8%EC%A6%9D%EC%84%9C)에서처럼 직접 생성한 인증서를 사용하므로 `N`을 선택하면 된다.
 
 ### CA 인증서 사용 여부
 
 두번째로는 기존에 가지고 있던 CA 인증서를 사용할지에 대한 여부를 묻는다. 우리는 우리가 만든 CA 인증서를 사용할 것이므로 `y`를 선택한다. 
 
 ![](https://i.imgur.com/lgG5S21.png)
 
 이 후 CA 인증서의 경로를 물어보게 되는데. 현재 노드의 `config/`를 기준으로 상대경로를 적어주면 된다. 우리는 `config/cert/` 디렉토리에 CA 인증서를 배치해두었으므로 `certs/yournews-es-stack-ca.p12`를 입력해 주면 된다.
 
 ![](https://i.imgur.com/n3Y1EGg.png)

 입력해주고 나면 해당 인증서의 비밀번호를 확인차 묻는다. 입력하고 enter 클릭.
 
 ![](https://i.imgur.com/dIwbSAD.png)

 
### 인증서 유효기간 설정

 다음으로는 인증서의 유효기간을 설정해줄 수 있다. 기본값이 5년이므로 빈 값을 입력하면 기본값 설정이 된다. 본인도 5년으로 설정해주겠다.
 
 ![](https://i.imgur.com/C2w8bDf.png)

### 노드 별 인증서 설정 여부

 다음 설정은 노드별 인증서를 설정할지 여부를 선택하게 된다. 이 때 `y`를 선택하게 되면 다음 설정들을 필요한 노드 수만큼 반복하게 된다. 편의를 위해 `N`을 선택한다.
 
 > 이 설정은 조직의 보안 정책에 따라 결정된다.

![](https://i.imgur.com/PYoHQRa.png)

### 호스트 네임 설정

 다음 설정은 호스트 네임을 입력한다.

![](https://i.imgur.com/ubAKZcL.png)

![](https://i.imgur.com/hzg9FrH.png)

![](https://i.imgur.com/ooEh1GI.png)

![](https://i.imgur.com/npZsuDP.png)


### ip 설정

다음 설정은 ip 설정

![](https://i.imgur.com/bzCTawF.png)

![](https://i.imgur.com/3fp6wVm.png)

![](https://i.imgur.com/dOobIe4.png)


### 다른 인증 옵션 확인

앞서 입력한 옵션들을 변경하고 싶을 때 y를 그렇지 않다면 N을 입력해주면된다.

![](https://i.imgur.com/8ydW4u5.png)

![](https://i.imgur.com/h3nD4Qv.png)


### 비밀번호 설정

인증서에서 사용할 암호를 입력하면 된다.

![](https://i.imgur.com/0hWIdyr.png)


### 최종 파일 경로 입력

 이제 결과 파일이 위치할 경로를 입력하는 단계이다. 빈 값을 넣게 되면 기본 경로에 위치되게 된다. 본인은 다음과 같이 elastic 디렉토리에 위치시켰다. 

![](https://i.imgur.com/vicBJB7.png)

![](https://i.imgur.com/0zpbREu.png)

### HTTP 인증서 zip 파일 압축 해제

생성되는 파일은 zip파일이 생성될 것이며 이 파일을 압축해제하면 된다.

```
unzip elasticsearch-ssl-http.zip -d ./elasticsearch-ssl-http
```
> unzip 툴이 없다면 아래처럼 패키지 매니저를 통해 설치하도록 하자. 친절하게 ubuntu는 우리가 해야할 일들을 알려주고 있다.

![](https://i.imgur.com/upA6ltS.png)

 압축 해제를 하면 HTTP 인증서 파일들을 확인할 수 있다.
 
![](https://i.imgur.com/AL0EDUF.png)

### 인증서 위치 설정

 `elasticsearch/http.p12` 파일은 각 node 디렉토리 `config/cert/` 밑으로, `kibana/elasticsearch-ca.pem` 파일은 키바나 디렉토리 `config/cert/` 밑으로 복사해주자.

![](https://i.imgur.com/ez7mnDA.png)

## 노드 간 통신 암호화 - TLS 설정

 이제 전송 계층 보안(TLS - Transport Layer Security)을 설정할 차례이다. 클러스터 내에서 노드 간에 통신을 인증서를 통해 암호화함으로써 데이터 유출이나 클러스터에 임의의 노드가 가입되는 상황을 방지할 수 있다. 가장 기본적인 보안 기능이다.
 
 각 노드의 `elasticsearch.yml` 파일에 다음과 같은 설정들을 추가하자. 다음부터의 과정은 모든 노드에서 상황에 맞게 모두 해주어야 한다.
 
 ```
 xpack.security.transport.ssl.enabled: true
 xpack.security.transport.ssl.verification_mode: certificate
 xpack.security.transport.ssl.keystore.path: certs/es01.p12
 xpack.security.transport.ssl.truststore.path: certs/es01.p12
 ```

 앞 첫단계에서 설정했던 `xpack.security.enabled` 옵션과 새로 설정한 옵션들이 보인다.

![](https://i.imgur.com/tFygXpG.png)

![](https://i.imgur.com/rj1BsOk.png)

![](https://i.imgur.com/O7J5a2S.png)


### TLS 옵션

#### enabled

전송 계층 보안 활성화 여부를 설정한다. true/false

#### verification_mode: certificate

verfication_mode는 인증서 검증 방식을 선택하는 옵션이다. 선택할 수 있는 옵션은 `full`, `certificate`, `none`이 있다. 

full로 입력하게 되면 인증서 생성 시 등록한 IP, 도메인까지 검증하지만 이 경우 노드를 추가할 때마다 인증서들을 갱신해야 할 수도 있다.

 certificate 옵션은 기본적인 인증서 검증만 수행하므로 일반적으로 많이 사용된다.
 
 none으로 설정할 경우 인증서 검증을 무시할 수 있지만, 이 경우 전송 계층 보안 설정을 활성화하는 의미가 없으므로 단순 테스트 목적이 아니라면 사용하지 않는게 좋다.
 
#### keystore와 truststore
 
 앞에서 만든 인증서 경로를 입력해주면 된다.
 
### Keystore 설정

 각각 keystore와 truststore를 저장할 경로를 정해주는 것으로 키스토어는 비밀번호와 같은 민감한 정보를 암호화해 저장할 수 있게 도와준다.

 elasticsearch는 이 것 역시 툴을 제공한다. 다음 명령어를 입력해보자.
 
 create 명령을 사용하면 초기화가 되며 저장소 파일이 생긴다. 이후 add, remove 등의 명령어로 설정을 추가/제거할 수 있다.

```
bin/elasticsearch-keystore create -p
```

![](https://i.imgur.com/kt8pxz4.png)


#### keystore 인증서 비밀번호 등록

 `elasticsearch.yml` 파일에 등록해두었던 키스토어 인증서 비밀번호를 키스토어에 등록하자.
 
 이 명령은 비밀번호와 같이 민감한 설정들을 파일에 노출하는 대신 키스토어에 안전하게 보관할 수 있게 도와준다.
 
 ```
 bin/elasticsearch-keystore add xpack.security.transport.ssl.keystore.secure_password
 ```
 
 비밀번호를 입력하라는 창이 뜨는데 첫번째는 방금 만들었던 키스토어 비밀번호를 입력하면되고, 두번째는 기존 `es01.p12` 인증서의 비밀번호를 입력하면 된다.
 
 ![](https://i.imgur.com/8IIjED3.png)

#### truststore 인증서 비밀번호 등록

 이번에는 truststore 비밀번호 등록이다.
 
 키스토어와 똑같은 절차를 밟으면 된다. 다음 명령어를 입력하여 창이 뜨게 되면 첫번째는 방금 만들었던 키스토어 비밀번호를, 두번째에서는 각 노드의 인증서 비밀번호를 입력하면 된다.
  
 ```
 bin/elasticsearch-keystore add xpack.security.transport.ssl.truststore.secure_password
 ```
 
 ![](https://i.imgur.com/cODcwWx.png)

이제 이 과정을 노드별로 반복해주자.

### 각 노드 반복

```
 bin/elasticsearch-keystore create -p

 bin/elasticsearch-keystore add xpack.security.transport.ssl.keystore.secure_password

 bin/elasticsearch-keystore add xpack.security.transport.ssl.truststore.secure_password
```

![](https://i.imgur.com/zPwONR5.png)

![](https://i.imgur.com/wkP6Wk3.png)

## HTTP 클라이언트 통신 암호화

 이제는 노드와 클라이언트 간의 통신 암호화를 적용할 것이다. HTTPS로 접속할 수 있도록 설정하는 것을 말한다. 이는 키바나와 로그스태시 등 엘라스틱 스택간의 통신뿐만 아니라 모든 외부 REST API 요청에 대한 암호화를 제공한다. 이 과정 또한 모든 노드에서 진행해주어야 한다.
 
 ### HTTPS 통신 활성화 설정
 
 다음 설정을 `elasticsearch.yml` 파일에 추가한다.
 
 ```
 xpack.security.http.ssl.enabled: true
 xpack.security.http.ssl.keystore.path: certs/http.p12
 ```
 
 노드 간 TLS설정과 비슷하게 진행된다.
 http ssl 설정을 `enabled`해주어 https를 활성화 하며 keystore path를 명시해주어 인증서 경로를 설정한다. http에 해당하는 인증서는 툴을 통해 만들었던 `http.p12` 파일 경로를 입력해주면 된다.
 
 ![](https://i.imgur.com/KpMTbMZ.png)

### 비밀번호 설정

 비밀번호를 설정해준다. 비밀번호는 TLS와 동일하다. 첫번째는 키스토어 비밀번호, 두번째는 인증서 비밀번호 위에서 http.p12 파일을 설정할 때 비밀번호를 입력하지 않았으므로 공란으로 넘어가준다.
 
 ```
 bin/elasticsearch-keystore add xpack.security.http.ssl.keystore.secure_password
 ```
 
 ![](https://i.imgur.com/KXrwKOI.png)

이 과정을 똑같이 모든 노드에서 진행해준다.

![](https://i.imgur.com/E9IkExc.png)

![](https://i.imgur.com/iBR2ezo.png)

### 비밀번호 확인

다음 명령어를 입력하게 되면 키스토어에 해당 비밀번호로 저장한 키스토어 비밀번호들을 확인할 수 있다.

```
bin/elasticsearch-keystore list
```

 모든 노드의 비밀번호가 똑같아야 한다. 만약 스펠링이 다르거나 하면 클러스터를 실행했을 때 정상적으로 실행이 되지 않는다.
 
![](https://i.imgur.com/jRjtpBa.png)

![](https://i.imgur.com/uoPezaF.png)

![](https://i.imgur.com/OikMO4N.png)

## 클러스터 시작과 빌트인 사용자 설정

설정 후 클러스터를 실행하게 되면 다음과 같이 비밀번호를 입력하게 된다. keystore 비밀번호를 입력해주면 실행되게 된다.

![](https://i.imgur.com/Hv9Ldz0.png)

먼저 같은 서버 내의 노드 2개를 연동시켰다.

![](https://i.imgur.com/raKcATH.png)

이 후 두번째 서버의 노드(es03)까지 클러스터에 진입하도록 했다.

![](https://i.imgur.com/UlAmCic.png)


모든 노드가 정상적으로 실행되어 연동되었다면 한 노드에서 기본적으로 빌트인된 비밀번호를 초기화시켜줄 필요가 있다.
 이 작업은 반드시 클러스터가 실행중일때 해야한다. 또한, 어떤 노드에서 하던지 모든 노드를 통틀어 한번만 해주면 된다.

```
bin/elasticsearch-setup-passwords interactive
```

> hostname 불일치로 인한 접근 불가 에러
> `
xpack.security.http.ssl.verification_mode: certificate` 모드로 설정함으로써 hostname, dns 회피.

위 명령어를 사용하면 엘라스틱서치와 키바나 등의 빌트인 사용자에 대한 비밀번호를 설정하기 위한 프롬프트가 다음과 같이 뜨게 된다.

 키스토어의 비밀번호를 입력하고 계속 진행할지에 대한 여부에 대한 답으로 y를 입력하여 패스워드를 변경해준다.

![](https://i.imgur.com/pQSrva7.png)

이제 각 계정별 비밀번호를 두번씩(비밀번호, 비밀번호 확인) 입력해주면 된다. 

![](https://i.imgur.com/fFTzM4J.png)

 이 명령은 임의로 설정되어 있는 기본 비밀번호를 이용해 동작하기 때문에 한 번 실행한 후에는 REST API나 키바나를 통해 적절한 사용자로 인증 후 비밀번호를 변경해야 한다.
 
 위에서 설정한 `elastic`, `apm-system`, `kibana_system` 등의 빌트인 사용자는 엘라스틱서치를 포함한 각 스택의 구성요소들에 대해 필요한 최소 권한이 할당되어 있는 계정들로, 각 역할에 대한 설명은 공식 문서에 자세히 적혀져 있다. 기본적인 사용자에 대한 정보는 다른 데이터와 동일하게 엘라스틱 서치의 `.security` 인덱스에 저장된다.
 
 ### 사용자 인증 정보를 통한 엘라스틱 서치 접근
 
```
curl -u elastic:<비밀번호> -k -I https://localhost:9200
```

사진에서 빈자리는 비밀번호이다. 정상적으로 접근이 가능한 것을 확인할 수 있다.

![](https://i.imgur.com/1VodmmI.png)

## 키바나-엘라스틱서치 간 통신 암호화

 엘라스틱서치에 SSL과 사용자 인증 등을 활성화 했으므로 키바나의 기본적인 설정만으로는 클러스터에 정상적으로 연결할 수 없으므로 kibana 설정 파일에 관련 정보를 다음과 같이 넣어보자.
 
```
elasticsearch.username: "kibana_system"
elasticsearch.password: "<사용자 비밀번호>"
elasticsearch.ssl.certificateAuthorities: ["/home/<ubuntu 사용자명>/<kibana 디렉토리 위치>/config/certs/elasticsearch-ca.pem"]
elasticsearch.hosts: ["https://localhost:9200", "https://localhost:9201", "https://15.165.75.95:9200"]
```

 username은 앞에서 설정했던 빌트인 사용자 중 `kibana_system`을 사용하며 password는 함께 설정했던 비밀번호를 입력해주면 된다. 다음으로는 certificateAuthorities에 엘라스틱서치와 통신하기 위한 CA 인증서를 설정하는데 앞에서 HTTP 보안 설정을 위해 생성했던(unzip 해주었던 파일들) `elasticsearch-ca.pem` 파일의 절대 경로를 입력하면 된다. 마지막으로는 elasticsearch host들을 명시해줄때 http에서 https로 변경시켜주면된다.

![](https://i.imgur.com/dkRFvUf.png)

위의 hosts를 다음과 같이 변경한다.

![](https://i.imgur.com/wPnW22O.png)

## 키바나-브라우저 간 통신 암호화

 지금까지 엘라스틱서치-엘라스틱서치, 엘라스틱서치-키바나 간의 통신 보안에 대해 설정을 해주었다면 이제는 클라이언트에서 키바나로 접속하는 과정의 통신 보안 설정을 해줄 차례이다. HTTPS를 활성화하기 위해 `kibana.p12` 인증서를 사용할 차례이다. 다음과 같이 `config/kibana.yml`에 정리를 해주도록 하자.
 
 첫번째 설정을 true로 해주면 키바나로 들어오는 연결에 대해 SSL 연결을 활성화하며 두번째 설정은 인증을 위한 인증서 경로를 명시한다.

```
server.ssl.enabled: true
server.ssl.keystore.path: "/home/<사용자명>/<kibana 폴더명>/config/certs/kibana.p12"
```

![](https://i.imgur.com/SRqpYOh.png)

### 키바나 키스토어 생성

이제 지난 과정처럼 키바나에서도 키스토어를 생성해주자. 키바나 또한 키스토어 생성을 위한 툴을 자체적으로 가지고 있다.

```
bin/kibana-keystore create
```

![](https://i.imgur.com/E3jLjL5.png)

 이번에는 별다른 비밀번호 입력없이 키스토어를 생성할 수 있다.
 
### 키바나 키스토어에 인증서 비밀번호 등록

엘라스틱서치처럼 과정은 똑같다. 다음 명령어를 입력 후 해당 인증서에 대한 비밀번호를 요청하는데 넣어주게 되면 등록이 완료된다.

```
bin/kibana-keystore add server.ssl.keystore.password
```

![](https://i.imgur.com/3qpgaUK.png)

이제 키바나를 켜보자.

## 키바나 로그인

브라우저를 통해 `https://elasticsearch-serverip:5601`로 접근하게 되면 다음과 같이 인증 기관에서 인증된 인증서를 사용하지 않아 `주의요함`이 뜬다. 

![](https://i.imgur.com/U4RzfaC.png)

 안전하지 않아도 진행할 수 있으며 진입하게 되면 다음과 같이 username과 password를 입력할 수 있다.
  
![](https://i.imgur.com/eVTAPDe.png)
 
 이곳에서 우리가 비밀번호를 초기화했었던 빌트인 사용자를 사용하여 로그인할 수 있다. username에는 `elastic`을 password에는 아까 초기화했던 비밀번호를 입력해보자.

![](https://i.imgur.com/txHKiZ7.png)

 elastic 계정으로 진입 완료!

![](https://i.imgur.com/m65qoVd.png)

## Security 사용자 등록과 관리

