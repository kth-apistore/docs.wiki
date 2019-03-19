
##  대용량SMS서비스 API

### 범위(Scope)
- 본 규격서는 HTTP 프로토콜을 기반으로 작성되었습니다.
- 본 규격서는 Message 전송에 대한 규격을 정의하고 있습니다.

### API 목록
| **종류** | **API** | **기능** |
| --- | --- | --- |
| URL| http://api.apistore.co.kr/ppurio |  |
| SMS | {URL}+/1/message/**sms**/{client_id} | SMS 전송 기능 |
| LMS | {URL}+/1/message/**lms**/{client_id} | LMS 전송 기능 |
| MMS | {URL}+/1/message/**mms**/{client_id} | MMS 전송 기능 |
| Report | {URL}+/1/message/**report**/{client_id} | Report 조회 기능 |
| 잔액조회 | {URL}+/1/message/balance/{client_id}/{balance_date} | 잔액조회 |
| 충전금액 조회 서비스| {URL}+/1/message/deposit_date/{client_id} | 잔액조회 |
| 발신번호등록 | {URL}+/2/sendnumber/save/{client_id} | 발신번호 등록/인증 |
| 발신번호조회 | {URL}+/2/sendnumber/list/{client_id} | 등록한 발신번호 리스트 조회 기능 |

### API 사용 시 필요 사항
- {client\_id} 는 API스토어에 가입한 후 해당 API를 사용(구매) 신청한 ID.
- {apiVersion} : 1 (발신번호 인증 시 2)
- {type}: 등록-save, 조회-list

```
MS0xMzY1NjY2MTAyNDk0LTA2MWE4ZDgyLTZhZmMtNGU5OS05YThkLTgyNmFmYzVlOTkzZQ== 
```

### API 공통헤더

```
Content-Type:application/x-www-form-urlencoded; charset=UTF-8
x-waple-authorization:MS0xMzY1NjY2MTAyDk0LTA2MWE4ZDgyLTZhZmMtNGU5OS05YThkLTgyNmFmYzVlOTkzZQ==
```
### API 주의사항
EUC-KR에 포함되지 않은 문자는 발송되지 않습니다. 
- API 호출환경이 UTF-8인 경우 Apistore는 euc-kr로 변경 후 통신사에 보냅니다.
- UTF-8은 EUC-KR보다 더 많은 문자를 생성할 수 있으므로, EUC-KR 변환시 실패 할 수 있습니다.



### 에러코드
API Response 응답중 result_code에 대한 정의 테이블

| **result_code** | **설명** | **해결 방법** |
| --- | --- | --- |
|100| 가입되지 않은 사용자 | ID확인 및 API스토어 가입확인|
|200| 성공 | |
|300| 사용자 파라미터 에러| [필수 파라미터 확인](https://www.apistore.co.kr/api/apiView.do?service_seq=151&api_group_seq=18&api_info_seq=868) |
|400| 시스템에러| [관리자 문의](https://www.apistore.co.kr/contact/main.do)|
|500| 발신번호 사전등록필요 | 별도 링크제공 | 
