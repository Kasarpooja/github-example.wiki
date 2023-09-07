# ALB INGRESS SETUP STEPS - 
- In below commands please replace `<cluster-name>`, `<aws-region>` and `<policy_arn>` accordingly.
- Sample 
    - `<cluster-name> : production-xyz-cluster` , 
    - `<aws-region> : us-east-1`
- Find solutions of any Error at the bottom of this Wiki.



## 1. Tag the subnets. 

Tagging subnets is used, so that Load Balancer can identify them as per ALB type.Use Terraform or do it from AWS Management Console
- All subnets in your VPC should be tagged as below -
```yaml
Key: kubernetes.io/cluster/<cluster-name>  |  Value: shared
```



- If deploying Internet-Facing ALB then, only Public-Subnets needs to be tagged, as below:
```yaml
Key: kubernetes.io/role/elb  |  Value: 1
```


- If deploying Internal ALB then, only Private subnets needs to be tagged as below -
```yaml
Key: kubernetes.io/role/internal-elb  |  Value: 1
```


* After tagging open ubuntu/macOS terminal and follow below instructions - 



## 2. Connect to respective-cluster from CLI and Enable respective VPN(if any)
* Update eks kubeconfig on local using below command on your ubuntu/macOS terminal - 
```yaml
aws eks update-kubeconfig --name <cluster-name> --region <aws-region>
```


