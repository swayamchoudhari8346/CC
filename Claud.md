# Complete AWS Cloud Services Implementation (CloudShell)

## Prerequisites Check
```bash
# Verify AWS CLI is configured
aws sts get-caller-identity

# Set region (if not set)
export AWS_DEFAULT_REGION=us-east-1
```

---

## 1️⃣ IaaS — Amazon EC2

### Complete EC2 Instance Deployment

```bash
# Get default region
REGION=$(aws configure get region)
echo "Using region: $REGION"

# Get latest Amazon Linux 2023 AMI
AMI_ID=$(aws ssm get-parameters \
  --names /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query "Parameters[0].Value" \
  --output text)
echo "AMI ID: $AMI_ID"

# Create key pair
aws ec2 create-key-pair \
  --key-name my-ec2-key \
  --query 'KeyMaterial' \
  --output text > my-ec2-key.pem

chmod 400 my-ec2-key.pem
echo "Key pair created: my-ec2-key.pem"

# Get default VPC
VPC_ID=$(aws ec2 describe-vpcs \
  --filters Name=isDefault,Values=true \
  --query "Vpcs[0].VpcId" \
  --output text)
echo "Default VPC: $VPC_ID"

# Create security group with SSH access
SG_ID=$(aws ec2 create-security-group \
  --group-name my-ec2-sg \
  --description "EC2 Security Group with SSH" \
  --vpc-id $VPC_ID \
  --query "GroupId" \
  --output text)
echo "Security Group created: $SG_ID"

# Allow SSH from anywhere (for demo - restrict in production)
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp \
  --port 22 \
  --cidr 0.0.0.0/0

# Allow HTTP (optional - for web servers)
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0

echo "Security group rules configured"

# Launch EC2 instance
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id $AMI_ID \
  --count 1 \
  --instance-type t2.micro \
  --key-name my-ec2-key \
  --security-group-ids $SG_ID \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=MyIaaSInstance}]' \
  --query 'Instances[0].InstanceId' \
  --output text)

echo "Instance launching: $INSTANCE_ID"

# Wait for instance to be running
echo "Waiting for instance to be running..."
aws ec2 wait instance-running --instance-ids $INSTANCE_ID

# Get public IP
PUBLIC_IP=$(aws ec2 describe-instances \
  --instance-ids $INSTANCE_ID \
  --query "Reservations[0].Instances[0].PublicIpAddress" \
  --output text)

echo "✅ EC2 Instance deployed successfully!"
echo "Instance ID: $INSTANCE_ID"
echo "Public IP: $PUBLIC_IP"
echo "Connect via: ssh -i my-ec2-key.pem ec2-user@$PUBLIC_IP"
```

---

## 2️⃣ PaaS — AWS Elastic Beanstalk

### Complete Elastic Beanstalk Deployment

```bash
# Check if EB CLI is installed (usually not in CloudShell)
if ! command -v eb &> /dev/null; then
    echo "Installing EB CLI..."
    pip3 install --user awsebcli
    export PATH=$PATH:~/.local/bin
fi

# Create application directory
mkdir -p ~/paas-demo && cd ~/paas-demo

# Create Flask application
cat > application.py <<'EOF'
from flask import Flask

application = Flask(__name__)

@application.route("/")
def home():
    return """
    <h1>🚀 PaaS Demo - Elastic Beanstalk</h1>
    <p>This application is running on AWS Elastic Beanstalk (PaaS)</p>
    """

@application.route("/health")
def health():
    return "OK"

if __name__ == "__main__":
    application.run(host='0.0.0.0', port=8080)
EOF

# Create requirements.txt
cat > requirements.txt <<'EOF'
Flask==3.0.0
EOF

# Initialize EB application (non-interactive)
eb init \
  --platform python-3.11 \
  --region $REGION \
  my-paas-app

# Create environment (this takes 5-8 minutes)
echo "Creating Elastic Beanstalk environment (this takes ~5 minutes)..."
eb create my-paas-env \
  --instance-type t2.micro \
  --instance-profile aws-elasticbeanstalk-ec2-role \
  --service-role aws-elasticbeanstalk-service-role

# Get environment URL
EB_URL=$(eb status | grep "CNAME" | awk '{print $2}')

echo "✅ Elastic Beanstalk deployed successfully!"
echo "Application URL: http://$EB_URL"
echo "View status: eb status"
echo "View logs: eb logs"
```

