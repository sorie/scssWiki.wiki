## SCSS사용하는 이유

## CSS방법론 중 BEM이 scss에서 사용하기 좋은 이유

## BEM이란?

## BEM사용방법

### CSS문법
`.namespace-ComponentName_ModifierName-variant-label`


**Example**

`.namespace-ComponentName {`
  `width: 100%;`
`}`

`.namespace-ComponentName_ModifierName {`
  `color: hotpink;`
`}`

`.namespace-ComponentName_ModifierName-variant-label {`
  `color: pink;`
`}`

### SCSS문법
`.namespace { 
        &-ComponentName{
            width: 100%;
            &_ModifierName {
                color: hotpink;
                &-variant-label {
                        color: pink;
                }
            }
        }
}`

## CSS 방법론



**참고문서**<BR>
**Writing modular CSS (BEM/OOCSS)** <BR>
https://benfrain.com/writing-modular-css-bemoocss-selectors-sass-3-3/#h-H2_0<BR>
**상황에 따라 다르게 적용하는 CSS 방법론**<BR>
https://gratiaa.github.io/young-blog/2016/12/07/when-to-use-which-CSS-methodology/<BR>
**SASS GUIDELINE**<BR>
https://sass-guidelin.es/ko/#mixins

http://wit.nts-corp.com/2015/04/16/3538
