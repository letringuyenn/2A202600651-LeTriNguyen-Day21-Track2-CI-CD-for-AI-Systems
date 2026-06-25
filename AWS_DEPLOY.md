# AWS Deployment Guide

Tai lieu nay di theo repo hien tai: luu data/model tren S3, phuc vu model tren EC2, va deploy bang GitHub Actions.

## 1. Can co truoc

- Python 3.12 cho local repo nay
- AWS account
- AWS CLI v2
- GitHub repo chua project
- Mot key pair EC2 de SSH

Theo AWS docs, tren Windows co the cai AWS CLI bang MSI:

```powershell
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
aws --version
```

Sau do cau hinh:

```powershell
aws configure
```

Nhap:

- AWS Access Key ID
- AWS Secret Access Key
- Default region name, vi du `ap-southeast-1`
- Default output format: `json`

## 2. Tao S3 bucket

Chon mot ten bucket duy nhat toan cau, vi du `vinuni-mlops-yourname-2026`.

Neu bucket o `us-east-1`:

```powershell
aws s3api create-bucket --bucket vinuni-mlops-yourname-2026 --region us-east-1
```

Neu bucket o region khac, vi du `ap-southeast-1`:

```powershell
aws s3api create-bucket `
  --bucket vinuni-mlops-yourname-2026 `
  --region ap-southeast-1 `
  --create-bucket-configuration LocationConstraint=ap-southeast-1
```

## 3. Cau hinh DVC voi S3

Repo nay da duoc doi sang `dvc[s3]`.

```powershell
dvc init
dvc remote add -d myremote s3://vinuni-mlops-yourname-2026/dvc
dvc remote modify myremote region ap-southeast-1
```

Theo docs DVC, remote S3 co the dung AWS CLI config hoac env vars. Neu da `aws configure` thi thuong khong can them gi nua.

Track du lieu:

```powershell
dvc add data/train_phase1.csv
dvc add data/eval.csv
dvc add data/train_phase2.csv
dvc push
```

## 4. Tao EC2

Tao security group mo:

- `22` cho SSH
- `8000` cho FastAPI

Tao instance Ubuntu 22.04, loai nho la du cho lab, vi du `t3.small`.

Ban co the tao bang console AWS cho nhanh. Neu da quen CLI thi lenh co dang:

```powershell
aws ec2 run-instances `
  --image-id <AMI_UBUNTU_22_04> `
  --instance-type t3.small `
  --key-name <TEN_KEY_PAIR> `
  --security-group-ids <SG_ID> `
  --subnet-id <SUBNET_ID> `
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=mlops-serve}]"
```

Lay public IP cua EC2 roi SSH vao:

```bash
ssh -i <path-to-key>.pem ubuntu@<EC2_PUBLIC_IP>
```

## 5. Cai moi truong tren EC2

Trong EC2:

```bash
sudo apt update
sudo apt install -y python3-pip
mkdir -p ~/models ~/src
pip3 install fastapi uvicorn scikit-learn joblib boto3
```

Copy file API len EC2:

```powershell
scp -i <path-to-key>.pem src/serve.py ubuntu@<EC2_PUBLIC_IP>:~/src/serve.py
```

Neu EC2 dung IAM role co quyen doc S3 thi khong can copy access key len may. Day la cach nen dung.

## 6. Tao IAM role cho EC2

Gan IAM role vao EC2 voi quyen toi thieu:

- `s3:GetObject`
- `s3:ListBucket`

Neu muon don gian cho lab, co the cap role doc bucket model.

Model se duoc doc tu key:

```text
models/latest/model.pkl
```

## 7. Tao systemd service tren EC2

SSH vao EC2 va tao service:

```bash
sudo tee /etc/systemd/system/mlops-serve.service > /dev/null <<'EOF'
[Unit]
Description=MLOps Model Inference Server
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu
Environment="S3_BUCKET=vinuni-mlops-yourname-2026"
Environment="AWS_REGION=ap-southeast-1"
Environment="S3_MODEL_KEY=models/latest/model.pkl"
ExecStart=/usr/bin/python3 /home/ubuntu/src/serve.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable mlops-serve
```

Chua can `start` neu model chua duoc upload len S3.

## 8. GitHub Actions cho AWS

Workflow da duoc doi sang AWS OIDC trong:

- `.github/workflows/mlops.yml`

Ban can tao IAM role cho GitHub Actions voi quyen:

- `s3:GetObject`
- `s3:PutObject`
- `s3:ListBucket`
- `s3:DeleteObject`

Va trust policy cho GitHub OIDC.

GitHub secrets can co:

- `AWS_ROLE_ARN`
- `AWS_REGION`
- `S3_BUCKET`
- `VM_HOST`
- `VM_USER`
- `VM_SSH_KEY`

`VM_USER` voi Ubuntu thuong la `ubuntu`.

## 9. Lan chay dau tien

Local:

```powershell
python generate_data.py
python src/train.py
pytest tests/ -v
git add .
git commit -m "feat: complete mlops lab for aws"
git push origin main
```

Sau khi pipeline upload model len S3, SSH vao EC2 va start service:

```bash
sudo systemctl start mlops-serve
sudo systemctl status mlops-serve
```

Test:

```bash
curl http://<EC2_PUBLIC_IP>:8000/health
curl -X POST http://<EC2_PUBLIC_IP>:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"features": [7.4, 0.70, 0.00, 1.9, 0.076, 11.0, 34.0, 0.9978, 3.51, 0.56, 9.4, 0]}'
```

## 10. Khi co du lieu moi

```powershell
python add_new_data.py
dvc add data/train_phase1.csv
dvc push
git add data/train_phase1.csv.dvc
git commit -m "data: add new training data"
git push origin main
```

Pipeline se:

- test
- train
- eval gate
- upload model len S3
- SSH vao EC2 va restart service
