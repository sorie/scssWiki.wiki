SMACSS

Scalable and Modular Architecture for CSS

SMACSS의 핵심은 범주화(CATEGORIZATION)이다. 범주화를 통한 패턴화가 그 목적이다. SMACSS에 따르면 CSS는 BASE,LAYOUT,MODULE,STATE,THEME의 5개 범주로 분류할 수 있다. 각 범주는 엄격한 분리는 아니고 느슨한 분리이므로 공통 범위가 있을 수 있다. 

BASE : HTML요소에 직접 적용하는 스타일
LAYOUT : 섹션 단위의 스타일(HEADER,FOOTER)
MODULE : 모델 단위의 스타일(추상화,재사용 목적)
STATE : 상태 변화를 표현하는 스타일
THEME : 뷰 전반에 영향을 미치는 스타일

BASE
-요소선택자(ELEMENT SELECTOR)에 적용하는 스타일.
->HTML,BODY,A
->INPUT[TYPE = TEXT]