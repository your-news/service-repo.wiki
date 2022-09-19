# Elasticsearch Server 구축

초기 GCP에서 m2.medium 사이즈의 사양으로 docker 위에 3개의 elastic node와 1개의 kibana를 올려 사용했지만 기본 jvm을 1gb씩 사용하기에 총 4gb의 memory 중 80% 정도 부족한 memory 데이터 bulk input시 load avg 값이 15분 기준 3을 넘어가기에 large 사이즈로 서버를 스케일업했으며, 





Install Elasticsearch with Docker:https://www.elastic.co/guide/en/elasticsearch/reference/6.5/docker.html
Disable swapping:https://www.elastic.co/guide/en/elasticsearch/reference/6.4/setup-configuration-memory.html
Setting the heap size:https://www.elastic.co/guide/en/elasticsearch/reference/6.5/heap-size.html
File Descriptors:https://www.elastic.co/guide/en/elasticsearch/reference/6.5/file-descriptors.html

![image](https://user-images.githubusercontent.com/84966961/191071430-cbcb63ae-1201-4609-9399-cf4d6135bd5c.png)

[디스커버리(Discovery](https://esbook.kimjmin.net/03-cluster/3.1-cluster-settings#discovery)