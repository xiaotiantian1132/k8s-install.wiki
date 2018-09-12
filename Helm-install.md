# Helm 安装

## client：

[desired version](https://github.com/kubernetes/helm/releases)

     1：Download your desired version 
     2：Unpack it (tar -zxvf helm-v2.10.0-linux-amd64.tgz)
     3：Find the helm binary in the unpacked directory, and move it to its desired destination (mv linux-amd64/helm /usr/local/bin/helm)
     
## tiller权限创建置

     $ kubectl create serviceaccount --namespace kube-system tiller
     $ kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller

## server： 

     使用阿里云镜像安装并把默认仓库设置为阿里云上的镜像仓库
     $ helm init --upgrade --tiller-image registry.cn-hangzhou.aliyuncs.com/google_containers/tiller:v2.9.1 --stable-repo-url https://kubernetes.oss-cn-hangzhou.aliyuncs.com/charts

## 为tiller设置serviceAccount：
     $ kubectl patch deploy --namespace kube-system tiller-deploy -p '{"spec":{"template":{"spec":{"serviceAccount":"tiller"}}}}'

## helm卸载：

     $ helm reset -f
