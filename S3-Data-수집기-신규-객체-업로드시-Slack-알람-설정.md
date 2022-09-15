# S3 Data 수집기 신규 객체 업로드시 Slack 알람 설정

 Python 기사 크롤러를 통해 데이터가 수집하여 S3로 모아 관리할 수 있도록 PipeLine을 구축하였습니다.

 하지만, Data가 수집이 잘 되고 있는지 모니터링을 수시로 해야하는 번거로움과 그로 인한 개발 작업의 효율의 저하가 생겼고, 이를 해결하기 위해 방법을 찾았습니다.

 S3 버킷에 새로운 객체가 생성으로 trigger되어 팀들과 소통하고 있는 Slack으로 생성된 파일에 대한 정보를 통해 관리자가 데이터 수집이 완료되었다는 정보를 얻을 수 있도록 기능을 추가하고자 합니다.

 구글 검색 및 AWS S3 공식 문서를 찾아 읽던 도중 알림에 대한 기능이 있는 것을 확인하였습니다.

[Amazon S3 콘솔로 Amazon SNS, Amazon SQS 또는 Lambda 알림 사용 설정](https://docs.aws.amazon.com/ko_kr/AmazonS3/latest/userguide/enable-event-notifications.html)

![image](https://user-images.githubusercontent.com/84966961/190396173-038f1702-1b3d-4b9b-9f82-914b606c85db.png)

## slack webhook 설정

먼저 slack 채널에 webhook 앱을 연동하여 webhook 메세지를 받을 url을 생성해 줍니다.

알림을 보내고자 하는 채널의 세부 정보 창을 열어줍니다.

![](https://i.imgur.com/5WxelTx.png)

slack 창에서 `앱 추가`를 누르고

![](https://i.imgur.com/cPI8lwX.png)

앱을 내리다 보면 webhooks app이 있는 것을 확인할 수 있습니다.

![](https://i.imgur.com/WKLlFed.png)

클릭하게 되면 slack 웹페이지로 이동하게 되고, 페이지를 이동하면 됩니다.

![](https://i.imgur.com/cLe4NMp.png)

![](https://i.imgur.com/2XphoTS.png)

slack에 추가 버튼을 눌러 구성 페이지까지 왔다면 설정하고자 하는 채널의 이름에 앱을 추가하고

![](https://i.imgur.com/WzgDbqJ.png)

원하는 내용으로 설정을 해주면 됩니다.

![](https://i.imgur.com/ng6CpMn.png)

우리는 **AWS Lambda**에 함수를 작성해놓고, 트리거 기능을 사용하여 S3가 트리거를 줄 수 있도록 해놓을 것입니다. S3에 파일이 업로드되어 트리거되면 Lambda를 호출하고 Lambda에서 우리는 이 웹 훅 주소로 메세지를 보낼 것입니다.


## Lambda 함수 생성

Lambda 콘솔로 접속하여 함수를 생성합니다.

![image](https://user-images.githubusercontent.com/84966961/190397868-609f3ed6-5188-4c86-a370-2173bdce6d13.png)

이름을 설정하고 저는 Python을 이용하여 함수를 작성하겠습니다.

![image](https://user-images.githubusercontent.com/84966961/190398266-fceb6d55-d3ac-46af-9672-b4101ebbac1c.png)

함수를 생성해 줍니다.

## 트리거 S3 추가해주기

람다 함수 생성 후 들어가게 되면 다음과 같은 창이 나옵니다. 

그 후 보이는 화면처럼 `구성` 탭에서 트리거 추가 버튼을 눌러 본인이 소유한 S3 버킷을 설정해줍니다.

![](https://i.imgur.com/ZF226cI.png)

아래 체크 사항은 재귀되어 비용이 나올 수 있으니 주의하라는 문구같습니다. 저희 프로젝트에서는 csv 파일만 받을 예쩡이네 suffix를 지정해주었고, key 부분에는 모든 오브젝트가 생성되었을 때 이벤트를 받도록 설정하였습니다.

![](https://i.imgur.com/MFhKrLY.png)


## S3 권한 부여하기

트리거를 통해 람다를 사용하려면 권한이 필요합니다.

`구성`탭에서 왼쪽 `권한`탭을 눌러 실행 역할의 역할 이름을 클릭해줍니다.

![](https://i.imgur.com/tIYPC61.png)

새창이 뜨면서 IAM으로 연동되고 이곳에서 S3에 대한 권한을 주면 됩니다.

![](https://i.imgur.com/j8pEKSd.png)

![](https://i.imgur.com/SO3GK0N.png)

화면에 보이는 정책을 추가하시면 됩니다.

다음 AWSLambdaExecute 정책은 S3에 관련된 권한을 주는 것임을 알 수 있습니다.

![](https://i.imgur.com/mlMneQ6.png)

정책을 추가하고 기존 화면에서 새로고침을 하였을 때 다음과 같이 권한이 추가된 것을 확인할 수 있습니다.

![](https://i.imgur.com/8LIP42q.png)


## 코드 작성하기

이제 본격적으로 코드를 작성하겠습니다.

s3에서 trigger 되어 넘어오는 `event`에서 `Records` 값을 꺼내 버킷 이름과 파일 이름을 꺼내면 됩니다. 

![](https://i.imgur.com/UoffloB.png)


```python
import json
import urllib3
import boto3
from urllib.parse import unquote_plus

def lambda_handler(event, context):
    
    htttp = urllib3.PoolManager()
    """Read file from s3 on trigger."""
    s3 = boto3.client("s3")
    if event:
        file_obj = event["Records"][0]
        bucketname = str(file_obj["s3"]["bucket"]["name"])
        filename = unquote_plus(str(file_obj["s3"]["object"]["key"]))
        print("Filename: ", filename)
    
        txt = bucketname + "에 " + filename + "이 업로드 되었습니다."
    
        data = {"text": txt}
        
        
        r = htttp.request("POST",
                        "https://hooks.slack.com/services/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",
                        body = json.dumps(data),
                        headers = {"Content-Type": "application/json"})
    
```

`Records`가 어떻게 생겼는지 궁금하다면 

위 사진에서 test 버튼을 클릭하여 sample을 보면 됩니다.

![](https://i.imgur.com/XDvytYr.png)


S3 PUT에 대한 템플릿이 있으므로 JSON 구조가 어떻게 되어있는지 확인할 수 있습니다.

![](https://i.imgur.com/sz3CxVV.png)

![](https://i.imgur.com/KZ0OzgP.png)


sample 테스트를 진행해보면 다음과 같이 result와 slack에서 결과를 확인할 수 있습니다.

![](https://i.imgur.com/9RveI0E.png)


slack 결과

![](https://i.imgur.com/esg2uZm.png)


작성자 : 이동욱 <br>
P.S. 궁금하신것 있으시면 물어보세용