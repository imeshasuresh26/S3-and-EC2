# CLOUD-STORAGE-CREATION-S3-AND-LAUNCHING-AN-EC2-INSTANCE-IN-AWS-


## Aim
To create an Amazon S3 (Simple Storage Service) bucket for cloud storage and launch a virtual machine using Amazon EC2 (Elastic Compute Cloud) in the AWS Management Console.

## Objectives
After completing this experiment, students will be able to:

- Understand AWS Cloud Storage (Amazon S3).
- Create and manage S3 buckets.
- Upload and organize files in cloud storage.
- Launch an EC2 virtual server.
- Connect to an EC2 instance.
- Understand cloud computing infrastructure services.

## Software Requirements

- Laptop/Desktop
- Internet Connection
- AWS Academy Learner Account / AWS Free Tier Account
- Modern Web Browser (Chrome/Edge)

## Theory

### Amazon S3 (Simple Storage Service)

Amazon S3 is an object storage service provided by AWS that stores large amounts of data with high durability and availability.

**Features of Amazon S3:**

- Unlimited Storage
- 99.999999999% (11 9's) Durability
- High Availability
- Secure Storage
- Versioning
- Lifecycle Management
- Encryption
<img width="905" height="711" alt="Screenshot 2026-12-02 084512" src="https://github.com/user-attachments/assets/d30c5a98-d39d-4aa1-ae4d-5f0b47ad3d9c" />

---

## Part A – Creating an Amazon S3 Bucket

### Procedure

**Step 1:** Open the AWS Management Console.

URL: https://aws.amazon.com/console/

**Step 2:** Log in using the following method:

- Click "Sign in using root user email".
- Enter the registered email address.
- Enter the AWS password.
- Complete the verification process.

**Step 3:** Type `S3` in the AWS search bar.

**Step 4:** Click **Amazon S3**.

**Step 5:** Click **Create bucket**.

**Step 6:** Enter the following details:

| Parameter | Value |
|---|---|
| Bucket Type | General Purpose |
| Bucket Name | student-cloud-storage-001 |
| AWS Region | Asia Pacific (Mumbai) |

**Step 7:** Leave the remaining settings unchanged.

**Step 8:** Click **Create bucket**.

**Step 9:** Open the created bucket and click **Upload**.

**Step 10:** Upload the following files:

- PDF file
- Word document
- Image file

**Example Bucket Structure:**

```text
student-cloud-storage-001/
│
├── Cloud.pdf
├── Assignment.docx
├── Image.jpg
└── Notes.pdf
```

### Output
The Amazon S3 bucket was created successfully, and the files were uploaded.
<img width="1197" height="615" alt="image" src="https://github.com/user-attachments/assets/1e13bda9-85ca-41c8-b74a-fe7c7fa27a82" />
<img width="1057" height="570" alt="image" src="https://github.com/user-attachments/assets/7e9939a7-a967-4b19-bf42-7b98e7d66454" />

---

## Part B – Launching an Amazon EC2 Instance

### Procedure

**Step 1:** Type `EC2` in the AWS search bar.

**Step 2:** Open the EC2 Dashboard.

**Step 3:** Click **Launch instance**.

**Step 4:** Enter the instance name:

`CloudLabVM`

**Step 5:** Select the operating system:

- Amazon Linux 2023
- Ubuntu Server

**Step 6:** Select the instance type:

`t3.micro`

**Step 7:** Create a key pair using the following details:

| Parameter | Value |
|---|---|
| Key Pair Name | CloudLabKey |
| Key Pair Type | RSA |
| File Format | .pem |

**Step 8:** Download the `CloudLabKey.pem` file.

**Step 9:** Configure the network settings:

- Allow SSH traffic (Port 22).
- Allow HTTP traffic (Port 80).
- Allow HTTPS traffic (Port 443).

**Step 10:** Set the storage size to:

`8 GiB`

**Step 11:** Click **Launch instance**.

**Step 12:** Wait until the instance status changes from Pending to Running.

**Instance Status:**

```text
Pending
   ↓
Running
```

### Output
The EC2 instance was launched successfully.
<img width="1207" height="532" alt="image" src="https://github.com/user-attachments/assets/e61467bc-9bcb-4766-81e3-fa4e29c7770e" />

---

## Connecting to the EC2 Instance

### Procedure

**Step 1:** Open the EC2 Dashboard.

**Step 2:** Select the created instance.

**Step 3:** Click **Connect**.

**Step 4:** Select **EC2 Instance Connect**.

**Step 5:** Click **Connect**.

**Step 6:** Execute the following command in the terminal:

```bash
echo "Hello AWS"
```

### Output

```text
Hello AWS
```

The EC2 instance was connected successfully, and the command was executed.

---

## Stopping the EC2 Instance

### Procedure

**Step 1:** Open the EC2 Dashboard.

**Step 2:** Select **Instances**.

**Step 3:** Select the running instance.

**Step 4:** Click **Instance state**.

**Step 5:** Click **Stop instance**.

**Instance Status:**

```text
Running
   ↓
Stopping
   ↓
Stopped
```

### Output
The EC2 instance was stopped successfully.

---
<img width="1075" height="502" alt="image" src="https://github.com/user-attachments/assets/7f9b1a0d-1355-4435-b681-631b458a2ac7" />


## Logging Out of AWS

1. Click the profile icon in the upper-right corner.
2. Select **Sign out**.

---

## Result

The Amazon S3 bucket was created successfully, files were uploaded, an EC2 instance was launched, and the virtual machine was connected successfully.
