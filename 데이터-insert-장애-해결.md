# 데이터 insert 장애 해결


단일 request는 네트워크 부하량을 높이며 소모값이 크므로 bulk request를 진행합니다.

여러 벤치마킹을 통해 단건 request보다 bulk request가 높은 효율임을 입증되었으므로 bulk로 넣습니다.

여러 글을 참고하여 


데이터를 넣을 때는 다음 규칙을 지킨다
1. 레플리카 샤드 2개 0개로 설정
2. 프라이머리만 생성

성능 최적화 관련 글

https://bkjeon1614.tistory.com/607

cpu 사용량 60 퍼센트 이상이면 CPU 확장 필요

insert 시 15분 load average가 2를 훌쩍 넘어버리기 때문에 병목이 심하고 이는 메모리 부족으로 인한 문제인지 CPU의 성능이 부족한 것인지를 확인해야한다.

heap
GC