# AWS SAM — Serverless Application Model

> **學習目標**：理解 AWS SAM 是什麼及其解決的問題，能夠撰寫 SAM template.yaml 定義 Lambda + API Gateway + DynamoDB 應用，掌握 sam build / deploy / local 等核心指令，並了解 SAM 在 CI/CD 流程中的整合方式。

**相關筆記**：[[Cloud Computing]] | [[Github Actions]] | [[Jenkins]] | [[Docker]]

---

## 一、什麼是 AWS SAM？

> **白話比喻**：直接在 AWS Console 手動建立 Lambda + API Gateway + DynamoDB 就像「用滑鼠一個一個點」——步驟繁瑣、無法版本控制、難以重複在不同環境建立。AWS SAM 就像是「把這些設定都寫成一份說明書（YAML）」，之後只要把說明書交給 AWS，它自動幫你把全套系統建起來。

AWS SAM（Serverless Application Model）：
- **CloudFormation 的延伸**：SAM template 最終會轉換成 CloudFormation template 執行
- **專為 Serverless 設計**：Lambda、API Gateway、DynamoDB 等有更簡潔的語法
- **本機開發支援**：可以在本機模擬 Lambda 執行，不需要每次都部署到 AWS

| 不用 SAM | 用 SAM |
|---------|--------|
| AWS Console 手動建立每個資源 | 一份 YAML，一個指令部署全套 |
| 無版本控制 | Git 管理，歷史可追溯 |
| 不同環境（dev/prod）各自設定 | 用參數（Parameters）切換環境 |
| 本機 debug 困難 | `sam local invoke` 本機執行 Lambda |

---

## 二、SAM vs CloudFormation

> SAM 是 CloudFormation 的「語法糖（Syntactic Sugar）」

```yaml
# 同樣的 Lambda + API Gateway，用 CloudFormation 需要 ~80 行
# 用 SAM 只需要 ~15 行

# CloudFormation（冗長版）
Resources:
  MyLambdaFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: my-function
      Runtime: nodejs20.x
      Handler: index.handler
      Code:
        S3Bucket: my-bucket
        S3Key: my-function.zip
      Role: !GetAtt LambdaExecutionRole.Arn

  MyLambdaPermission:
    Type: AWS::Lambda::Permission
    # ... 更多設定

  MyApiGateway:
    Type: AWS::ApiGateway::RestApi
    # ... 更多設定（很長）

# SAM（簡潔版）
Resources:
  MyFunction:
    Type: AWS::Serverless::Function    ← SAM 的類型
    Properties:
      Handler: index.handler
      Runtime: nodejs20.x
      Events:
        Api:
          Type: Api
          Properties:
            Path: /hello
            Method: get
```

SAM 會在部署前自動把 `AWS::Serverless::*` 轉換成對應的 CloudFormation 資源。

---

## 三、SAM 專案結構

```
my-serverless-app/
├── template.yaml          ← SAM 設定檔（核心）
├── samconfig.toml         ← sam deploy 的預設參數
│
├── src/
│   ├── get-users/
│   │   ├── index.js       ← Lambda 函數程式碼
│   │   └── package.json
│   ├── create-user/
│   │   └── index.js
│   └── shared/            ← 共用的 Lambda Layer
│       └── utils.js
│
├── events/                ← 本機測試用的事件 JSON
│   ├── api-get.json
│   └── api-post.json
│
└── .aws-sam/              ← sam build 的輸出（自動產生）
```

---

## 四、template.yaml — 核心設定檔

### 完整範例：REST API + Lambda + DynamoDB

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31   # 宣告使用 SAM 語法

Description: User Management API

# 可在部署時傳入的參數
Parameters:
  Environment:
    Type: String
    Default: dev
    AllowedValues: [dev, staging, prod]

# 全域設定（套用到所有 Lambda，避免重複）
Globals:
  Function:
    Runtime: nodejs20.x
    Timeout: 30
    MemorySize: 256
    Environment:
      Variables:
        TABLE_NAME: !Ref UsersTable   # 注入 DynamoDB Table 名稱
        ENV: !Ref Environment

