```ts
interface BaseResponse<T> {
  status: boolean; // 성공 여부를 나타냅니다. true / false
  statusCode: string; // 현재는 HttpStatus Code와 자체 Error Code가 혼재되어 있으나, 자체 Error Code로 통일될 예정입니다.
  message: string; // 간단한 Response Message 입니다. 자세한건 data를 확인해야 합니다.
  data: T; // Endpoint마다 다릅니다. Swagger를 참고하세요!
}
```

이해하기 쉽도록 Interface 형식으로 만들어서 공유합니다. 

이해 안되는 부분 있다면 DM 주세요!