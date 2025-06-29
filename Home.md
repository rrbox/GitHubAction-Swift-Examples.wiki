Welcome to the GitHubAction-Swift-Examples wiki!

ブランチ管理

- メンテナンス

```mermaid
flowchart TD
    n1["feature"] --> n2["develop"]
    n2 --> n3["master"] & n4["base"]
```

- テスト用ブランチ作成

```mermaid
flowchart TD
    n2["base"] -- create --> n1["tester-branch"]
```
