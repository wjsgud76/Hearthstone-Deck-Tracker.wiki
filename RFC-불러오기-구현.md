*원문 논의: [#2769](https://github.com/HearthSim/Hearthstone-Deck-Tracker/issues/2769)*

[OpenGraph syntax](http://ogp.me/) 구문을 기반으로 합니다.

웹 불러오기는 HDT가 URL을 덱으로 바꿀 수 있도록 해주는 레거시 기능이었습니다. 이후 하스스톤, HDT 및 기타 모든 덱 트래커에서 기본적으로 지원되는 모든 덱 메타데이터를 포함하고 있는 [deckstrings](https://hearthsim.info/docs/deckstrings/), small base64 snippets 로 대체 되었습니다.

deckstrings를 만들고 파싱하는 방법은 [deckstrings 설명서](https://hearthsim.info/docs/deckstrings/)를 참조하세요.