# load vs DOMContentLoaded
#### load 이벤트
```javascript
 window.addEventListener("load", fp);
```
문서내의 모든 리소스(이미지,스크립트)의 다운로드가 끝난 후에 실행


#### DOMContentLoaded 이벤트
```javascript
 document.addEventListener("DOMContentLoaded", fp);
```
문서에서 스크립트 작업을 할 수 있을 때 실행