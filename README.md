# ☁️ AWS Infrastructure as Code via CLI
This project demonstrates the complete deployment of a secure, custom VPC environment on AWS using only the **AWS Command Line Interface (AWS CLI)**. 

# 🔑 IAM Role Configuration for EC2 (AWS Console Guide)

This guide documents the manual process of creating an IAM Role with **AdministratorAccess** and attaching it to an EC2 instance via the AWS Management Console.

## 🚀 Setup Instructions

### 1. Create the IAM Role
1. Log in to the [IAM Console](https://amazon.com).
2. In the left navigation pane, choose **Roles**, then click **Create role**.
3. **Select trusted entity**:
   - Entity type: **AWS service**.
   - Service or use case: **EC2**.
   - Click **Next**.
4. **Add permissions**:
   - Search for **AdministratorAccess** in the policy list.
   - Select the checkbox next to the policy name.
   - Click **Next**.
5. **Name, review, and create**:
   - **Role name**: `EC2-Admin-Role`.
   - **Description**: "Allows EC2 instances to call AWS services with Admin permissions."
   - Click **Create role**.

### 2. Attach the Role to an EC2 Instance
1. Open the [EC2 Console](https://amazon.com).
2. In the left navigation pane, choose **Instances**.
3. Select your target instance (e.g., `WebServer_cli`).
4. Click the **Actions** button at the top right.
5. Navigate to **Security** > **Modify IAM role**.
6. Select `EC2-Admin-Role` from the dropdown list.
7. Click **Update IAM role**.

---

## 🏗️ Architecture Overview- **VPC**: `10.0.0.0/16` (VPC_cli)
- **Subnets**: 1 Public (`10.0.1.0/24`), 1 Private (`10.0.2.0/24`)- **Routing**: Internet Gateway for public access, isolated private routing.- **Security**: Custom Security Group allowing SSH (22) and HTTP (80).- **Compute**: EC2 t2.micro (Ubuntu 24.04).
---## 🛠️ Step-by-Step Deployment### 1. Networking: VPC & Subnets
# Create the VPC
```
aws ec2 create-vpc --cidr-block 10.0.0.0/16 --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=VPC_cli}]'
```
<img width="692" height="349" alt="image" src="https://github.com/user-attachments/assets/0238ddfb-e72c-4268-9410-aaa5d718c622" />
<img width="691" height="296" alt="image" src="https://github.com/user-attachments/assets/a27357c0-cb30-4979-b2cc-bad66121da1a" />


# Create Public Subnet
```
aws ec2 create-subnet --vpc-id vpc-0e81e6ce3db961f36 --cidr-block 10.0.1.0/24 --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=Public_Subnet_cli}]'
```
<img width="691" height="380" alt="image" src="https://github.com/user-attachments/assets/d306deb9-21bd-46d7-adb1-7963a300f5d4" />

# Create Private Subnet
```
aws ec2 create-subnet --vpc-id vpc-0e81e6ce3db961f36 --cidr-block 10.0.2.0/24 --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=Private_Subnet_cli}]'
```
<img width="692" height="461" alt="image" src="https://github.com/user-attachments/assets/3b106bba-31ac-4bd1-8bd1-a9c9baf977d7" />

Subnets

<img width="691" height="218" alt="image" src="https://github.com/user-attachments/assets/46489dd4-94b7-4e1c-a79f-d6b0d78efe39" />

# Enable Public IPs on the Public Subnet
aws ec2 modify-subnet-attribute --subnet-id subnet-0bc1c5b4e4927ca76 --map-public-ip-on-launch
```
### 2. Connectivity: Internet Gateway (IGW)```bash
# Create and Attach IGW
aws ec2 create-internet-gateway --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=IGW_cli}]'
aws ec2 attach-internet-gateway --internet-gateway-id igw-09f42deed8343277d --vpc-id vpc-0e81e6ce3db961f36
```
<img width="692" height="216" alt="image" src="https://github.com/user-attachments/assets/3ac027fc-7b0b-49e4-8b52-981168e0357e" />
Attach Internet Gateway
<img width="692" height="39" alt="image" src="https://github.com/user-attachments/assets/7ade49ac-0235-465a-8f3e-3d0731486bed" />




### 3. Routing: Route Tables
# Configure Public Routing
```
aws ec2 create-route-table --vpc-id vpc-0e81e6ce3db961f36 --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=Public_RT_cli}]'
aws ec2 create-route --route-table-id rtb-06a5093d18c421266 --destination-cidr-block 0.0.0.0/0 --gateway-id igw-09f42deed8343277d
aws ec2 associate-route-table --subnet-id subnet-0bc1c5b4e4927ca76 --route-table-id rtb-06a5093d18c421266
```
Create Route Table
<img width="692" height="318" alt="image" src="https://github.com/user-attachments/assets/0bbf7d8a-ed26-40de-b59b-af431d3b8bd8" />

Associate Route Table
<img width="692" height="123" alt="image" src="https://github.com/user-attachments/assets/7720541e-fb47-4cb5-86ff-3a4f72aaa34f" />

# Configure Private Routing
```
aws ec2 create-tags --resources rtb-085e72f3c0aa6e3bb --tags Key=Name,Value=Private_RT_cli
aws ec2 associate-route-table --subnet-id subnet-02b74a58480fcb342 --route-table-id rtb-085e72f3c0aa6e3bb
```
Route Table


<img width="691" height="196" alt="image" src="https://github.com/user-attachments/assets/688f1c80-916a-4811-8d28-a90bac502bc2" />

### 4. Security: Security Groups
# Create Security Group
```
aws ec2 create-security-group --group-name WebAccessSG --description "Allow SSH and HTTP" --vpc-id vpc-0e81e6ce3db961f36
aws ec2 create-tags --resources sg-03bb4b17560fd304c --tags Key=Name,Value=WebAccessSG_cli