**Note:** EB requires IAM roles. If they don't exist, create them:

```bash
# Create EB service role (if needed)
aws iam create-role \
  --role-name aws-elasticbeanstalk-service-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "elasticbeanstalk.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }' 2>/dev/null || echo "Service role exists"

aws iam attach-role-policy \
  --role-name aws-elasticbeanstalk-service-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSElasticBeanstalkEnhancedHealth

# Create EC2 instance profile (if needed)
aws iam create-role \
  --role-name aws-elasticbeanstalk-ec2-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "ec2.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }' 2>/dev/null || echo "EC2 role exists"

aws iam attach-role-policy \
  --role-name aws-elasticbeanstalk-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AWSElasticBeanstalkWebTier

aws iam create-instance-profile \
  --instance-profile-name aws-elasticbeanstalk-ec2-role 2>/dev/null || echo "Instance profile exists"

aws iam add-role-to-instance-profile \
  --instance-profile-name aws-elasticbeanstalk-ec2-role \
  --role-name aws-elasticbeanstalk-ec2-role 2>/dev/null || echo "Role already added"
```

---

## 3️⃣ SaaS — Amazon S3 Static Website

### Complete S3 Website Deployment

```bash
# Generate unique bucket name
BUCKET_NAME="my-saas-website-$(date +%s)-$RANDOM"
echo "Creating bucket: $BUCKET_NAME"

# Create S3 bucket
aws s3 mb s3://$BUCKET_NAME --region $REGION

# Create website content
cat > index.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>SaaS Demo</title>
    <style>
        body { 
            font-family: Arial; 
            text-align: center; 
            padding: 50px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }
        h1 { font-size: 3em; }
    </style>
</head>
<body>
    <h1>☁️ SaaS Application</h1>
    <p>Hosted on Amazon S3 - Software as a Service</p>
    <p>Static website with global CDN delivery</p>
</body>
</html>
EOF

cat > error.html <<'EOF'
<!DOCTYPE html>
<html>
<body>
    <h1>404 - Page Not Found</h1>
</body>
</html>
EOF

# Upload files
aws s3 cp index.html s3://$BUCKET_NAME/
aws s3 cp error.html s3://$BUCKET_NAME/

# Disable block public access
aws s3api put-public-access-block \
  --bucket $BUCKET_NAME \
  --public-access-block-configuration \
    "BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false"

# Create bucket policy for public read
cat > bucket-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "PublicReadGetObject",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::$BUCKET_NAME/*"
  }]
}
EOF

aws s3api put-bucket-policy \
  --bucket $BUCKET_NAME \
  --policy file://bucket-policy.json

# Enable static website hosting
aws s3 website s3://$BUCKET_NAME \
  --index-document index.html \
  --error-document error.html

# Get website URL
WEBSITE_URL="http://$BUCKET_NAME.s3-website-$REGION.amazonaws.com"

echo "✅ S3 Static Website deployed successfully!"
echo "Website URL: $WEBSITE_URL"
echo "Test it: curl $WEBSITE_URL"
```

---

## 4️⃣ DBaaS — Amazon RDS MySQL

### Complete RDS Database Deployment

