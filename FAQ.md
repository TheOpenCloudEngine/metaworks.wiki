# Frequently Asked Questions

## ejs.js 가 반영되지 않습니다

1. java, ejs, ejs.js 의 순으로 존재해야만 합니다. ejs.js 가 반영되려면, 해당 ejs 가 꼭 존재해야 합니다. 자동으로 ejs 만을 상속해주지는 않습니다. 따라서 다음과 같이 해당 ejs 를 단순 상속해주면 됩니다:

### DerivedModel.ejs (which extends Model.ejs)
```
<%=include('dwr/metaworks/com/abc/model/Model.ejs')%>
```

1. 그래도 반영이 안되면, 다음 URL 로 실제 폴더 내에 ejs 와 ejs.js 가 존재하는지 확인합니다.

ReceiveErrorEventView 의 ejs.js 가 존재하는지 확인을 하기 위하여 아래의 url 을 브라우저에 입력하여 404가 나타나지 않고 소스코드가 보여야 한다:
```
http://localhost:8080/dwr/metaworks/org/uengine/kernel/bpmn/view/ReceiveErrorEventView.ejs.js
```

[[참고 | Extending Metaworks Components]]