3. Install aws-load-balancer-controller if haven't already -
   - Check already installed or not by
     ```yaml
     helm ls -n kube-system | grep load-balancer
     ```
   - If aws-load-balancer-controller is present then [skip to this part](https://github.com/clouddrove/yaac/wiki/ISTIO-DOCS#:~:text=Now%20create%20a%20namespace%20istio%2Dsystem%20if%20haven%27t%20already%20by%20following%20below%20commands%20%2D)
### Create IAM OIDC provider
**Need of OIDC** - 
  * You can configure an Application Load Balancer to securely authenticate users as they access your applications. 
  * This enables you to offload the work of authenticating users to your load balancer so that your applications can focus on their business logic.

```console
eksctl utils associate-iam-oidc-provider \
    --region ${AWS_REGION} \
    --cluster ${CLUSTER_NAME} \
    --approve
```



### Create an IAM policy -
* **Need of IAM Policy** -
  - It will be used by the AWS Load Balancer Controller.
  - This policy will be later associated to the Kubernetes Service Account and will allow the controller pods to create and manage the ELB’s resources in your AWS account for you.
```console
aws iam create-policy \
	--policy-name AWSLoadBalancerControllerIAMPolicy \
	--policy-document https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json
```

* **If above command throws any error then follow below steps** -
    1. Download iam_policy.json file, get image-tag from [HERE](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html#:~:text=All%20other%20AWS%20Regions)
    ```console
    curl -o iam-policy.json https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/{image-tag}/docs/install/iam_policy.json
    ``` 
    2. Create the policy using below command OR Create Policy using AWS Management Console and Paste the JSON content of above downloaded iam_policy.json-
    ```bash
     aws iam create-policy \
	--policy-name AWSLoadBalancerControllerIAMPolicy \
	--policy-document 
    '{
    <paste_content_of_iam.policy.json_here>
    <remove-first-and-last-curly-brackets>
    }'
    ```



### Create an IAM role and ServiceAccount
**Need of IAM role and ServiceAccount** -
* Applications must sign their AWS API requests with AWS credentials. 
* IAM roles for service accounts provide the ability to manage credentials for your applications
```yaml
eksctl create iamserviceaccount --cluster ${CLUSTER_NAME} --namespace kube-system --region ${AWS_REGION} --name aws-load-balancer-controller --attach-policy-arn arn:aws:iam::${ACCOUNT_ID}:policy/AWSLoadBalancerControllerIAMPolicy --override-existing-serviceaccounts --approve
```






### Install the TargetGroupBinding CRDs :  
- Download the [CRD file](https://github.com/aws/eks-charts/blob/master/stable/aws-load-balancer-controller/crds/crds.yaml) or copy the content of CRD-file and create a crds.yaml.
- You can apply any yaml file using 2-ways
   1. Go to directory where crds.yaml file is and use - `kubectl apply -f crds.yaml`
   2. Specify a full path while apply command - `kubectl apply -f /path/from/current/directory/to/crds.yaml`

```yaml
kubectl apply -f crds.yaml
```
Check crd applied or not via following command
```yaml
kubectl get crd
```

### Deploy aws-load-balancer-controller Helm chart
- Use below commands one by one -
```console
helm repo add eks https://aws.github.io/eks-charts
```

- Replace 
    - CLUSTER_NAME with your cluster
    - LBC_VERSION with current lbc-version. eg: `image.tag="v2.4.7"` same as [above](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html#:~:text=All%20other%20AWS%20Regions) image-tag in below command -
```console		
helm upgrade -i aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system --set clusterName=<CLUSTER_NAME> --set serviceAccount.create=false --set serviceAccount.name=aws-load-balancer-controller --set image.tag="<LBC_VERSION>" --set replicaCount=1
```
- To verify alb-controller is created or not, use this command : `kubectl get pods -A` and look for the `aws-load-balancer-controller` in `kube-system` namespace, look for the `AGE` to check when it is created.


- TO DELETE ALB and ROLLOUT (if needed) Otherwise SKIP to [HERE](https://github.com/clouddrove/yaac/wiki/ISTIO-DOCS#:~:text=Now%20create%20a%20namespace%20istio%2Dsystem%20if%20haven%27t%20already%20by%20following%20below%20commands) - 
```console
helm ls -n kube-system
```
```console
helm uninstall -n kube-system <aws-load-balancer-controller-name>
```
```console
kubectl -n kube-system rollout status deployment <aws-load-balancer-controller-name>
```


## 3. Deploy ISTIO Ingress using HELM -
- Create a namespace `istio-system` if haven't already by following below commands - 
```console
kubectl create namespace istio-system --dry-run=client -o yaml | kubectl apply -f -
```
- After creating namespace add istio-repo using below command -
```console
helm repo add istio https://istio-release.storage.googleapis.com/charts && helm repo update
```
```console
helm upgrade -i istio-base istio/base -n istio-system
```
```console
helm upgrade -i istiod istio/istiod -n istio-system --wait
```






- Download Istio-ingress helmchart from [HERE](https://drive.google.com/file/d/1e2zCjUyjh0F-7SWThIct-LK9jvPJBFQE/view?usp=share_link) 
- check path for `chart` and `ingress_values.yaml` in below command carefully
```console
helm upgrade -i -n istio-system istio-ingress ./istio-ingress-helm-chart/chart_istio-ingress/ -f ./istio-ingress-helm-chart/values_istion-config/common/ingress_values.yaml
```

-

- In test-ingress.yaml change
  - ARN
  - Change value of `alb.ingress.kubernetes.io/scheme:` to -
    - `internet-facing`    : If creating Public or External ALB
    - `internal`           : If creating Private or Internal ALB
  - Sample code -
    ```yaml
    metadata:
      name: istio-ingress-internal 
      namespace: istio-system
      annotations:
        alb.ingress.kubernetes.io/scheme: internet-facing
    ```
- Check path and execute below command to apply ingress.yaml (use way-1 or way-2 specified [HERE](https://github.com/clouddrove/yaac/wiki/ISTIO-DOCS#:~:text=You%20can%20apply%20any%20yaml%20file%20using%202%2Dways)
```console
kubectl apply -f ./istio-ingress-helm-chart/values_istion-config/test/test-ingress.yaml -n istio-system
```


- Open and Edit  `tools-main/istio-config/common/gateway.yaml` file to change host entries -
- Change : spec.servers.host -
```yaml
spec:
  servers:
  - hosts:
    - "test.clouddrove.com"    # <--- Edit hosts as per your need 
    - "*.test.clouddrove.com"  # <--- You can add multiple hosts like this. It will work for hosts [help.test.clouddrove.com, hello.test.clouddrove.com]
    - "*.clouddrove.com"       # <--- It will work for hosts [support.clouddrove.com, contact.clouddrove.com]
```
- Check path and execute this command - 
```cosnole
kubectl apply -f ./istio-ingress-helm-chart/values_istion-config/common/gateway.yaml -n istio-system
```

## 4. To enable monitoring add Prometheus and Jaeger -
- See tools-main/charts/istio/samples/addons/prometheus.yaml & jaeger.yaml file.
- Check path and execute : 
```console
kubectl apply -f ./istio-ingress-helm-chart/values_istion-config/test/monitoring/prometheus.yaml
``` 
```console
kubectl apply -f kubectl apply -f /istio-ingress-helm-chart/values_istion-config/test/monitoring/jaeger.yaml
```  



- When deploying application with ingress sometime we get error -
> "failed calling webhook "vingress.elbv2.k8s.aws": the server could not find the requested resource" 


- then follow below steps -
```bash
kubectl delete validatingwebhookconfigurations aws-load-balancer-webhook -n kube-system
```

- After above command, deploy application again and it will work.



### How to add ingress in other services
- Add below Annotations in ingres.yaml:
- Replace-  _certificate-arn:_  accordingly
```yaml
metadata:
  annotations:
    # Type of ELB [alb/nlb/clb, nginx]
    kubernetes.io/ingress.class: alb
    
    # Can be `ip` or `instance`
    alb.ingress.kubernetes.io/target-type: ip

    alb.ingress.kubernetes.io/group.name: search-app-ingress

    # Can be [internal / internet-facing ]
    alb.ingress.kubernetes.io/scheme: internal

    # use TLS registered to our domain, ALB will terminate the certificate
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:REGION:ACCOUNT_ID:certificate/CERTIFICATE_ID

    # Respond to both ports
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS":443}]'

    # redirect to port 80 to port 443
    alb.ingress.kubernetes.io/actions.ssl-redirect: '{"Type": "redirect", "RedirectConfig": { "Protocol": "HTTPS", "Port": "443", "StatusCode": "HTTP_301"}}'

```
### For http to https redirect:
- Add `path:` and `backend:` `services:` in ingress.yaml under `paths:` section
```yaml
spec:
  rules:
    - host:
      http:
        paths:
          - path: {{ . }}
            pathType: Prefix
            backend:
              service:
                name: ssl-redirect
                port:
                  name: use-annotation
```
- also change apiversion
```yaml
apiVersion: networking.k8s.io/v1
```

## 5. To Setup KIALI Dashboard -
  - Add Kiali helm repository - 
  ```console
  helm repo add kiali https://kiali.org/helm-charts && helm repo update
  ```
  - Edit istio-ingress-helm-chart/values_istion-config/common/`kiali-values.yaml` file and add hosts accordingly. See reference [HERE](https://github.com/clouddrove/yaac/wiki/ISTIO-DOCS#6-to-add-multiple-host-entry:~:text=virtualServiceName%20%2Dn%20namespaceName-,as%20shown%20below%20%2D,-spec%3A%0A%20%20gateways)
  ```console
  helm upgrade -i -n istio-system kiali-server kiali/kiali-server -f ./istio-ingress-helm-chart/values_istion-config/common/kiali-values.yaml
  ```

  - Create Virtual-Serivice to access your application. Add host entry in `test-kiali-vs.yaml` same as your application URL -
  ```console
  kubectl apply -f ./istio-ingress-helm-chart/values_istion-config/test/kiali/test-kiali-vs.yaml -n istio-system
  ```
  ```console
  kubectl label namespace stage istio-injection=enabled --overwrite
  ```
## 6. TO ADD MULTIPLE HOST ENTRY

#### 1. Add  hosts entry shown as below inside the `gateway.yaml` file under the `spec` section - 
* asterisk `*` stands for WILDCARD. eg: `www.hostname.com`, `help.hostname.com`, `support.hostname.com`
```yaml
spec:
  servers:
  - hosts:
    - "*.hostname.com"     
    - "hostname.com"
``` 
* since asterisk does not include dot `.` so we have to add `hostname.com` separately.

#### 2. You have to edit VirtualService 'hosts' section as well -
   * In terminal / CLI: `kubectl get vs -A`
   * edit gateway entry. `kubectl edit vs virtualServiceName -n namespaceName`
   * as shown below -
   ```yaml
   spec:
     gateways:
      - istio-system/istio-gateway
     hosts:
      - www.hostname.com
      - hostname.com
   ```
#### 3. To view kiali dashboard, edit virtual-service's file. (filename eg: envname-kiali-vs.yaml) file name may differ in your case.
* Add dash URL under hosts section.
```yaml
spec:
  hosts:
    - dash.clouddrove.com
```

## 7. Create a Private/ Internal istio-ingress using same HelmChart
- Edit `./istio-ingress-helm-chart/values_istion-config/test/test-ingress.yaml` file and change following details
  ```yaml
  metadata:
  name: istio-ingress  # <----- Change name
  ```
  - If you have `load-balancer-name` and `group-name` annotation in your test-ingress.yaml file then change them also to new.
  ```yaml
      alb.ingress.kubernetes.io/group.name: anyname-internal
      alb.ingress.kubernetes.io/load-balancer-name: anyname-internal
  ```
  


***

## ISSUES / ERRORS
 
- **ERROR** 
   - Sometimes the pod of alb-ingress is not able to be created - 
   - For solution read the errors carefully and search it anywhere in this wiki.
   - Solution: Check serviceaccount is this created properly. Also please check subnets also if there you attached tags or not



- **ERROR** 
     - Sometimes alb not created when service deployed
     - Solution: Redeployed helm alb-controller again 



- **ERROR** 
     - Get webhook "ebv2...." error
     - Solution: Redeployed helm alb-controller again



- **ERROR** 
     - If any DNS have * like *.example.com then get issue other DNS not pointed to proper pod
     - Solution: If you get this issue please add these * type DNS in load balancer rules add in second last position


- **ERROR**  -  WebIdentityErr
```console
{"level":"error","ts":1678290447.4636054,"logger":"controller.ingress","msg":"Reconciler error","name":"dataprofit-ingress","namespace":"","error":"WebIdentityErr: failed to retrieve credentials\ncaused by: RequestError: send request failed\ncaused by: Post \"https://sts.eu-west-1.amazonaws.com/\": dial tcp 172.21.181.246:443: i/o timeout"}
```
- **Solution:** 
   - Before going to the [SOLUTION](https://github.com/clouddrove/yaac/wiki/ISTIO-DOCS#:~:text=debug%20such%20things-,SOLUTION,-%3A%2D) you can troubleshoot the issue using below steps - 

   - create an debug-ubuntu-pod using this [manifest](https://downey.io/notes/dev/ubuntu-sleep-pod-yaml/#:~:text=what%20you%20need!-,apiVersion%3A%20v1%0Akind%3A%20Pod%0Ametadata%3A%0A%20%20name%3A%20ubuntu%0A%20%20labels%3A%0A%20%20%20%20app%3A%20ubuntu%0Aspec%3A%0A%20%20containers%3A%0A%20%20%2D%20image%3A%20ubuntu%0A%20%20%20%20command%3A%0A%20%20%20%20%20%20%2D%20%22sleep%22%0A%20%20%20%20%20%20%2D%20%22604800%22%0A%20%20%20%20imagePullPolicy%3A%20IfNotPresent%0A%20%20%20%20name%3A%20ubuntu%0A%20%20restartPolicy%3A%20Always,-applying%20the%20yaml)
       - `vim ubuntu-pod.yaml` and paste the content of above manifest.
       - add the serviceAcount field 
         ```yaml
            spec:
              serviceAccountName: aws-load-balancer-controller
         ```
       - kubectl apply -f ubuntu-pod.yaml -n kube-system
   - go inside the pod -
     ```console
        kubectl exec -it ubuntu -n kube-system /bin/bash
     ```
   - install telnet -
     ```bash
        apt-get update
        apt-get install telnet -y
     ```
  - try to telnet the sts.eu-west-1.awsamazon.com
    ```bash
       telnet sts.eu-west-1.awsamazon.com 443
    ```

   SOLUTION:-
    - In VPC got Endpoints (from the LHS sidebar)
    - Search sts endpoint
    - Select sts endpoint and goto Secuirty-Groups
    - Click on Security-Group showing (say sg-111xxx)(it will redirect to new page)
    - Add your node-group's EC2-instance's security group as a rule in this sg-111xxx security-group. 

    - now try to telnet again.   Success ? :grinning: 
    - use this ubuntu-pod in your cluster to debug such things
***
### Still facing problems / errors ? You can ask from [Author](https://github.com/clouddrove/yaac/wiki/ISTIO-DOCS/_history#:~:text=d5d13c5-,Created%20this%20wiki,-as%20solution%20to) of this Wiki :blush: . 

