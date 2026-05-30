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

- [PlantUML](https://marketplace.visualstudio.com/items?itemName=jebbs.plantuml)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/qjebbs/vscode-plantuml)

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

1. [Lambda](https://github.com/awslabs/aws-icons-for-plantuml/blob/v14.0/dist/Compute/Lambda.puml#L15-L16)
   - `Stereotype` is `<<Lambda>>`
   - `e_alias`
   - `e_label` is label.
   - `e_techn` is `[e_techn]`
   - `e_descr`
2. [!include <awslib/Compute/Lambda>](https://github.com/awslabs/aws-icons-for-plantuml/blob/v14.0/dist/Compute/Lambda.puml)
3. [AWSEntity](https://github.com/awslabs/aws-icons-for-plantuml/blob/v14.0/dist/AWSCommon.puml#L96-L102)
   - `e_stereo` outputs `<<e_stereo>>`
   - `e_label` outputs `e_label`
   - `e_alias`
   - `e_label` is label.
   - `e_techn` is `[e_techn]`
   - `e_descr`
4. [!include <awslib/AWSCommon>](https://github.com/awslabs/aws-icons-for-plantuml/blob/v14.0/dist/AWSCommon.puml)


</details>

### Other

- [Diff Viewer](https://marketplace.visualstudio.com/items?itemName=caponetto.vscode-diff-viewer)
  - [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/caponetto/vscode-diff-viewer)