### git flow branch 전략

```mermaid
flowchart LR
    main[main]
    develop[develop]
    feature[feature]

main-->develop-->feature
feature-->develop

```