Resources:

  # ── Lambda 函數 ───────────────────────────────

  GetUsersFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: src/get-users/index.handler
      Description: 取得所有使用者
      Policies:
        - DynamoDBReadPolicy:           # SAM 內建的 IAM Policy 快捷方式
            TableName: !Ref UsersTable
      Events:
        GetUsers:
          Type: Api
          Properties:
            RestApiId: !Ref MyApi
            Path: /users
            Method: GET

  CreateUserFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: src/create-user/index.handler
      Description: 建立新使用者
      Policies:
        - DynamoDBWritePolicy:
            TableName: !Ref UsersTable
      Events:
        CreateUser:
          Type: Api
          Properties:
            RestApiId: !Ref MyApi
            Path: /users
            Method: POST

  # ── API Gateway ────────────────────────────────

  MyApi:
    Type: AWS::Serverless::Api
    Properties:
      StageName: !Ref Environment
      Cors:
        AllowMethods: "'GET,POST,PUT,DELETE,OPTIONS'"
        AllowHeaders: "'Content-Type,Authorization'"
        AllowOrigin: "'*'"

  # ── DynamoDB Table ─────────────────────────────

  UsersTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: !Sub "users-${Environment}"   # users-dev / users-prod
      BillingMode: PAY_PER_REQUEST              # 按用量計費（Serverless 友好）
      AttributeDefinitions:
        - AttributeName: userId
          AttributeType: S
      KeySchema:
        - AttributeName: userId
          KeyType: HASH

# 輸出（方便查看部署後的端點）
Outputs:
  ApiUrl:
    Description: API Gateway 的 URL
    Value: !Sub "https://${MyApi}.execute-api.${AWS::Region}.amazonaws.com/${Environment}"
  UsersTableName:
    Description: DynamoDB Table 名稱
    Value: !Ref UsersTable
```

---

## 五、Lambda 函數程式碼

```javascript
// src/get-users/index.js
const { DynamoDBClient, ScanCommand } = require('@aws-sdk/client-dynamodb');
const { unmarshall } = require('@aws-sdk/util-dynamodb');

const client = new DynamoDBClient({});

exports.handler = async (event) => {
  try {
    const result = await client.send(new ScanCommand({
      TableName: process.env.TABLE_NAME   // 從環境變數取得 Table 名稱
    }));

    const users = result.Items.map(item => unmarshall(item));

    return {
      statusCode: 200,
      headers: {
        'Content-Type': 'application/json',
        'Access-Control-Allow-Origin': '*'
      },
      body: JSON.stringify(users)
    };
  } catch (error) {
    console.error('Error:', error);
    return {
      statusCode: 500,
      body: JSON.stringify({ message: 'Internal Server Error' })
    };
  }
};
```

---

## 六、核心 SAM 指令

### 安裝 SAM CLI

```bash
# macOS
brew install aws-sam-cli

# 確認安裝
sam --version
```

### 建立新專案

```bash
# 互動式建立專案（選範本）
sam init

# 快速建立（Node.js API 範本）
sam init --runtime nodejs20.x --app-template hello-world --name my-app
```

### 建構（Build）

```bash
# 建構所有 Lambda 函數（安裝依賴、打包）
sam build

# 使用 Docker 建構（與 Lambda 執行環境一致）
sam build --use-container
```

### 本機測試

```bash
# 本機模擬 Lambda 執行（用事件 JSON 觸發）
sam local invoke GetUsersFunction --event events/api-get.json

# 本機啟動 API Gateway（可以用 curl 或 Postman 測試）
sam local start-api
# 預設在 http://localhost:3000

# 本機啟動 DynamoDB（需要 Docker）
docker run -p 8000:8000 amazon/dynamodb-local

# 測試
curl http://localhost:3000/users
```

### 部署

```bash
# 第一次部署（互動式，設定部署參數）
sam deploy --guided
# → 會詢問：Stack 名稱、Region、S3 Bucket、確認 IAM 變更等
# → 選項儲存到 samconfig.toml

# 之後的部署（使用 samconfig.toml 的設定）
sam deploy

# 指定參數部署
sam deploy --parameter-overrides Environment=prod

# 部署到特定環境
sam deploy --config-env prod
```

### 查看與清理

```bash
# 查看 Stack 輸出（包含 API URL）
sam list stack-outputs --stack-name my-app

# 查看部署的所有資源
aws cloudformation describe-stack-resources --stack-name my-app

# 查看 Lambda 的即時 Log
sam logs -n GetUsersFunction --stack-name my-app --tail

