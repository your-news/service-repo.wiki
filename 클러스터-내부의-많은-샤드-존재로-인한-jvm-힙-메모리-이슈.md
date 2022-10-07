# 클러스터 내부의 많은 샤드 존재로 인한 jvm 힙 메모리 이슈

## 장애

![](https://i.imgur.com/c6aLweH.png)
![](https://i.imgur.com/OsyvDMh.png)

단일 샤드마다 힙을 차지하게 되는데 현재 운영중인 2gb로는 1000개를 유지하는 것이 벅참.