# AWS SOA-C03 -- Day 2: IAM Policies

**Certification:** AWS Certified CloudOps Engineer -- Associate
(SOA-C03)\
**Study area:** IAM\
**Current tracker:** IAM Users -- Completed; IAM Groups -- Completed;
IAM Roles -- In progress; IAM Policies -- Studying

------------------------------------------------------------------------

## 1. What is an IAM Policy?

An AWS IAM Policy is a JSON document that defines permissions. It
specifies:

-   Which actions are allowed or denied.
-   Which AWS resources can be accessed.
-   Under which conditions access is permitted.

For example, an EC2 application may need to download files from an S3
bucket. An IAM policy can allow `s3:GetObject` on the required bucket
objects.

A policy does not, by itself, guarantee access. Other applicable
controls---such as resource policies, permissions boundaries, service
control policies (SCPs), session policies, and explicit denies---can
affect the final decision.

## 2. Types of IAM Policies

### 2.1 Identity-based policies

Identity-based policies are attached to IAM identities:

-   IAM users
-   IAM groups
-   IAM roles

Common forms:

1.  AWS managed policies
2.  Customer managed policies
3.  Inline policies

### 2.2 Resource-based policies

Resource-based policies are attached directly to supported AWS
resources.

Examples:

-   S3 bucket policies
-   SQS queue policies
-   SNS topic policies
-   Lambda resource-based policies

They specify which principals can access the resource and what actions
they can perform.

### 2.3 Permissions boundaries

A permissions boundary sets the maximum permissions that an
identity-based policy can grant to an IAM user or role. It does not
grant permissions by itself.

### 2.4 Service Control Policies (SCPs)

SCPs are used with AWS Organizations to set permission guardrails for
member accounts and organizational units. An SCP does not grant
permissions; it limits the maximum permissions available to identities
in affected accounts.

### 2.5 Session policies

Session policies can be passed when temporary credentials are requested
through supported STS operations. They restrict the permissions of the
resulting session; they do not grant permissions beyond those available
to the assumed role or principal.

------------------------------------------------------------------------

## 3. Identity-Based Policy Types

### 3.1 AWS Managed Policy

Created and maintained by AWS.

Example: `AmazonS3ReadOnlyAccess`

Characteristics:

-   Maintained by AWS.
-   Can be attached to multiple compatible IAM identities.
-   AWS may update the policy permissions over time.

### 3.2 Customer Managed Policy

Created and managed by you.

Example: `CheQRight-S3-ReadOnly`

Characteristics:

-   You control the policy.
-   Can be reused across users, groups, and roles.
-   Supports managed-policy versioning.

### 3.3 Inline Policy

An inline policy is embedded directly into one IAM identity.

Characteristics:

-   Has a one-to-one relationship with its identity.
-   Cannot be independently reused like a managed policy.
-   Is deleted when its associated identity is deleted.

**Exam reminder:** Managed policies are reusable; inline policies are
embedded in a specific identity.

------------------------------------------------------------------------

## 4. IAM Policy JSON Structure

Example: allow listing a bucket and reading its objects.

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3ReadOnly",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::cheqright-backups",
        "arn:aws:s3:::cheqright-backups/*"
      ]
    }
  ]
}
```

### Explanation of the elements

  -----------------------------------------------------------------------
  Element                             Purpose
  ----------------------------------- -----------------------------------
  `Version`                           Policy language version.

  `Statement`                         One or more permission statements.

  `Sid`                               Optional statement identifier.

  `Effect`                            Specifies `Allow` or `Deny`.

  `Principal`                         Identifies a principal in
                                      resource-based policies and role
                                      trust policies.

  `Action`                            AWS API operations covered by the
                                      statement.

  `Resource`                          The ARN(s) to which the statement
                                      applies.

  `Condition`                         Optional conditions that must be
                                      met.
  -----------------------------------------------------------------------

Remember:

-   `Effect` = Allow or Deny?
-   `Action` = Which operation?
-   `Resource` = Which resource?
-   `Condition` = Under which circumstances?
-   `Principal` = Who is identified by a resource-based or trust policy?

`Principal` is generally not included in identity-based permission
policies.

------------------------------------------------------------------------

## 5. Practical IAM Policy Examples

Replace example bucket names, account IDs, and ARNs with values from
your own environment. Test policies in a non-production environment
before using them in production.

### 5.1 S3 read-only access

Allow listing the bucket and downloading its objects.

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::cheqright-backups"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::cheqright-backups/*"
    }
  ]
}
```

