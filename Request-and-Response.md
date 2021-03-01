POST: [Add result test device](develop.srcblog.ru/rating-service/test-device/result/add)
### Request:
```json
[
  {
    "testId": "ID0",
    "testSteps": [
      {
        "stepId": "ID0",
        "startTime": "LONG",
        "endTime": "LONG",
      },
      {
        "stepId": "ID1",
        "startTime": "LONG",
        "endTime": "LONG"
      }
    ]
  },
  {
    "testId": "ID1",
    "testSteps": [
      {
        "stepId": "ID0",
        "startTime": "LONG",
        "endTime": "LONG",
      },
      {
        "stepId": "ID1",
        "startTime": "LONG",
        "endTime": "LONG"
      }
    ]
  }
]
```
### Response:
-