# Common Error Code (0번대)
|Error Code|Constant Name|Description|
|----------|-------------|-----------|
|0| UNKNOWN_ERROR |unknown error|
|1| QUERY_EXECUTION_FAILED |executeQuery SQL 에러|
|2| INVALID_INPUT |유효하지 않은 인자 (req , param, body에 잘못된 인자가 들어왔을 때)|

# Auth Error Code (100번대)
|Error Code|Constant Name|Description|
|:----------:|:-------------|:-----------|
|100| NO_AUTHORIZATION |권한이 없을때|
|101| NO_USER |해당 토큰의 유저가 DB에 없을때|
|102| NO_TOKEN |토큰이 발급되지 않았을때|
|103| NO_INPUT |로그인시 ID, PW 파라미터가 없을때|
|104| WRONG_PASSWORD |비밀번호가 일치하지 않을때(로그인 실패)|
|105| ALREADY_AUTHENTICATED |이미 인증된 회원의 경우(또 인증할 경우)|
|107| NO_ID |해당 ID가 존재하지 않을때(로그인 실패)|
|108| EXPIRATION_TOKEN |토큰이 만료되었을 경우|
|109| TOKEN_NOT_VALID |토큰이 유효하지 않을때|
|110| NON_AFFECTED |UPDATE 실패|
|111| ANOTHER_ACCOUNT_AUTHENTICATED |다른 계정에 이미 42 intra가 연동되어 있는 경우 </br> (105번은 이미 인증된 회원인 경우이고 111번은 42 계정을 다른 계정에 또 연결하는 경우)|
|112| ACCESS_DENIED |42 API 사용에 대해 동의를 하지 않았을 경우|
