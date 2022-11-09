# Dialogue

`Dialogue` 리소스는 대사 스크립트를 나타냅니다.

## 리소스 표현

아래의 JSON 구조는 `Dialogue` 리소스의 형식을 보여줍니다.

```js
[
  {
     "Kind": "Nemo#DialogueScriptSnippet",
     "Label": string,
     "Text": string
  }
]
```

## 속성

다음 표는 이 리소스에 표시되는 속성을 정의합니다.

| 속성 이름     |      속성 설         |
| ------------- | ------------- |
| kind | `string` <br /> API 리소스의 유형입니다. 값은 `Nemo#DialogueScriptSnippet`가 됩니다. |
| Label | `string` <br /> 대화를 히고있는 대상의 이름입니다. |
| Text | `string` <br /> 대화의 내용입니다. |