Why are there two resource ARNs?

-   `arn:aws:s3:::cheqright-backups` identifies the bucket itself and is
    used for `s3:ListBucket`.
-   `arn:aws:s3:::cheqright-backups/*` identifies objects inside the
    bucket and is used for `s3:GetObject`.

This policy does not allow uploading or deleting objects.

### 5.2 Broad S3 access example

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "*"
    }
  ]
}
```

**Warning:** This grants broad S3 permissions across resources, subject
to other applicable controls. Avoid broad permissions in production.
Follow least privilege.

### 5.3 EC2 start and stop example

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "*"
    }
  ]
}
```

This allows starting and stopping EC2 instances. It does not grant
permission to terminate instances.

For production use, consider restricting the resource to specific
instance ARNs and adding suitable conditions where supported.

### 5.4 Explicit Deny example

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::cheqright-backups/*"
    }
  ]
}
```

An applicable explicit deny overrides an allow for the same request.

------------------------------------------------------------------------

## 6. IAM Policy Evaluation Logic

Three fundamental rules:

1.  By default, a request is implicitly denied.
2.  An applicable allow can grant permission, provided no applicable
    control blocks it.
3.  An applicable explicit deny overrides an allow.

### Example scenario

An IAM user has:

-   Policy A: `Allow` for `s3:GetObject`.
-   Policy B: `Deny` for `s3:GetObject`.

**Result:** Access is denied because explicit deny takes precedence.

### Important nuance

AWS authorization can involve multiple policy types and controls.
Depending on the request, these may include:

-   Identity-based policies
-   Resource-based policies
-   Permissions boundaries
-   SCPs
-   Session policies
-   VPC endpoint policies
-   Service-specific resource controls

Do not assume that attaching an allow policy always guarantees access.

------------------------------------------------------------------------

## 7. Advanced IAM Policy Concepts

  -----------------------------------------------------------------------
  Concept                             Meaning
  ----------------------------------- -----------------------------------
  Condition                           Restricts access based on request
                                      context.

  Managed policy version              A version of a customer managed
                                      policy document.

  IAM Policy Simulator                Helps test and troubleshoot IAM
                                      permissions.

  Permissions boundary                Sets a maximum permissions limit
                                      for an IAM user or role.

  SCP                                 Sets permission guardrails for
                                      accounts in AWS Organizations.

  Resource policy                     A policy attached to a resource.

  Session policy                      Restricts permissions for a
                                      temporary session.
  -----------------------------------------------------------------------

### 7.1 Condition example: restrict by source IP

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::cheqright-backups/*",
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "203.0.113.10/32"
        }
      }
    }
  ]
}
```

This statement allows the specified action only when the request meets
the source IP condition, assuming all other applicable authorization
controls also permit it.

`203.0.113.10` is an example documentation IP address. Replace it with
the appropriate public source IP for a real configuration.

------------------------------------------------------------------------

## 8. Practical Lab: Create a Customer Managed Policy

### Objective

Create a customer managed policy that gives read-only access to a
specific S3 bucket.

### Steps

1.  Sign in to the AWS Management Console.
2.  Open IAM.
3.  Select **Policies**.
4.  Select **Create policy**.
5.  Choose the JSON policy editor.
6.  Paste the S3 read-only policy from Section 5.1.
7.  Replace the example bucket name with your actual bucket name.
8.  Select **Next**.
9.  Enter the policy name: `CheQRight-S3-ReadOnly`.
10. Review and create the policy.
11. Attach it to the intended IAM role, user, or group, as appropriate.

Use a test account or non-production role. Grant only the permissions
required for the task.

AWS IAM Policies console:\
https://console.aws.amazon.com/iam/home#/policies

### Validation

Test the permissions with the intended identity. For an EC2 instance
using an IAM role, you can check the active identity:

``` bash
aws sts get-caller-identity
```

Test listing the bucket:

``` bash
aws s3 ls s3://cheqright-backups
```

Test downloading an object:

``` bash
aws s3 cp s3://cheqright-backups/backup.sql .
```

If access is denied, investigate:

-   The identity's attached policies.
-   The S3 bucket policy.
-   Explicit denies.
-   Permissions boundaries.
-   SCPs.
-   VPC endpoint policies, if applicable.
-   KMS key permissions if the object uses SSE-KMS encryption.

------------------------------------------------------------------------

## 9. SOA-C03 Exam Practice Questions

Try answering before checking the answer key.

### Question 1

Which IAM policy is created and maintained by AWS?

A. Inline Policy\
B. AWS Managed Policy\
C. Customer Managed Policy\
D. Resource Policy

### Question 2

Which policy is embedded directly into an IAM identity?

A. Resource Policy\
B. SCP\
C. Inline Policy\
D. Permissions Boundary

### Question 3

An IAM user has an Allow policy and an applicable explicit Deny policy
for the same action. What happens?

A. Allow wins\
B. Deny wins\
C. Both are ignored\
D. AWS asks for confirmation

### Question 4

Which policy defines the maximum permissions an IAM user or role can
receive through identity-based policies?

A. Trust Policy\
B. Permissions Boundary\
C. S3 Bucket Policy\
D. Inline Policy

### Question 5

Which IAM policy type is attached directly to an S3 bucket?

A. Identity-based policy\
B. Resource-based policy\
C. Permissions Boundary\
D. SCP

### Question 6

Which AWS Organizations policy type establishes permission guardrails
for member accounts?

A. SCP\
B. Inline Policy\
C. Trust Policy\
D. Session Policy

### Question 7

Which element specifies the AWS API operation in a JSON policy?

A. Resource\
B. Principal\
C. Action\
D. Condition

### Answer key and explanations

  -----------------------------------------------------------------------
  Question                Correct answer          Explanation
  ----------------------- ----------------------- -----------------------
  1                       B -- AWS Managed Policy Created and maintained
                                                  by AWS.

  2                       C -- Inline Policy      Embedded directly into
                                                  an identity.

  3                       B -- Deny wins          Applicable explicit
                                                  deny overrides allow.

  4                       B -- Permissions        Sets the maximum
                          Boundary                permissions that
                                                  identity-based policies
                                                  can grant.

  5                       B -- Resource-based     An S3 bucket policy is
                          policy                  attached to the bucket.

  6                       A -- SCP                SCPs establish
                                                  permission guardrails
                                                  in AWS Organizations.

  7                       C -- Action             Specifies AWS API
                                                  operations such as
                                                  `s3:GetObject`.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 10. Exam Revision -- Quick Memory Notes

-   AWS Managed Policy = Created and maintained by AWS.
-   Customer Managed Policy = Created and managed by you.
-   Inline Policy = Embedded directly into an identity.
-   Resource-based Policy = Attached to a resource.
-   Permissions Boundary = Maximum permissions limit for an IAM user or
    role.
-   SCP = AWS Organizations permission guardrail.
-   Session Policy = Restricts a temporary session.
-   Explicit Deny = Overrides an applicable Allow.
-   Implicit Deny = Default when no applicable Allow grants access.
-   `Action` = What operation?
-   `Resource` = Which resource?
-   `Condition` = Under what conditions?
-   `Principal` = Who is identified in a resource-based or trust policy?

------------------------------------------------------------------------

## 11. Day 2 -- IAM Study Tracker

  IAM topic           Current status
  ------------------- ----------------
  IAM Users           Completed
  IAM Groups          Completed
  IAM Roles           In progress
  IAM Policies        Studying
  IAM revision test   Pending

### Next lesson

**Advanced IAM Policy Evaluation**

Topics to cover:

1.  Permissions Boundaries in depth.
2.  Service Control Policies (SCPs).
3.  Resource-based Policies.
4.  Session Policies.
5.  Policy evaluation scenarios.
6.  IAM troubleshooting and SOA-C03 mock questions.

**Study rule:** Do not mark IAM Roles or IAM Policies completed until
you have finished the lessons, practical work, and revision and have
confirmed completion.