# 刪除整個 Stack（所有資源）
sam delete --stack-name my-app
```

---

## 七、samconfig.toml — 部署設定

```toml
# sam deploy --guided 會自動產生這個檔案
version = 0.1

[default.deploy.parameters]
stack_name = "my-serverless-app"
s3_bucket = "my-sam-artifacts-bucket"
s3_prefix = "my-serverless-app"
region = "ap-northeast-1"
confirm_changeset = true
capabilities = "CAPABILITY_IAM"
parameter_overrides = "Environment=dev"

# 多環境設定
[prod.deploy.parameters]
stack_name = "my-serverless-app-prod"
region = "ap-northeast-1"
parameter_overrides = "Environment=prod"
confirm_changeset = false    # 生產環境自動確認（CI/CD 用）
```

```bash
# 部署到 prod 環境
sam deploy --config-env prod
```

---

## 八、CI/CD 整合

### 搭配 GitHub Actions 自動部署

```yaml
# .github/workflows/deploy.yml
name: Deploy to AWS

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # 設定 AWS 認證（用 GitHub Secrets 儲存 Access Key）
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-1

      # 安裝 SAM CLI
      - uses: aws-actions/setup-sam@v2

      # 建構
      - name: Build
        run: sam build

      # 部署（不需要互動確認）
      - name: Deploy
        run: sam deploy --config-env prod --no-confirm-changeset
```

### 搭配 AWS CodePipeline（全 AWS 生態）

```
CodeCommit（或 GitHub）
    │ push
    ↓
CodePipeline
    ├── Source：取得程式碼
    ├── Build：CodeBuild 執行 sam build
    └── Deploy：CloudFormation 部署 SAM Stack
```

---

## 九、常用 SAM 資源類型速查

| SAM 資源 | 說明 | 對應 CloudFormation |
|---------|------|-------------------|
| `AWS::Serverless::Function` | Lambda 函數 | Lambda + IAM Role + Permission |
| `AWS::Serverless::Api` | API Gateway REST API | ApiGateway RestApi + Stage + Deployment |
| `AWS::Serverless::HttpApi` | API Gateway HTTP API（更便宜） | ApiGatewayV2 |
| `AWS::Serverless::SimpleTable` | 簡單的 DynamoDB Table | DynamoDB Table |
| `AWS::Serverless::LayerVersion` | Lambda Layer（共用依賴） | Lambda LayerVersion |
| `AWS::Serverless::StateMachine` | Step Functions 狀態機 | StepFunctions StateMachine |

---

## 十、知識地圖

```
AWS SAM 工作流程

  撰寫 template.yaml（定義架構）
  撰寫 Lambda 函數程式碼
          │
          ↓
  sam build（打包）
          │
          ↓
  sam local invoke / start-api（本機測試）
          │  測試通過
          ↓
  sam deploy（部署到 AWS）
          │
          ↓
  CloudFormation 建立/更新資源：
    ├── Lambda 函數
    ├── API Gateway（HTTP 端點）
    ├── DynamoDB Table（資料庫）
    └── IAM Roles（權限）

  SAM = CloudFormation + Serverless 語法糖
  底層是 CloudFormation，上層更簡潔
```

**延伸學習**：
- Serverless 概念 → [[Cloud Computing]]（Serverless 章節）
- CI/CD 整合 → [[Github Actions]] | [[Jenkins]]
- 容器化替代方案 → [[Docker]] | [[Kubernetes]]

---

## 十一、面試必答重點整理

> [!note] 要能說出的核心概念

1. **SAM 是什麼**：AWS 提供的 Serverless 應用框架，是 CloudFormation 的延伸，用更簡潔的 YAML 定義 Lambda + API Gateway + DynamoDB 等資源。

2. **SAM vs CloudFormation**：SAM 是語法糖，`AWS::Serverless::Function` 會自動展開成多個 CloudFormation 資源，減少重複設定。

3. **核心指令**：
   - `sam build`：打包程式碼與依賴
   - `sam local invoke / start-api`：本機測試
   - `sam deploy`：部署到 AWS（底層用 CloudFormation）

4. **CI/CD 整合**：在 GitHub Actions 中安裝 SAM CLI → `sam build` → `sam deploy --no-confirm-changeset`，配合 AWS 憑證 Secrets 自動部署。
