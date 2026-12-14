# [Visual Studio Code](https://code.visualstudio.com/)

## `.vscode`

### [settings.json](https://code.visualstudio.com/docs/getstarted/settings#_settingsjson)

- `User settings`
- `Workspace settings` is `.vscode/settings.json`

### [extensions.json](https://code.visualstudio.com/docs/editor/extension-marketplace#_workspace-recommended-extensions)

```shell
code --list-extensions
```

### [launch.json](https://code.visualstudio.com/docs/editor/debugging#_launch-configurations)

## [Extensions](https://marketplace.visualstudio.com/)

### UML

- [Mermaid](https://marketplace.visualstudio.com/items?itemName=MermaidChart.vscode-mermaid-chart)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/Mermaid-Chart/vscode-mermaid-chart)
- [PlantUML](https://marketplace.visualstudio.com/items?itemName=jebbs.plantuml)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/qjebbs/vscode-plantuml)

#### [Mermaid](https://mermaid.ai/)

- [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/mermaid-js/mermaid)
  [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/Mermaid-Chart/vscode-mermaid-chart)

<details>
<summary><a href="https://mermaid.ai/open-source/syntax/gitgraph.html#gitgraph-diagrams">GitGraph Diagrams</a></summary>

```mermaid
---
title: Example Git diagram
---
gitGraph
   commit
   commit
   branch develop
   checkout develop
   commit
   commit
   checkout main
   merge develop
   commit
   commit
```

</details>

##### Preview in Markdown

- GitHub
- Visual Studio Code

#### [PlantUML](https://plantuml.com/)

- [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/plantuml/plantuml)
  [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/plantuml/plantuml-stdlib)

```plantuml
@startuml check version
version
@enduml

@startuml check stdlib
stdlib
@enduml
```

##### [stdlib](https://plantuml.com/stdlib)

###### awslib

- [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/awslabs/aws-icons-for-plantuml)

<details>
<summary>Sample of <u>awslib</u></summary>

```plantuml
@startuml use awslib

!include <awslib/AWSCommon>
!include <awslib/AWSSimplified>
!include <awslib/Groups/AWSCloud>
!include <awslib/ApplicationIntegration/EventBridge>
!include <awslib/Compute/Lambda>
!include <awslib/Database/Aurora>
!include <awslib/ManagementGovernance/SystemsManager>
!include <awslib/Storage/SimpleStorageService>

AWSCloudGroup(cloud, "AWS") {
  EventBridge(eb, "Amazon EventBridge", "")
  Lambda(lambda, "AWS Lambda", "")
  Aurora(database, "Aurora", "")
  SystemsManager(sm, "Parameter Store", "")
  SimpleStorageService(s3, "S3 Bucket", "")
}

eb-[dotted]r-> lambda: start
lambda -u-> sm: get
lambda -r-> s3: delete
lambda -d-> database: update
s3 --[hidden]d-> database

@enduml
```

</details>

<details>
<summary>Investigate <u>awslib</u></summary>

- [Lambda()](https://github.com/awslabs/aws-icons-for-plantuml/blob/v14.0/dist/Compute/Lambda.puml#L15-L16)
  ```txt
  <<Lambda>>
  e_label
  $LambdaIMG
  [e_techn]
  
  e_descr
  ```
  - [!include <awslib/Compute/Lambda>](https://github.com/awslabs/aws-icons-for-plantuml/blob/v14.0/dist/Compute/Lambda.puml)
- [AWSEntity](https://github.com/awslabs/aws-icons-for-plantuml/blob/v14.0/dist/AWSCommon.puml#L96-L102)
  ```plantuml
  rectangle
      "==e_label\n$AWSImg(e_sprite)\n//<size:TECHN_FONT_SIZE>[e_techn]</size>//\n\n e_descr"
      <<e_stereo>>
      as e_alias
  ```
  - [!include <awslib/AWSCommon>](https://github.com/awslabs/aws-icons-for-plantuml/blob/v14.0/dist/AWSCommon.puml)
- [AWSEntity](https://github.com/awslabs/aws-icons-for-plantuml/blob/v14.0/dist/AWSSimplified.puml#L23-L29) (Overwrite)
  - [!include <awslib/AWSSimplified>](https://github.com/awslabs/aws-icons-for-plantuml/blob/v14.0/dist/AWSSimplified.puml)
  - [hide stereotype](https://github.com/awslabs/aws-icons-for-plantuml/blob/v14.0/dist/AWSSimplified.puml#L7)
- [$AWSImg](https://github.com/awslabs/aws-icons-for-plantuml/blob/v14.0/dist/AWSCommon.puml#L88-L90)
  - [$LambdaIMG](https://github.com/awslabs/aws-icons-for-plantuml/blob/v14.0/dist/Compute/Lambda.puml#L10-L12)

</details>

### PDF

- [Markdown Snapshot PDF](https://marketplace.visualstudio.com/items?itemName=Shima.markdown-snapshot-pdf)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/qs990lab/markdown-snapshot-pdf-extension)

### Other

- [Diff Viewer](https://marketplace.visualstudio.com/items?itemName=caponetto.vscode-diff-viewer)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/caponetto/vscode-diff-viewer)