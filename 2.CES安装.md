## CES安装



1. 下载脚本

   ```
   wget https://raw.githubusercontent.com/f5devcentral/container-egress-service/main/installation/install.sh	
   ```

2. 编辑`install.sh`脚本，根据实际环境编辑以下变量值

   ```
   BIGIP_URL=${BIGIP_URL:-192.168.50.254}        # IP address of Big-IP server. CES pod will connect this IP.
   BIGIP_USERNAME=${BIGIP_USERNAME:-admin}       # BigIP username
   BIGIP_PASSWORD=${BIGIP_PASSWORD:-f5selab2018} # BigIP password
   BIGIP_INSECURE=${BIGIP_INSECURE:-true} 				# ignore Big-IP TLS error
   
   K8S_NAMESPACE=${K8S_NAMESPACE:-kube-system}   # namespace in which the controller will be deployed. This ns
   																							# also will be for global policy
   ```

3. 在实际环境部署中，您还需编辑脚本中`[Step 4]`的相关设置。本部分的参数设定将在专门的章节介绍。

   但如果仅做功能性评估，可保持安装脚本原样。

4. 执行脚本进行安装

   `bash install.sh`



## 验证

1. 确认脚本执行过程无错误。

2. 校验以下内容

   ```
   [root@ovnmaster kube-ovn-new]# kubectl get crd | grep egress
   clusteregressrules.kubeovn.io     2021-10-12T07:13:29Z
   namespaceegressrules.kubeovn.io   2021-10-12T07:13:29Z
   serviceegressrules.kubeovn.io     2021-10-12T07:13:29Z
   ```

   ```
   [root@ovnmaster kube-ovn-new]# kubectl get sa -A | grep ces
   kube-system       ces-controller                       1         42d
   ```

   ```
   [root@ovnmaster kube-ovn-new]# kubectl get clusterrolebindings -A | grep ces
   ces-controller                                         42d
   ```

   ```
   [root@ovnmaster kube-ovn-new]# kubectl get cm -A | grep ces
   kube-system   ces-controller-configmap             2      42d
   ```

   ```
   [root@ovnmaster kube-ovn-new]# kubectl get pod -A | grep ces
   kube-system   ces-controller-745bf7498d-ztb6b                  1/1     Running   0          18d
   ```

3. 如上述安装及验证无误，则控制器安装成功。

   

## 下一步

了解`ces-controller-configmap`(即安装脚本中的step 4)的参数配置