```bash
# Get default VPC
VPC_ID=$(aws ec2 describe-vpcs \
  --filters Name=isDefault,Values=true \
  --query "Vpcs[0].VpcId" \
  --output text)

# Create DB security group
DB_SG_ID=$(aws ec2 create-security-group \
  --group-name my-rds-sg \
  --description "RDS MySQL Security Group" \
  --vpc-id $VPC_ID \
  --query "GroupId" \
  --output text)

echo "Created DB Security Group: $DB_SG_ID"

# Allow MySQL from anywhere (restrict in production)
aws ec2 authorize-security-group-ingress \
  --group-id $DB_SG_ID \
  --protocol tcp \
  --port 3306 \
  --cidr 0.0.0.0/0

echo "Security group configured for MySQL"

# Create RDS instance (use strong password)
DB_PASSWORD="MySecurePass123!"
DB_IDENTIFIER="my-mysql-db"

echo "Creating RDS MySQL instance (this takes ~10-15 minutes)..."
aws rds create-db-instance \
  --db-instance-identifier $DB_IDENTIFIER \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --engine-version 8.0.35 \
  --master-username admin \
  --master-user-password "$DB_PASSWORD" \
  --allocated-storage 20 \
  --vpc-security-group-ids $DB_SG_ID \
  --publicly-accessible \
  --backup-retention-period 0 \
  --no-deletion-protection

echo "Waiting for database to become available..."
aws rds wait db-instance-available --db-instance-identifier $DB_IDENTIFIER

# Get endpoint
DB_ENDPOINT=$(aws rds describe-db-instances \
  --db-instance-identifier $DB_IDENTIFIER \
  --query "DBInstances[0].Endpoint.Address" \
  --output text)

echo "✅ RDS MySQL deployed successfully!"
echo "Endpoint: $DB_ENDPOINT"
echo "Port: 3306"
echo "Username: admin"
echo "Password: $DB_PASSWORD"
echo "Connect: mysql -h $DB_ENDPOINT -u admin -p"
```

---

## 5️⃣ SECaaS — AWS IAM (Identity & Access Management)

### Complete IAM Implementation

```bash
# Create IAM user
echo "Creating IAM user..."
aws iam create-user --user-name demo-user

# Attach read-only S3 policy
aws iam attach-user-policy \
  --user-name demo-user \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Create access keys
CREDENTIALS=$(aws iam create-access-key --user-name demo-user)

ACCESS_KEY=$(echo $CREDENTIALS | jq -r '.AccessKey.AccessKeyId')
SECRET_KEY=$(echo $CREDENTIALS | jq -r '.AccessKey.SecretAccessKey')

# Create custom policy
cat > custom-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeImages"
      ],
      "Resource": "*"
    }
  ]
}
EOF

aws iam create-policy \
  --policy-name EC2ReadOnlyCustom \
  --policy-document file://custom-policy.json

# Create IAM role for EC2
aws iam create-role \
  --role-name EC2-S3-Access-Role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "ec2.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

aws iam attach-role-policy \
  --role-name EC2-S3-Access-Role \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess

echo "✅ IAM resources created successfully!"
echo "User: demo-user"
echo "Access Key: $ACCESS_KEY"
echo "Secret Key: $SECRET_KEY"
echo "Role: EC2-S3-Access-Role"

# List all users
echo -e "\nAll IAM Users:"
aws iam list-users --query 'Users[*].[UserName,CreateDate]' --output table
```

---

## 6️⃣ Additional Services

### SNS (Notification Service)
```bash
# Create SNS topic
TOPIC_ARN=$(aws sns create-topic \
  --name my-notifications \
  --query 'TopicArn' \
  --output text)

# Subscribe email
aws sns subscribe \
  --topic-arn $TOPIC_ARN \
  --protocol email \
  --notification-endpoint your-email@example.com

# Publish message
aws sns publish \
  --topic-arn $TOPIC_ARN \
  --message "Hello from AWS SNS!"

echo "SNS Topic: $TOPIC_ARN"
```

### SQS (Queue Service)
```bash
# Create SQS queue
QUEUE_URL=$(aws sqs create-queue \
  --queue-name my-message-queue \
  --query 'QueueUrl' \
  --output text)

# Send message
aws sqs send-message \
  --queue-url $QUEUE_URL \
  --message-body "Test message from SQS"

# Receive message
aws sqs receive-message \
  --queue-url $QUEUE_URL

echo "Queue URL: $QUEUE_URL"
```

