1. 시작 템플릿 생성
    1. AMI 선택
        1. ubuntu EKS 중 kernel version, K8s version 맞는 것 선택
    2. ssh 접속을 위한 key pair 선택
    3. 사용자 데이터
        1. #!/bin/bash
           set -ex
            /etc/eks/bootstrap.sh SRE --kubelet-extra-args "--node-labels=alpha.eksctl.io/cluster-name=SRE,alpha.eksctl.io/nodegroup-     name=SRE,eks.amazonaws.com/nodegroup=SRE,eks.amazonaws.com/nodegroup-image=ami-0d9de9a0ba6ce7145"
