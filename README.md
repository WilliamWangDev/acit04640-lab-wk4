# ACIT 4640 - Week 4 Lab


## General Setup

### 1. Generate SSH Key Pair


```bash
ssh-keygen -t ed25519 -f ~/.ssh/ -C "web-key"
```


### 2. Update Cloud-Config with SSH Public Key

Edit `scripts/cloud-config.yaml` and replace it with the public key:

```bash
cat ~/.ssh/web-key.pub
```

Copy the output and paste it into `scripts/cloud-config.yaml`.

### 3. Initialize Terraform


```bash
terraform init
```

### 4. Format Configuration


```bash
terraform fmt
```

### 5. Validate Configuration


```bash
terraform validate
```

### 6. Plan Deployment


```bash
terraform plan
```


### 7. Apply Configuration

```bash
terraform apply
```

## Accessing the Instance


```bash
ssh -i ~/.ssh/web-key web@<public-ip>
```

Or using the DNS name:

```bash
ssh -i ~/.ssh/web-key web@<dns-name>
```


## Cleanup


```bash
terraform destroy
```
