# Face replacing 의 필요가 없는 상황에서의 replace option off
같은 객체를 사용하지만, 어떤 경우에서만 클라이언트로 내려가는 객체가 face replacing 이 불필요한 경우는 다음과 같이 옵션을 주면 객체사이즈가 큰 경우 효과적으로 객체 직렬화 실행시간이 줄어든다.
```
TransactionContext.getThreadLocalInstance().isMW3FaceOptionEnabled(false)
```
기본 옵션은 false 이지만, 상황마다 기본 값을 true 로 줄수도 있으므로, 가능한 face 옵션을 실행해야 하는 경우, true 로 지정하는 것 또한 명시적으로 주는 것이 좋다.
사례) https://github.com/TheOpenCloudEngine/essencia/commit/79d6822b37ff015488fc9f6c22a40a2eabde3d6b