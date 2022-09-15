# S3 Data 수집기 신규 객체 업로드시 Slack 알람 설정

 Python 기사 크롤러를 통해 데이터가 수집하여 S3로 모아 관리할 수 있도록 PipeLine을 구축하였습니다.

 하지만, Data가 수집이 잘 되고 있는지 모니터링을 수시로 해야하는 번거로움과 그로 인한 개발 작업의 효율의 저하가 생겼고, 이를 해결하기 위해 방법을 찾았습니다.

 S3 버킷에 새로운 객체가 생성으로 trigger되어 팀들과 소통하고 있는 Slack으로 생성된 파일에 대한 정보를 통해 관리자가 데이터 수집이 완료되었다는 정보를 얻을 수 있도록 기능을 추가하고자 합니다.

 구글 검색 및 AWS S3 공식 문서를 찾아 읽던 도중 알림에 대한 기능이 있는 것을 확인하였습니다.

[Amazon S3 콘솔로 Amazon SNS, Amazon SQS 또는 Lambda 알림 사용 설정](https://docs.aws.amazon.com/ko_kr/AmazonS3/latest/userguide/enable-event-notifications.html)

![image](https://user-images.githubusercontent.com/84966961/190396173-038f1702-1b3d-4b9b-9f82-914b606c85db.png)

문서의 방법에 따라 진행하도록 하겠습니다.

## S3 이벤트 알림 생성

S3 콘솔로 이동하여 버킷의 `속성` 탭으로 접속합니다.

아래로 내리다 보면 이벤트 알림란이 있고 새로운 이벤트 알림을 생성합니다.

![image](https://user-images.githubusercontent.com/84966961/190396429-36a188b1-e1ee-4369-819a-fb56f3367b69.png)

원하는 이벤트 이름을 지정하고, 저희 프로젝트에서는 csv 를 수집하므로 접미사 설정을 해주었습니다. 이벤트 유형은 생성에 대한 이벤트 트리거를 줄 것이므로 객체 생성 이벤트에 체크를 해주었습니다.

![image](https://user-images.githubusercontent.com/84966961/190396534-faebd93e-44f7-40d6-928f-675ba73c1b9c.png)

마지막으로 대상에서는 Lambda 함수를 통해 알림을 줄 수 있도록 합니다.

> AWS Lambda란?
> Lambda는 AWS에서 제공하는 서비스로 서버를 만들지 않고도 코드를 작성하여 사용할 수 있는 서비스입니다. 혹은 AWS에서 제공하는 청사진을 활용하여 간편하게 서비스를 이용할 수 있습니다. Lambda는 필요 시에만 함수를 실행하며, 일일 몇 개의 요청에서 초당 수천 개의 요청까지 자동으로 확장이 가능합니다. 사용한 컴퓨팅 시간만큼만 비용을 지불하고, 코드가 실행되지 않을 때는 요금이 부과되지 않습니다.

![image](https://user-images.githubusercontent.com/84966961/190396664-9514032f-837c-4dfc-bee2-92d40aa09f5f.png)

## Lambda 함수 생성

Lambda 콘솔로 접속하여 함수를 생성합니다.

![image](https://user-images.githubusercontent.com/84966961/190397868-609f3ed6-5188-4c86-a370-2173bdce6d13.png)

이름을 설정하고 저는 Python을 이용하여 함수를 작성하겠습니다.

![image](https://user-images.githubusercontent.com/84966961/190398266-fceb6d55-d3ac-46af-9672-b4101ebbac1c.png)
