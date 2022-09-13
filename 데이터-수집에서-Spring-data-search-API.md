## ES
1. 데이터 수집
2. ES에 어떻게 수집한 데이터를 넣을 것인가? -> **로그스태시**
- csv file 을 로컬 기반으로 
- **csv 파일을 s3에 업로드해서 로그스태시를 동작시킨다.**
- real time streaming
3. 인덱스 설정
- index mapping
- index pattern
- index template
- index lifecycle management
  - cold data랑 hot data 구분 -> 예를들어 1년치 데이터는 빠르게 검색할 수 있도록 
4. Spring data search API
- Spring ES data library
- Rest template