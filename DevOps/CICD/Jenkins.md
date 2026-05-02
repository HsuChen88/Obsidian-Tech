# Jenkins — CI/CD 自動化工具

> **學習目標**：理解 CI/CD 的核心概念，能讀懂並撰寫 Jenkinsfile 的 Declarative Pipeline 結構，並能說明 Jenkins 與 GitHub Actions 的定位差異。

**相關筆記**：[[Github Actions]] | [[Docker]] | [[Kubernetes]] | [[ArgoCD]]

---

## 一、什麼是 CI/CD？

> **白話比喻**：
> - 沒有 CI/CD：工程師寫完程式，手動測試、手動打包、手動上傳到伺服器，每次部署要花幾小時且容易出錯。
> - 有了 CI/CD：程式一 push 到 Git，自動測試、自動打包、自動部署，幾分鐘搞定。

| 縮寫 | 全名 | 說明 |
|------|------|------|
| **CI** | Continuous Integration | 持續整合：每次 push 程式碼，自動執行測試、建構，確保不會壞掉 |
| **CD** | Continuous Delivery | 持續交付：自動把測試通過的版本打包好，準備好隨時可部署 |
| **CD** | Continuous Deployment | 持續部署：更進一步，自動把版本部署到生產環境 |

```
開發者 push code
    │
    ↓
CI：自動測試 + 建構（不讓壞掉的程式碼進 main）
    │ 通過
    ↓
CD：自動部署到 staging / production
```

---

## 二、Jenkins 是什麼？

> **比喻**：Jenkins 是你自己架的「自動化流水線工廠」，什麼事情都要自己搭建和維護，但完全可以自己決定流水線的每個細節。

Jenkins 特點：

| 特點 | 說明 |
|------|------|
| **Self-hosted** | 裝在自己的伺服器上，資料不出公司 |
| **高度客製化** | 有數千個 Plugin，幾乎什麼都能整合 |
| **成熟穩定** | 開源超過 15 年，企業廣泛使用 |
| **需要維護** | 要自己管伺服器、更新、備份 |

---

## 三、Jenkins vs GitHub Actions

> 這是面試最常被問的比較。

| 比較項目 | Jenkins | GitHub Actions |
|---------|---------|----------------|
| **架構** | Self-hosted（自己管伺服器） | Cloud-hosted（GitHub 管） |
| **設定方式** | Jenkinsfile（Groovy DSL） | YAML workflow 檔案 |
| **成本** | 伺服器費用（但軟體免費） | 有免費額度，超過付費 |
| **維護負擔** | 高（升級、備份、擴容） | 低（GitHub 負責） |
| **與 GitHub 整合** | 需要額外設定 | 原生整合，PR 觸發極方便 |
| **私有環境** | 可存取內部網路 | 需要 Self-hosted Runner |
| **Plugin 生態** | 極豐富（數千個） | Action Marketplace（持續成長） |

**選擇原則**：
- 程式碼在 GitHub + 不需要存取內網 → **GitHub Actions** 更簡單
- 企業內部、需要存取內部資源、已有 Jenkins 基礎設施 → **Jenkins**

---

## 四、Declarative Pipeline 結構

Jenkins 有兩種 Pipeline 語法，現代推薦用 **Declarative Pipeline**（更有結構、更易讀）。

### 基本骨架

```groovy
pipeline {
    agent any              // 在哪裡執行（any = 任意可用的 agent）

    environment {          // 環境變數
        APP_NAME = 'my-app'
        DOCKER_REGISTRY = 'registry.example.com'
    }

    stages {               // 流水線的所有階段

        stage('Checkout') {           // 每個 stage 是一個步驟
            steps {
                checkout scm          // 從 Git 拉程式碼
            }
        }

        stage('Test') {
            steps {
                sh 'npm install'
                sh 'npm test'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t ${APP_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'kubectl apply -f k8s/'
            }
        }
    }

    post {                 // 流水線結束後的動作
        success {
            echo 'Pipeline 成功！'
            // slackSend message: "✅ 部署成功"
        }
        failure {
            echo 'Pipeline 失敗！'
            // slackSend message: "❌ 部署失敗"
        }
        always {
            cleanWs()      // 清理工作空間
        }
    }
}
```

### 四個核心區塊

