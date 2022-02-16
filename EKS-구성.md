1. 시작 템플릿 생성
   1. AMI 선택
      1. ubuntu EKS 중 kernel version, K8s version 맞는 것 선택
   2. ssh 접속을 위한 key pair 선택
   3. 사용자 데이터
        ```
          #!/bin/bash
          set -ex
          /etc/eks/bootstrap.sh SRE --kubelet-extra-args "--node-labels=alpha.eksctl.io/cluster-name=SRE,alpha.eksctl.io/nodegroup-name=SRE,eks.amazonaws.com/nodegroup=SRE,eks.amazonaws.com/nodegroup-image=ami-0d9de9a0ba6ce7145"
        ```
       1. cluster, nodegroup, ami image 정보 정확히 기재
2. EKS cluster 및 nodegroup 생성
   1. 위에 기재한 이름으로 생성
3. node ssh 접속 열기
   1. ec2 instance 보안 inbound 규칙 추가
      1. 22번 포트 모든 소스에 대하여 open
4. name-tcp module loading
   1. linux extra module pkg install


