Overview of the highlevel architecture of a three-node Kubernetes cluster with two instances of the s3gw deployed on top of longhorn. One instance has the UI enabled, the other instance does not have the UI enabled.

```mermaid
---
title: s3gw Architecture
---
flowchart LR;


  subgraph cluster [Kubernetes]
    direction TB;


    subgraph node1[Node 1]
      direction LR;

      s3gw-ui1[s3gw-ui];

      subgraph storage1
        direction TB;

        disk1;
        disk2;
      end
    end


    subgraph node2[Node 2]
      direction LR;

      s3gw1[s3gw 1];
      volume1[Longhorn Volume 1];

      subgraph storage2
        direction TB;

        disk3;
        disk4;
      end
    end

    subgraph node3[Node 3]
      direction LR;

      s3gw2[s3gw 2];
      volume2[Longhorn Volume 2];

      subgraph storage4
        direction TB;

        disk5;
        disk6;
      end
    end

    subgraph ingress[Ingress]
      subgraph ingress1[s3gw 1 ingress]
        direction TB;

        i1[endpoint-1.s3.kubernetes.cluster];
        i2[ui-1.s3.kubernetes.cluster];
      end

      subgraph ingress2[s3gw 2 ingress]
        direction TB;
        i3[endpoint-2.s3.kubernetes.cluster];
      end
    end
  end

  c1[S3 client];
  c2[Web client];

  c1 --> i1 --> s3gw1 --> volume1;
  c2 --> i2 --> s3gw-ui1;
  c1 --> i3 --> s3gw2 --> volume2;

  s3gw-ui1 --> s3gw1;
  volume1 --> disk1 & disk3 & disk5;
  volume2 --> disk2 & disk4 & disk6;
```