| 區塊 | 必填 | 說明 |
|------|------|------|
| `pipeline` | 是 | 整個 Jenkinsfile 的根容器 |
| `agent` | 是 | 指定在哪個機器/容器上執行 |
| `stages` | 是 | 包含所有 `stage` |
| `steps` | 是（在 stage 內） | 每個 stage 裡的具體指令 |
| `post` | 否 | pipeline 結束後的清理/通知 |
| `environment` | 否 | 定義環境變數 |
| `when` | 否 | 條件執行（只有 main branch 才 deploy） |

---

## 五、常用進階語法

### agent — 指定執行環境

```groovy
// 在任意可用的 agent 上執行
agent any

// 在有特定 label 的 agent 上執行
agent { label 'linux-builder' }

// 在 Docker 容器內執行（隔離環境）
agent {
    docker {
        image 'node:20-alpine'
        args '-v /var/run/docker.sock:/var/run/docker.sock'
    }
}

// Kubernetes Pod 作為 agent
agent {
    kubernetes {
        yaml """
        spec:
          containers:
          - name: node
            image: node:20
        """
    }
}
```

### when — 條件執行

```groovy
stage('Deploy to Production') {
    when {
        branch 'main'          // 只有 main branch 才執行
    }
    steps {
        sh './deploy.sh prod'
    }
}

stage('Deploy to Staging') {
    when {
        anyOf {
            branch 'develop'
            branch 'staging'
        }
    }
    steps {
        sh './deploy.sh staging'
    }
}
```

### credentials — 取用 Jenkins 儲存的秘密

```groovy
environment {
    DOCKER_CREDS = credentials('docker-hub-credentials')  // Jenkins Credentials ID
}

steps {
    sh 'docker login -u $DOCKER_CREDS_USR -p $DOCKER_CREDS_PSW'
}
```

### parallel — 並行執行加速

```groovy
stage('Tests') {
    parallel {
        stage('Unit Tests') {
            steps { sh 'npm run test:unit' }
        }
        stage('Integration Tests') {
            steps { sh 'npm run test:integration' }
        }
        stage('Lint') {
            steps { sh 'npm run lint' }
        }
    }
}
```

---

## 六、完整的 CI/CD Jenkinsfile 範例

```groovy
pipeline {
    agent any

    environment {
        APP_NAME    = 'my-app'
        REGISTRY    = 'registry.example.com'
        IMAGE_TAG   = "${REGISTRY}/${APP_NAME}:${BUILD_NUMBER}"
        KUBE_CONFIG = credentials('k8s-kubeconfig')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            agent { docker { image 'node:20-alpine' } }
            steps {
                sh 'npm ci'
                sh 'npm test'
            }
            post {
                always {
                    junit 'test-results/*.xml'   // 發布測試報告
                }
            }
        }

        stage('Build & Push Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'registry-creds',
                    usernameVariable: 'REG_USER',
                    passwordVariable: 'REG_PASS'
                )]) {
                    sh """
                        docker build -t ${IMAGE_TAG} .
                        docker login ${REGISTRY} -u ${REG_USER} -p ${REG_PASS}
                        docker push ${IMAGE_TAG}
                    """
                }
            }
        }

        stage('Deploy to Staging') {
            steps {
                sh "helm upgrade --install ${APP_NAME} ./chart --set image.tag=${BUILD_NUMBER} -n staging"
            }
        }

        stage('Deploy to Production') {
            when { branch 'main' }
            input {
                message '確認要部署到 Production？'
                ok '確認部署'
            }
            steps {
                sh "helm upgrade --install ${APP_NAME} ./chart --set image.tag=${BUILD_NUMBER} -n production"
            }
        }
    }

    post {
        success { echo "✅ Build ${BUILD_NUMBER} 部署成功" }
        failure { echo "❌ Build ${BUILD_NUMBER} 失敗，請查看 log" }
    }
}
```

---

## 七、知識地圖

```
Jenkins CI/CD 流程

  Git Push / PR
      │
      ↓
  Jenkins Pipeline（Jenkinsfile）
      │
      ├── stage: Test    → 跑測試
      ├── stage: Build   → docker build → push Image
      ├── stage: Staging → helm deploy
      └── stage: Prod    → 人工確認 → helm deploy
                                         │
                                         ↓
                                    Kubernetes（[[Kubernetes]]）
```

**延伸學習**：
- GitHub 原生 CI/CD → [[Github Actions]]
- GitOps 部署 → [[ArgoCD]]
- 容器化建構 → [[Docker]]
- K8s 部署 → [[Helm]]
