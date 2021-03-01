POST: https://develop.srcblog.ru/rating-service/test-device/result/add

### Request:
**Headers:**\
X-Device-Brand: 10.or\
X-Device-Model: G2 \

**Body:**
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


# ADD GET RATING LIST API WITH CURRENT MODEL 