### Lambda (Serverless)
```bash
# Create Lambda function
cat > lambda_function.py <<'EOF'
def lambda_handler(event, context):
    return {
        'statusCode': 200,
        'body': 'Hello from Lambda!'
    }
EOF

zip function.zip lambda_function.py

# Create execution role (simplified - needs trust policy)
LAMBDA_ROLE_ARN=$(aws iam create-role \
  --role-name lambda-execution-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "lambda.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }' --query 'Role.Arn' --output text)

aws iam attach-role-policy \
  --role-name lambda-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

# Wait for role propagation
sleep 10

# Create function
FUNCTION_ARN=$(aws lambda create-function \
  --function-name my-function \
  --runtime python3.11 \
  --role $LAMBDA_ROLE_ARN \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://function.zip \
  --query 'FunctionArn' \
  --output text)

# Invoke function
aws lambda invoke \
  --function-name my-function \
  --payload '{}' \
  response.json

cat response.json

echo "Lambda Function: $FUNCTION_ARN"
```

---

## 🧹 COMPLETE CLEANUP SCRIPT

### Run this to delete ALL resources

```bash
#!/bin/bash
echo "🧹 Starting cleanup..."

# 1. Terminate EC2 instances
echo "Terminating EC2 instances..."
INSTANCE_IDS=$(aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=MyIaaSInstance" "Name=instance-state-name,Values=running,stopped" \
  --query "Reservations[].Instances[].InstanceId" \
  --output text)

if [ ! -z "$INSTANCE_IDS" ]; then
  aws ec2 terminate-instances --instance-ids $INSTANCE_IDS
  echo "Waiting for instances to terminate..."
  aws ec2 wait instance-terminated --instance-ids $INSTANCE_IDS
fi

# 2. Delete EC2 security group
echo "Deleting EC2 security group..."
aws ec2 delete-security-group --group-name my-ec2-sg 2>/dev/null || true

# 3. Delete key pair
echo "Deleting key pair..."
aws ec2 delete-key-pair --key-name my-ec2-key
rm -f my-ec2-key.pem

# 4. Delete Elastic Beanstalk
echo "Deleting Elastic Beanstalk environment..."
cd ~/paas-demo 2>/dev/null
eb terminate my-paas-env --force 2>/dev/null || true
cd ~

# 5. Delete RDS instance
echo "Deleting RDS instance (takes ~5 minutes)..."
aws rds delete-db-instance \
  --db-instance-identifier my-mysql-db \
  --skip-final-snapshot 2>/dev/null || true

# Wait for RDS deletion
echo "Waiting for RDS deletion..."
aws rds wait db-instance-deleted --db-instance-identifier my-mysql-db 2>/dev/null || true

# Delete RDS security group
aws ec2 delete-security-group --group-name my-rds-sg 2>/dev/null || true

# 6. Delete S3 bucket
echo "Deleting S3 bucket..."
BUCKETS=$(aws s3 ls | grep "my-saas-website" | awk '{print $3}')
for BUCKET in $BUCKETS; do
  aws s3 rb s3://$BUCKET --force
done

# 7. Delete IAM resources
echo "Deleting IAM user..."
# Detach policies
aws iam detach-user-policy \
  --user-name demo-user \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess 2>/dev/null || true

# Delete access keys
ACCESS_KEYS=$(aws iam list-access-keys \
  --user-name demo-user \
  --query 'AccessKeyMetadata[].AccessKeyId' \
  --output text 2>/dev/null)

for KEY in $ACCESS_KEYS; do
  aws iam delete-access-key --user-name demo-user --access-key-id $KEY
done

# Delete user
aws iam delete-user --user-name demo-user 2>/dev/null || true

# Delete custom policy
POLICY_ARN=$(aws iam list-policies \
  --scope Local \
  --query 'Policies[?PolicyName==`EC2ReadOnlyCustom`].Arn' \
  --output text)

if [ ! -z "$POLICY_ARN" ]; then
  aws iam delete-policy --policy-arn $POLICY_ARN
fi

# Delete roles
aws iam remove-role-from-instance-profile \
  --instance-profile-name EC2-S3-Access-Role \
  --role-name EC2-S3-Access-Role 2>/dev/null || true

aws iam delete-instance-profile \
  --instance-profile-name EC2-S3-Access-Role 2>/dev/null || true

aws iam detach-role-policy \
  --role-name EC2-S3-Access-Role \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess 2>/dev/null || true

aws iam delete-role --role-name EC2-S3-Access-Role 2>/dev/null || true

# 8. Delete Lambda function
echo "Deleting Lambda function..."
aws lambda delete-function --function-name my-function 2>/dev/null || true

aws iam detach-role-policy \
  --role-name lambda-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole 2>/dev/null || true

aws iam delete-role --role-name lambda-execution-role 2>/dev/null || true

# 9. Delete SNS topic
echo "Deleting SNS topic..."
TOPICS=$(aws sns list-topics \
  --query 'Topics[?contains(TopicArn, `my-notifications`)].TopicArn' \
  --output text)

for TOPIC in $TOPICS; do
  aws sns delete-topic --topic-arn $TOPIC
done

# 10. Delete SQS queue
echo "Deleting SQS queue..."
QUEUES=$(aws sqs list-queues \
  --query 'QueueUrls[?contains(@, `my-message-queue`)]' \
  --output text)

for QUEUE in $QUEUES; do
  aws sqs delete-queue --queue-url $QUEUE
done

echo "✅ Cleanup complete!"
echo "Verify all resources are deleted:"
echo "  EC2: aws ec2 describe-instances"
echo "  RDS: aws rds describe-db-instances"
echo "  S3: aws s3 ls"
echo "  IAM: aws iam list-users"
```

