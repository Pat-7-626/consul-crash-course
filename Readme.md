### Demo project accompanying a [Consul crash course video](https://www.youtube.com/watch?v=s3I1kKKfjtQ) on YouTube

---

Screen Shots

![cluster](screenshots/cluster.png)
![addon](screenshots/addon.png)
![instances](screenshots/instances.png)
![pod_node_svc](screenshots/pod_node_svc.png)
![onlineboutique](screenshots/onlineboutique.png)
![services](screenshots/services.png)
![logs](screenshots/logs.png)
![services2](screenshots/services2.png)
![payment](screenshots/payment.png)
![cluster2](screenshots/cluster2.png)
![point](screenshots/point.png)
![install](screenshots/install.png)
![get_all](screenshots/get_all.png)
![crd](screenshots/crd.png)
![svc](screenshots/svc.png)
![2_service](screenshots/2_service.png)
![mesh](screenshots/mesh.png)
![peer](screenshots/peer.png)

---

Terraform commands to execute the script

```sh
# initialise project & download providers
terraform init

# preview what will be created with apply & see if any errors
terraform plan

# exeucute with preview
terraform apply -var-file terraform.tfvars

# execute without preview
terraform apply -var-file terraform.tfvars -auto-approve

# destroy everything
terraform destroy

# show resources and components from current state
terraform state list
```

#### Get access to EKS cluster

```sh
# install and configure awscli with access creds
aws configure

# check existing clusters list
aws eks list-clusters --region eu-central-1 --output table --query 'clusters'

# check config of specific cluster - VPC config shows whether public access enabled on cluster API endpoint
aws eks describe-cluster --region eu-central-1 --name myapp-eks-cluster4 --query 'cluster.resourcesVpcConfig'

# create kubeconfig file for cluster in ~/.kube
aws eks update-kubeconfig --region eu-central-1 --name myapp-eks-cluster4

# test configuration
kubectl get svc
```
