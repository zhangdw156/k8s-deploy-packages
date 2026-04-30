# K8s + KubeSphere + KubeEdge 部署包

本仓库包含 Kubernetes、KubeSphere、KubeEdge 的部署所需文件和镜像清单。

## Release 内容

| 文件 | 说明 |
|------|------|
| `kubekey-v4.0.4-linux-amd64.tar.gz` | KubeKey 部署工具 |
| `images-manifest.json` | 镜像清单（原始镜像→阿里云镜像映射） |
| `kk-config-template.yaml` | KubeKey 配置模板 |
| `sysctl-99-kubernetes.conf` | IPv6禁用配置 |
| `deploy.sh` | 一键部署脚本 |
| `pull_images.sh` | 镜像拉取脚本 |

## 快速开始

```bash
# 1. 下载 Release 文件
wget https://github.com/zhangdw156/k8s-deploy-packages/releases/download/v2026.04/k8s-deploy-v2026.04.tar.gz
# 或 Gitee（国内更快）
wget https://gitee.com/zhangdw156/k8s-deploy-packages/releases/download/v2026.04/k8s-deploy-v2026.04.tar.gz

# 2. 解压
tar -xzf k8s-deploy-v2026.04.tar.gz

# 3. 执行部署（需要 SSH 免密和 sudo NOPASSWD 已配置）
./deploy.sh 192.168.1.221 192.168.1.222 192.168.1.223 gstria
```

## 前置要求

1. **Ubuntu 24.04** 系统
2. **SSH 免密登录** 已配置（所有节点之间）
3. **sudo NOPASSWD** 已配置
4. **swap** 已关闭
5. **防火墙** 已关闭或开放必要端口

## 版本信息

- Kubernetes: v1.28.0
- KubeSphere: v3.4.1
- KubeEdge: v1.13.0
- Calico: v3.28.5

## 镜像源

所有镜像使用国内可访问的镜像源：

| 原始源 | 镜像源 |
|--------|--------|
| registry.k8s.io | registry.cn-hangzhou.aliyuncs.com/google_containers |
| docker.io/calico | docker.m.daocloud.io/calico |
| docker.io/kubesphere | registry.cn-beijing.aliyuncs.com/kubesphereio |
| kubeedge | registry.cn-beijing.aliyuncs.com/kubesphereio |

## 访问信息

部署完成后：

- **KubeSphere Console**: http://<MASTER_IP>:30880
- **默认账号**: admin / P@88w0rd
- **K8s API**: https://<MASTER_IP>:6443
- **KubeEdge CloudHub**: <MASTER_IP>:30000-30004