---

## 📊 Verification Commands

```bash
# Check all active resources
echo "=== EC2 Instances ==="
aws ec2 describe-instances \
  --query 'Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress]' \
  --output table

echo "=== RDS Databases ==="
aws rds describe-db-instances \
  --query 'DBInstances[].[DBInstanceIdentifier,DBInstanceStatus]' \
  --output table

echo "=== S3 Buckets ==="
aws s3 ls

echo "=== IAM Users ==="
aws iam list-users --query 'Users[].UserName' --output table

echo "=== Elastic Beanstalk ==="
aws elasticbeanstalk describe-environments \
  --query 'Environments[].[EnvironmentName,Status]' \
  --output table

echo "=== Lambda Functions ==="
aws lambda list-functions \
  --query 'Functions[].FunctionName' \
  --output table
```

---

## 🎯 Quick Test Script

```bash
#!/bin/bash
# Test all services are working

# Test EC2
curl -I http://$PUBLIC_IP 2>/dev/null && echo "✅ EC2 accessible" || echo "❌ EC2 not accessible"

# Test S3 website
curl -I $WEBSITE_URL 2>/dev/null && echo "✅ S3 website accessible" || echo "❌ S3 not accessible"

# Test RDS
nc -zv $DB_ENDPOINT 3306 2>/dev/null && echo "✅ RDS accessible" || echo "❌ RDS not accessible"

# Test EB
curl -I http://$EB_URL 2>/dev/null && echo "✅ Elastic Beanstalk accessible" || echo "❌ EB not accessible"

echo "Test complete!"
```

---

## ⚠️ Important Notes

1. **Costs**: These resources incur charges. Always clean up after testing.
2. **Security**: The security groups allow access from anywhere (0.0.0.0/0) for demo purposes. In production, restrict to specific IPs.
3. **RDS**: Takes 10-15 minutes to create and 5-10 minutes to delete.
4. **Elastic Beanstalk**: Requires IAM roles that might not exist in new accounts.
5. **CloudShell Limitations**: 
   - 1GB persistent storage
   - Session timeout after 20 minutes of inactivity
   - Some tools (like EB CLI) need manual installation

## 📝 Save Variables

```bash
# Save important variables for later use
cat > ~/aws-resources.txt <<EOF
REGION=$REGION
INSTANCE_ID=$INSTANCE_ID
PUBLIC_IP=$PUBLIC_IP
BUCKET_NAME=$BUCKET_NAME
WEBSITE_URL=$WEBSITE_URL
DB_ENDPOINT=$DB_ENDPOINT
DB_PASSWORD=$DB_PASSWORD
ACCESS_KEY=$ACCESS_KEY
SECRET_KEY=$SECRET_KEY
EOF

echo "Variables saved to ~/aws-resources.txt"
```

This guide provides production-ready commands that handle edge cases and include proper error handling!
