Welcome to the basic-information wiki!
Here is a simple flow chart:

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "id": 1,
      "properties": {
        "ID": 0
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
              [-90,35],
              [-90,30],
              [-85,30],
              [-85,35],
              [-90,35]
          ]
        ]
      }
    }
  ]
}
```

``` mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant A as Authorization Server
    participant R as Resource Server

    U->>C: 1. ログイン要求
    C->>A: 2. 認可コードリクエスト
    A->>U: 3. 認可コード付きリダイレクト
    U->>C: 4. 認可コードをクライアントへ
    C->>A: 5. 認可コードとクライアント情報を送信
    A->>C: 6. アクセストークンとリフレッシュトークンを発行
    C->>R: 7. アクセストークンを使用してリソースへアクセス
    R->>C: 8. 要求されたリソースを返す
```

``` mermaid
gantt
  Completed task :crit, done,    t1, 2022-01-03, 3d
  Active task    :      active,  t2, after t1,   3d
  Future task    :               t3, after t2,   5d
  Future task2   :                               3d
```

``` mermaid
graph LR
  いのき --> ボンバイエ
  ボンバイエ --> いのき
```

``` mermaid
sequenceDiagram
  actor User
  User ->> モニター: 暗証番号を入力
```

``` mermaid
graph TB
    %% Pattern 1: Lightsail
    subgraph "Pattern 1: Lightsail構成"
        DNS1[Route 53] -->|DNS解決| LS1[Lightsail Instance]
        LS1 -->|自動バックアップ| S3_1[(S3 Backup)]
        ACM1[ACM証明書] -.->|SSL| LS1
        CW1[CloudWatch] -.->|監視| LS1
        subgraph Lightsail Instance
            Web1[Laravel] --> DB1[(MySQL)]
        end
    end
```

``` mermaid
graph TB
    %% Pattern 2: EC2 + RDS
    subgraph "Pattern 2: EC2 + RDS構成"
        DNS2[Route 53] -->|DNS解決| ALB2[ALB]
        ALB2 -->|転送| EC2_2[EC2 Instance]
        EC2_2 -->|接続| RDS2[(RDS)]
        ACM2[ACM証明書] -.->|SSL| ALB2
        CW2[CloudWatch] -.->|監視| EC2_2
        CW2 -.->|監視| RDS2
        RDS2 -->|自動バックアップ| S3_2[(S3 Backup)]
        subgraph VPC
            subgraph "Public Subnet"
                ALB2
                EC2_2
            end
            subgraph "Private Subnet"
                RDS2
            end
        end
    end
```

``` mermaid
graph TB
    %% Pattern 3: Elastic Beanstalk
    subgraph "Pattern 3: Elastic Beanstalk構成"
        DNS3[Route 53] -->|DNS解決| EB3[Elastic Beanstalk Environment]
        ACM3[ACM証明書] -.->|SSL| EB3
        CW3[CloudWatch] -.->|監視| EB3
        subgraph "Elastic Beanstalk"
            ALB3[ALB] -->|転送| EC2_3[EC2 Instance]
            EC2_3 -->|接続| RDS3[(RDS)]
            RDS3 -->|自動バックアップ| S3_3[(S3 Backup)]
        end
    end
```