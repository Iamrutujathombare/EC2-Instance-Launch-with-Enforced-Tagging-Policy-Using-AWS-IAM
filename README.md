# EC2 Instance Launch with Enforced Tagging Policy Using AWS IAM

## 📌 Project Overview

This project demonstrates how to enforce **mandatory tagging for Amazon EC2 instances** using AWS IAM policies.
Tagging is an important best practice in cloud environments because it helps organizations manage resources efficiently, track ownership, and allocate costs properly.

In this project, a custom IAM policy was created to ensure that **EC2 instances cannot be launched unless required tags are provided during instance creation**.

---

# 🎯 Objective

The objectives of this project are:

* Understand AWS tagging best practices
* Enforce mandatory tags during EC2 instance creation
* Prevent instance launch when required tags are missing
* Validate IAM policy enforcement through testing

---

# 🏷 Required Tags

Every EC2 instance must include the following tags at launch.

| Tag Key | Example Value                               |
| ------- | ------------------------------------------- |
| Name    | Rutuja                                      |
| emailID | [rutuja@email.com](mailto:rutuja@email.com) |
| phoneNo | 9876543210                                  |
| Place   | Pune                                        |

These tags help identify the resource owner and resource location.

---

# 🛠 AWS Services Used

* AWS IAM (Identity and Access Management)
* Amazon EC2
* IAM Policies
* AWS Management Console

---

# 🏗 Architecture Overview

The architecture enforces tagging during EC2 instance launch.

Flow:

IAM User → IAM Policy Validation → EC2 RunInstances Request → Tag Validation → Instance Launch Allowed / Denied

---

# 🔐 IAM Policy Used

The following IAM policy denies EC2 instance creation if required tags are missing.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyRunInstancesWithoutTags",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "Null": {
          "aws:RequestTag/Name": "true",
          "aws:RequestTag/emailID": "true",
          "aws:RequestTag/phoneNo": "true",
          "aws:RequestTag/Place": "true"
        }
      }
    }
  ]
}
```

Policy Name:

`EC2-Required-Tags-Policy`

---

# ⚙ Implementation Steps

## Step 1: Create IAM Policy

1. Login to AWS Console
2. Navigate to **IAM → Policies**
3. Click **Create Policy**
4. Paste the JSON policy
5. Save the policy as **EC2-Required-Tags-Policy**

### 📸 Screenshot

![1](IMG/1.png)

---

## Step 2: Attach Policy to IAM User

1. Go to **IAM → Users**
2. Select the IAM user
3. Click **Add Permissions**
4. Attach the following policies:

   * AmazonEC2FullAccess
   * EC2-Required-Tags-Policy

### 📸 Screenshot

![2](IMG/2.png)

---

## Step 3: Login Using IAM User

Login to the AWS console using the IAM user credentials to test the policy restrictions.

---

## Step 4: Launch EC2 Instance With Required Tags

Add the required tags while launching the EC2 instance.

| Key     | Value                                       |
| ------- | ------------------------------------------- |
| Name    | Rutuja                                      |
| emailID | [rutuja@email.com](mailto:rutuja@email.com) |
| phoneNo | 9876543210                                  |
| Place   | Pune                                        |

Result:

✅ Instance launches successfully.

### 📸 Screenshot

![3](IMG/3.png)

---

## Step 5: Attempt Launch Without Tags

Launch another EC2 instance **without adding tags**.

Result:

❌ Instance launch fails due to IAM policy restriction.

Example Error:

```
User is not authorized to perform ec2:RunInstances because of EC2-Required-Tags-Policy
```

### 📸 Screenshot

![4](IMG/4.png)

---

# 📊 Results

| Scenario                      | Result               |
| ----------------------------- | -------------------- |
| Launch EC2 with required tags | Successful           |
| Launch EC2 without tags       | Denied by IAM policy |

The IAM policy successfully enforces mandatory tagging.

---

# ✅ Conclusion

This project demonstrates how AWS IAM policies can enforce mandatory tagging for EC2 instances. By implementing tagging restrictions, organizations can maintain better control over cloud resources and ensure consistent tagging standards.

This improves:

* Resource management
* Cost tracking
* Resource ownership identification
* Cloud governance

---

# 👩‍💻 Author

**Rutuja Thombare**
DevOps & AWS Intern
Internship Project 2

---

# 📂 Project Structure

```
ec2-tag-enforcement-project
│
├── README.md
└── screenshots
    ├── policy-creation.png
    ├── policy-attachment.png
    ├── instance-success.png
    └── instance-failure.png
```
