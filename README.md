# 가게 홈페이지 예시 3종

카페, 꽃집, 공방을 위한 한 페이지짜리 반응형 홈페이지 예시입니다.

**예시 모아 보기:** https://yulyul2222222222-dot.github.io/homepage-examples/

| 예시 | 색감 | 바로 보기 |
|---|---|---|
| 카페 「모닝빈 커피」 | 따뜻한 갈색 | [cafe.html](https://yulyul2222222222-dot.github.io/homepage-examples/cafe.html) |
| 꽃집 「봄날 플라워」 | 핑크와 그린 | [flower.html](https://yulyul2222222222-dot.github.io/homepage-examples/flower.html) |
| 공방 「흙과손 도예공방」 | 네이비와 테라코타 | [craft.html](https://yulyul2222222222-dot.github.io/homepage-examples/craft.html) |

가게 이름, 전화번호, 주소는 모두 예시용입니다.

## 들어 있는 것
- 가게 소개와 한 줄 문구
- 메뉴 또는 상품과 가격
- 영업시간
- 전화 걸기 버튼, 인스타그램 링크
- 지도 (주소만 넣으면 구글 지도가 바로 나옵니다)
- 휴대폰에서도 보기 좋은 반응형 화면

## 만든 방법
- HTML, CSS, JavaScript로 만든 정적 페이지입니다.
- 가게 정보는 파일 위쪽 `SHOP` 한 곳에 모여 있어서, 그 부분만 바꾸면 다른 가게 홈페이지가 됩니다.

```js
const SHOP = {
  name: '모닝빈 커피',
  phone: '02-000-0000',
  address: '서울시 ○○구 ○○로 12',
  hours: ['평일 08:00 - 21:00', '주말 10:00 - 20:00'],
  menu: [['아메리카노', '4,000원', '산미 적은 고소한 하우스 블렌드']],
};
```
