# Frequently Asked Questions

## ejs.js 가 반영되지 않습니다

java, ejs, ejs.js 의 순으로 존재해야만 합니다. ejs.js 가 반영되려면, 해당 ejs 가 꼭 존재해야 합니다. 자동으로 ejs 만을 상속해주지는 않습니다. 따라서 다음과 같이 해당 ejs 를 단순 상속해주면 됩니다:

### DerivedModel.ejs (which extends Model.ejs)
```
<%=include('dwr/metaworks/com/abc/model/Model.ejs')%>
```

[[참고 | Extending Metaworks Components]]
