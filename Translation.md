We want the Kaiwa Hour site to support multiple languages (especially Japanese, duh!).

## Internationalization

Resources: 

- [Setting up Internationalization in React from Start to Finish](https://medium.freecodecamp.org/setting-up-internationalization-in-react-from-start-to-finish-6cb94a7af725)

## Alan's Implementation Sketch v0.1

The React app will use English as a *default language*, stored in the top level state. 
However, the user can use links to select other language(s):

```javascript
state = {
  languages: '[en', 'jp']
}
```

Content can come in multiple languages:

```json
[
  {
    "id": 1234,
    "en": {
      "title": "test",
      "body": "this is a test"
    },
    "jp": {
      "title": "テスト",
      "body": "これはテストです"
    }
  },
  {
    "id": 1235,
    "en": {
      "title": "foo",
      "body": "bar baz"
    }
  }
]
```
We can then use conditional rendering to display text in other languages, provided it is available.
