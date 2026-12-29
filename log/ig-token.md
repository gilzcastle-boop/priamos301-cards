# 인스타그램 토큰 상태

priamos-daily 0단계가 이 파일을 읽는다.

issued: 2026-12-29
expires_about: 2027-02-27
warn_from: 2027-02-17

- 2026-12-24 18:30 KST: 장기 토큰 만료(OAuthException 190). 12/24 20:37 ~ 12/29 17:37 회차가 게시되지 못함.
- 2026-12-29 저녁: 사용자가 토큰을 새로 발급해 환경 비밀을 바꿈. `/me` 정상 확인.
- 자동 연장 불가 확인(2026-12-29): `refresh_access_token` 은 토큰을 주소의 `access_token` 값으로 받는데, 환경 프록시는 그 자리에 토큰을 넣지 않는다(빈 값: "access_token is required", 임시 값: "Cannot parse access token"). 그래서 만료 전에 사용자가 다시 발급해야 한다.
- 새로 발급하면 이 파일의 세 날짜를 고친다(만료는 발급일 + 60일, 알림은 만료 10일 전).
