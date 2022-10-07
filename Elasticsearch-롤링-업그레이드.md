
# Elasticsearch 롤링 업그레이드

 한글 자소 플러그인과 한영, 영한 오타 개선을 위한 Plugin을 사용하기 위해서는 현재 버전인 7.10.1에서는 어렵다는 판단을 했고, Elasticsearch의 업그레이드를 진행하기로 했습니다. 8.x 버전을 가기 전에는 7.17.x 버전을 거쳐가야하므로 먼저 7.17 버전으로 업그레이드하여 플러그인을 통한 analyzer 커스터마이징을 하려고 합니다. 업그레이드를 위해 엘라스틱서치 공식 문서를 참고하여 진행하려고 합니다.
 
  다음 경로로 진입시 브라우저에서 각 노드의 버전을 확인할 수 있습니다.
 
```
https://elasticsearch-server-ip:9200/_cat/nodes?h=ip,name,version&v=true
```

 ![](https://i.imgur.com/qO6MlsV.png)
 
 [Elasticsearch Docs - Rolling Upgrades](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/rolling-upgrades.html)
 
 ## 롤링 업그레이드
 
 롤링 업그레이드의 장점은 Elastic cluster를 한번에 업그레이드하는 것이 아니라 node 하나씩 업그레이드 함으로써 서비스가 중단되지 않고 업그레이드할 수 있는 장점이 있습니다.

 업그레이드시 모든 노드가 같은 업그레이드 버전으로 되어야만 정상 작동합니다. 이전 버전의 노드로 최신 버전의 노드가 샤드를 복제할 수 없기 때문에 롤링 업그레이드를 통해서 모든 노드를 업그레이드 해주어야만 합니다.
 다만 업그레이드를 할 때 다음 순서에 맞게 업그레이드를 해주는 것이 좋습니다. 
 
 1. 마스터 자격이 없는 노드를 먼저 업그레이드 한다.
     - `/_nodes/_all,master:false`로 이러한 노드를 검색할 수 있습니다.
     -  ![](https://i.imgur.com/36MiXZt.png)

 2. 마스터 적격 노드를 업그레이드 한다.
     - `/_nodes/master:true`로 마스터 노드를 검색할 수 있습니다.
     -  ![](https://i.imgur.com/vsf8HIl.png)

이전 버전의 노드는 새마스터와 클러스터에 가입할 수 없기 때문에 마스터 노드가 아닌 노드들을 먼저 업그레이드 해주고 마스터 노드를 업그레이드 해줌으로써 노드의 공백시간을 줄일 수 있습니다.

>롤링 업그레이드가 지원되는 버전
> - Between minor versions of the same major version
> - From 5.6 to 6.8
> - From 6.8 to 7.17.6
> - From any version since 7.17.0 to 7.17.6
>
> 단, 6.7 이하의 버전은 7.17.6으로 업그레이드 하기 위해서 반드시 [full cluster restart](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/restart-upgrade.html)를 해야합니다.


## Upgrading your cluster

### 1. 샤드 재할당 중단

 데이터 노드가 중단되면 클러스터 내부에서 샤드 재할당 프로세스를 실행하게 되는 데 재할당 프로세스가 시작되기 전까지 `index.unassigned.node_left.delayed_timeout`의 기본값으로 1분이 주어집니다. 1분 후에는 재할당이 시작되므로 데이터 노드를 종료하기 전에 복제 샤드 재할당 옵션을 disable함으로써 자원 사용을 줄일 수 있습니다. 다음 코드를 키바나에 입력해주었습니다.
 
 ```
 PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": "primaries"
  }
}
 ```
 
 ![](https://i.imgur.com/bZLIDKk.png)

### 2. 불필요한 인덱싱을 중단하고, synced flush 설정하기(옵션)

업그레이드 중 인덱싱을 진행할 수 있지만 필수적이지 않은 색인을 일시적으로 중지하고, synced-flush 를 수행하면 샤드 복구가 빨라집니다.

현재 프로젝트는 실제 서비스되지 않아 운영중이 아니기에 안해도 무방하지만 실제 운영중이라면 설정해주는 것이 효율적일 것입니다.

> synced-flush는 8.0 버전 이상부터는 deprecated 된다고 합니다. 대신 [flush](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/indices-flush.html) 를 사용해야 하는 것 같습니다.
>
> **Flush Description**
> "Flushing a data stream or index is the process of making sure that any data that is currently only stored in the transaction log is also permanently stored in the Lucene index. When restarting, Elasticsearch replays any unflushed operations from the transaction log in to the Lucene index to bring it back into the state that it was in before the restart. Elasticsearch automatically triggers flushes as needed, using heuristics that trade off the size of the unflushed transaction log against the cost of performing each flush


### 3. 머신러닝 작업, 데이터 피드 관련 작업 일시적으로 중지

머신러닝 관련 작업을 하고 있다면 업그레이드 중에는 머신러닝 관련 작업을 피하고, 머신러닝 노드를 꺼둡니다. 

또한 upgrade 모드를 켜둠으로써 새로운 작업이 시작되는 것을 방지할 수 있습니다.

```
POST _ml/set_upgrade_mode?enabled=true
```

![](https://i.imgur.com/BBxtcwz.png)

모든 datafeeds 작업도 멈추고, 닫습니다. 이 옵션은 모델 상태를 저장합니다.

### 4. 업그레이드할 노드 중지

1. systemd 를 통해 Elasticsearch를 실행중이라면 다음 명령어를..
```
sudo systemctl stop elasticsearch.service
```
2. SysV `init`으로 실행중이라면 다음 명령어를..
```
sudo -i service elasticsearch stop
```
3. daemon으로 실행중이라면 다음 명령어를..
```
kill $(cat pid)
```

저는 daemon 옵션으로 실해중이므로 pid 값을 찾아 종료하겠습니다.

![](https://i.imgur.com/aWDMvup.png)
![](https://i.imgur.com/CUYBtoa.png)


### 5. 중지한 노드 업그레이드

Debian 이나 RPM 패키지를 통해 업그레이드하셔도 되며 본인은 직접 다음 명령어를 통해 zip 파일을 받아 설치해주겠습니다.

공식 문서에 따르면 운영상에서는 패키지 매니저를 통해 설치하는 것이 운영체제의 적절한 위치에 모든 파일들이 설치된다고 하니 패키지매니저를 사용하는 것이 좋을 것 같습니다.

 zip 파일로 설치하기 위해서는 다음 명령어를 입력해줍니다. 
 
```
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.17.6-linux-x86_64.tar.gz
``` 
 ![](https://i.imgur.com/1AhcuYW.png)

적절한 폴더에 tar.gz 파일을 압축풀기

elastic 디렉토리에 설치 파일을 풀도록 하겠습니다.

![](https://i.imgur.com/T9pG4kO.png)

```
tar -zxvf elasticsearch-7.17.6-linux-x86_64.tar.gz -C elastic
```
![](https://i.imgur.com/p5OEc9x.png)

![](https://i.imgur.com/TViyiEm.png)

7.10.1 버전과 7.17.6 버전이 함께 있습니다. data node 폴더에서 기존 클러스터와 노드 설정 정보를 그대로 사용하기 위해 config, data 폴더를 복사해줍니다.

먼저 폴더명을 두번째 노드로 바꿔주고, 복사해주었습니다.

![](https://i.imgur.com/W02dSZu.png)

```
cp config/ ../elasticsearch-7.17.6-2/ -r  
```

![](https://i.imgur.com/Rxlxd5l.png)

데이터는 복사하면 용량을 크게 차지하므로 `mv` 명령어를 통해 옴겨주겠습니다.
![](https://i.imgur.com/NiV7KIC.png)

```
mv data/ ../elasticsearch-7.17.6-2/
```

![](https://i.imgur.com/004zNGc.png)


### 6. 모든 플러그인 업그레이드

이제 기존 버전에서 사용했던 플러그인들을 현재 버전에서 다시 설치해주면 됩니다. 현재 저희 프로젝트에서는 nori 토크나이저만 사용하므로 다음 명령어만 입력해주겠습니다.

![](https://i.imgur.com/hYbw50N.png)

```
bin/elasticsearch-plugin install analysis-nori
```

![](https://i.imgur.com/IC327mB.png)

### 7. 영역 설정(define realms)

xpack 관련 설정에서 realms 설정을 해주었다면 7.0 버전에서 변경되었으니 확인해야 한다고 합니다. 따로 설정해준 것이 없어 건너뛰겠습니다.

### 8. 업그레이드한 노드 실행

 이제 업그레이드한 노드를 실행시키고 노드가 업그레이드 되었는지 확인해봅니다.
 
 ![](https://i.imgur.com/bWywu1q.png)

노드가 합류된 것을 확인할 수 있고, 다음 명령어를 브라우저에 입력하여 노드별 버전을 확인할 수 있습니다.

```
elasticsearch-server-ip:9200/_cat/nodes?h=ip,name,version&v=true
```

![](https://i.imgur.com/0LFGZ5v.png)

이렇게 node 2번은 업그레이드 되었습니다. 이제 두번째 data node를 업그레이드 해준 후 마지막으로 여러 대의 마스터 적격 노드가 있다면 한대씩 롤링 업그레이드를 해주면 서비스 운영에 문제없이 롤링 업그레이드를 마무리 할 수 있습니다.

### 9. node 별 업그레이드 반복.

2번 서버 data node 업그레이드

![](https://i.imgur.com/9EzQc9Q.png)

config 설정 및 data 이전

![](https://i.imgur.com/hVggVVz.png)

analyzer 설치

nori

![](https://i.imgur.com/Uwi2wUQ.png)

hangul

![](https://i.imgur.com/jvb4mug.png)

> 이상한점.
> 첫번째 서버에서는 plugins 디렉토리의 zip 파일을 직접 사용하여 설치 가능했는데 server2에서는 불가능했다.
> 관련 구글링을 하다보니 다음과 같이 elastic community에 글이 올라와있었다.
> ![](https://i.imgur.com/ILCt4HZ.png)
> 실제로 plugins 디렉토리 외부로 zip 파일을 꺼내 실행해보니 다음과 같이 플러그인이 설치되었다.

![](https://i.imgur.com/A9EphJ7.png)

### 10. 모든 노드 업그레이드 확인

```
elasticsearch-server-ip:9200/_cat/nodes?h=ip,name,version&v=true
```

![](https://i.imgur.com/sFMiWo6.png)


플러그인 설치 확인

```
elasticsearch-server-ip:9200/_nodes/_all
```

![](https://i.imgur.com/fxMfOlx.png)

### 11. 샤드 재할당 활성화

`cluster.routing.allocation.enable` 업그레이드 전 막아놨던 재할당 옵션을 다시 바꿔준다.

```
PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": null
  }
}
```

curl로 날리면 다음과 같다.
```
curl -u elastic:"password" -k -X PUT "elasticsearch-server-ip:9200/_cluster/settings?pretty" -H 'Content-Type: application/json' -d'
{
  "persistent": {
    "cluster.routing.allocation.enable": null
  }
}
'

```

결과

![](https://i.imgur.com/jgF5A89.png)

node에서 설정이 바뀐것을 확인할 수 있다. 이제 replica shard가 생길것이다
![](https://i.imgur.com/xFhvqm4.png)

![](https://i.imgur.com/4AZztFF.png)

### 12. 노드의 회복 기다리기

노드가 레플리카 샤드를 모두 만들어서 yellow에서 green으로 되길 기다린다.

```
curl -u elastic:"password" -k -X GET "localhost:9200/_cat/health?v=true&pretty"
```

green으로 돌아온 노드들

![](https://i.imgur.com/XV9BRn7.png)

![](https://i.imgur.com/aLJGSvh.png)


### 13. 머신러닝 작업 재시작하기

만약 재시작해야할 머신러닝 작업이 있다면 재시작하고 upgrade mode를 끄면 된다.

```
POST _ml/set_upgrade_mode?enabled=false
```

curl
```
curl -X POST "localhost:9200/_ml/set_upgrade_mode?enabled=false&pretty"
```

![](https://i.imgur.com/pXlGF0g.png)


## kibana 업그레이드

elasticsearch 업그레이드와 비슷한 방식으로 하면된다.

![](https://i.imgur.com/pUBEN1S.png)

키바나가 새롭게 버전업되어 추가되면서 새로운 index가 만들어진 것을 확인할 수 있다.

![](https://i.imgur.com/LRvVAnL.png)

> 키바나 오류
> 기존 kibana_1 존재하여 문제가 생긴듯 하였다.
> ![](https://i.imgur.com/TK94suW.png)
> 다음과 같이 입력.
> ![](https://i.imgur.com/nLb2uML.png)
> 삭제하고 나니 Migration completed
> ![](https://i.imgur.com/1rYyEVq.png)