```
<img width="692" height="100" alt="image" src="https://github.com/user-attachments/assets/316f5482-c8cd-43c9-a3dd-23f2eac91148" />

# Authorize Inbound Traffic
```
aws ec2 authorize-security-group-ingress --group-id sg-03bb4b17560fd304c --protocol tcp --port 22 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id sg-03bb4b17560fd304c --protocol tcp --port 80 --cidr 0.0.0.0/0
```
Allow port 22

<img width="692" height="233" alt="image" src="https://github.com/user-attachments/assets/08957f04-7564-4b24-8a3e-4caad5b2c2fc" />
Allow port 80

<img width="692" height="203" alt="image" src="https://github.com/user-attachments/assets/d0be5b14-a412-453e-b973-0ff0733a850d" />

<img width="692" height="221" alt="image" src="https://github.com/user-attachments/assets/542db058-6360-4542-b186-d427f5f48719" />




## 📋 Infrastructure Resource Summary
The following resources were provisioned using the AWS CLI in the us-east-1 region:

| Resource Type | Name (Tag) | Resource ID | Primary Attribute |
|---|---|---|---|
| 🌐 VPC | VPC_cli | vpc-0e81e6ce3db961f36 | CIDR: 10.0.0.0/16 |
| 🔓 Public Subnet | Public_Subnet_cli | subnet-0bc1c5b4e4927ca76 | CIDR: 10.0.1.0/24 |
| 🔒 Private Subnet | Private_Subnet_cli | subnet-02b74a58480fcb342 | CIDR: 10.0.2.0/24 |
| 🛣️ Internet Gateway | IGW_cli | igw-09f42deed8343277d | Status: Attached |
| 🗺️ Public Route Table | Public_RT_cli | rtb-06a5093d18c421266 | 0.0.0.0/0 -> IGW |
| 🗺️ Private Route Table | Private_RT_cli | rtb-085e72f3c0aa6e3bb | Route: Local Only |
| 🛡️ Security Group | WebAccessSG_cli | sg-03bb4b17560fd304c | SSH (22), HTTP (80) |








