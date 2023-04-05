```mermaid
---
title: s3gw Architecture
---
flowchart LR;


  subgraph cluster [Kubernetes]
    direction TB;


    subgraph node1
      direction LR;

      s3gw-ui;

      disk2;
    end


    subgraph node2
      direction LR;

      s3gw --> volume[Longhorn Volume];

      disk1;
    end

    subgraph node3
      direction LR;

      subgraph ingress
        direction TB;

        i1[S3 ingress] --> s3gw;
        i2[UI ingress] --> s3gw-ui;
      end

      disk3;
    end

    
  end


  c1[S3 client];
  c2[Web client];

  c1 --> i1;
  c2 --> i2;

  s3gw-ui --> s3gw;
  volume --> disk1 & disk2 & disk3;
```