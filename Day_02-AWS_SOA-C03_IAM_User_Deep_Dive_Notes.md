# AWS IAM User -- Deep-Dive Study Notes

**Certification:** AWS Certified CloudOps Engineer -- Associate
(SOA-C03)\
**Study day:** Day 2 -- IAM users, groups, roles and policies\
**Status:** In progress\
**Purpose:** Exam preparation and practical DevOps understanding

------------------------------------------------------------------------

## 1. What is AWS IAM?

AWS Identity and Access Management (IAM) is a global AWS service that
helps control **who can access AWS resources and what actions they can
perform**.

IAM lets an AWS account administrator create identities, assign
permissions, and manage access securely.

### Example

A company has three employees:

  Employee    Job role                 Example access requirement
  ----------- ------------------------ ----------------------------
  Newton      DevOps Engineer          EC2, S3, CloudWatch
  Developer   Application Developer    S3, Lambda
  DBA         Database Administrator   RDS

Rather than sharing the AWS account root credentials, the company can
give each person an individual identity and only the permissions needed
for their job.

### Why IAM is important

-   Controls access to AWS services and resources.
-   Supports the principle of least privilege.
-   Helps separate duties between teams.
-   Supports authentication and authorization.
-   Helps administrators review and audit access.

------------------------------------------------------------------------

## 2. IAM authentication and credentials

An IAM user can be configured for different access methods. These are
separate credentials and should only be created when needed.

### A. Console password

A password allows a user to sign in to the AWS Management Console using
the account's IAM sign-in URL.

### B. Access key ID and secret access key

These are long-term programmatic credentials that can be used by tools
such as the AWS CLI, SDKs, and scripts.

-   **Access key ID:** Identifies the access key.
-   **Secret access key:** Secret material used to sign AWS requests.

Treat the secret access key like a password. Do not put credentials in
source code, Git repositories, screenshots, tickets, or shared scripts.
Rotate or deactivate exposed credentials promptly.

### Important distinction

An access key ID by itself is not enough to authenticate a request. The
secret access key is also required to sign requests.

### Example: AWS CLI

``` bash
aws configure
```

The CLI prompts for an access key ID, secret access key, default Region,
and output format when using the standard static-credential setup.

Example command to copy a local backup file to S3:

``` bash
aws s3 cp backup.tar.gz s3://my-backup-bucket/
```

The command succeeds only if the credentials resolve correctly and the
identity has the required S3 permissions. Other controls, such as bucket
policies, service control policies, permissions boundaries, and explicit
denies, can also affect the result.

**Security note:** Do not use long-term IAM user access keys on an EC2
instance when an instance role can provide temporary credentials.

------------------------------------------------------------------------

## 3. IAM users

An IAM user is an identity in an AWS account. It can represent a person
or, in some legacy designs, an application.

An IAM user can have:

-   A console password, if console access is needed.
-   Access keys, if programmatic access is needed.
-   Permissions from policies attached directly to the user.
-   Permissions inherited from IAM groups to which the user belongs.

Create individual identities where IAM users are appropriate. Avoid
sharing one user's credentials among several people because it makes
accountability and credential management harder.

### Example

Create a user named `devops-user` for an engineer who needs limited
access to inspect S3 backup objects.

The user's permissions should be limited to the required bucket and
actions rather than granting broad administrator access.

------------------------------------------------------------------------

## 4. IAM groups

An IAM group is a collection of IAM users. It helps administrators
assign common permissions to multiple users.

### Example

Create a group named `DevOps-Team`, attach an appropriate policy to that
group, and add the relevant IAM users.

``` text
AWS account
  |
  +-- IAM group: DevOps-Team
        |
        +-- devops-user-1
        +-- devops-user-2
        +-- devops-user-3
```

Important points:

-   A user can belong to more than one group.
-   A group can contain multiple users.
-   Groups are for managing IAM users; roles cannot be members of IAM
    groups.
-   A group is not an identity that can sign in.
-   Permissions assigned to a group are available to its member users,
    subject to the complete AWS policy evaluation.

------------------------------------------------------------------------

## 5. IAM roles

An IAM role is an identity with permissions that can be assumed by a
trusted principal. It provides **temporary security credentials** rather
than requiring a user to keep long-term credentials for the role.

Roles are commonly used by:

-   EC2 instances that need to access S3.
-   Lambda functions that need to access other AWS services.
-   Users or applications that need to assume a role.
-   Cross-account access between AWS accounts.
-   Federated users accessing AWS.

### Real-world DevOps example: EC2 to S3

Suppose an EC2 production server needs to read backup files from an S3
bucket.

**Preferred approach:**

1.  Create an IAM role with the required S3 permissions.
2.  Configure the role's trust relationship to allow EC2 to assume it.
3.  Attach the role to the EC2 instance through an instance profile.
4.  The application or AWS CLI on the instance obtains temporary
    credentials through the supported credential provider.
5.  AWS evaluates the role's permissions when the instance makes an S3
    request.

``` text
EC2 instance
    |
    | assumes its attached role
    v
IAM role (temporary credentials)
    |
    | permitted S3 actions
    v
S3 bucket
```

Avoid storing an IAM user's long-term access keys on the EC2 server. Use
an IAM role for the workload.

------------------------------------------------------------------------

## 6. IAM policies

An IAM policy is a JSON document that defines permissions. Policies can
allow or deny actions on specified resources, optionally under specified
conditions.

### Example: read-only access to one S3 bucket

The following identity-based policy allows listing the bucket and
reading its objects:

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListCompanyBackupBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::company-backup"
    },
    {
      "Sid": "ReadCompanyBackupObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::company-backup/*"
    }
  ]
}
```

### Understand the policy fields

  -----------------------------------------------------------------------
  Field                               Meaning
  ----------------------------------- -----------------------------------
  `Version`                           Policy language version.
                                      `2012-10-17` is the current policy
                                      language version commonly used.

  `Statement`                         One or more permission statements.

  `Sid`                               Optional statement identifier.

  `Effect`                            `Allow` or `Deny`.

  `Action`                            AWS actions covered by the
                                      statement.

  `Resource`                          Resources to which the statement
                                      applies.

  `Condition`                         Optional conditions under which the
                                      statement applies.
  -----------------------------------------------------------------------

### Common S3 actions

  Action              Purpose
  ------------------- -----------------------------
  `s3:ListBucket`     List objects in a bucket.
  `s3:GetObject`      Read or download an object.
  `s3:PutObject`      Upload an object.
  `s3:DeleteObject`   Delete an object.

The example policy does not grant `PutObject` or `DeleteObject`. It is
therefore not an upload or delete permission policy.

**ARN distinction:** `arn:aws:s3:::company-backup` identifies the
bucket; `arn:aws:s3:::company-backup/*` identifies objects in that
bucket.

------------------------------------------------------------------------

## 7. IAM user vs. root user

  -----------------------------------------------------------------------
  Feature                 Root user               IAM user
  ----------------------- ----------------------- -----------------------
  Identity                The identity associated An identity created
                          with the AWS account    within the account
                          owner                   

  Permissions             Full access to account  Permissions depend on
                          resources and           assigned policies and
                          account-level           other applicable
                          functions, subject to   controls
                          AWS restrictions        

  Creation                Established when the    Created by an
                          AWS account is created  authorized
                                                  administrator

  MFA                     Strongly recommended;   Strongly recommended
                          use the strongest       
                          supported option        

  Daily usage             Avoid routine use       Use only where an IAM
                                                  user is appropriate
  -----------------------------------------------------------------------

Protect the root user. Do not share root credentials with developers or
DevOps engineers. Use root only for tasks that specifically require
root-user credentials.

------------------------------------------------------------------------

## 8. Principle of least privilege

The principle of least privilege means granting only the permissions
required to perform a task, and no more.

### Example

If an engineer only needs to download backup files, grant the required
read permissions rather than `AdministratorAccess`.

  Requirement                Suitable permission approach
  -------------------------- ----------------------------------------------
  Read objects in a bucket   `s3:GetObject` on the required object ARN
  List a bucket              `s3:ListBucket` on the bucket ARN
  Upload objects             `s3:PutObject` on the required object ARN
  Delete objects             `s3:DeleteObject` on the required object ARN

Review permissions regularly and remove access that is no longer needed.

------------------------------------------------------------------------

## 9. How AWS evaluates permissions

Useful foundational rules:

1.  By default, a request is implicitly denied.
2.  An applicable explicit `Allow` can grant permission.
3.  An applicable explicit `Deny` overrides an `Allow`.
4.  Other policy types and organizational controls can further restrict
    access.

Do not assume that attaching one Allow policy guarantees access. Check
all relevant policies and conditions, including identity-based policies,
resource-based policies, permissions boundaries, session policies, and
AWS Organizations service control policies where applicable.

------------------------------------------------------------------------

## 10. Hands-on lab: create an IAM user and group

**Objective:** Create a group with read-only access to S3 and add a test
user to it.

### Step 1 -- Open IAM

Open the [AWS IAM Console](https://console.aws.amazon.com/iam/).

Confirm that you are working in the intended AWS account.

### Step 2 -- Create the group

1.  In the IAM navigation pane, select **User groups**.
2.  Choose **Create group**.
3.  Enter `DevOps-Team` as the group name.
4.  Attach the AWS managed policy `AmazonS3ReadOnlyAccess` for this
    learning exercise.
5.  Create the group.

### Step 3 -- Create a test user

1.  Select **Users**.
2.  Choose **Create user**.
3.  Enter `devops-user`.
4.  Configure console access only if the user needs to sign in to the
    AWS Console.
5.  Add the user to `DevOps-Team`.
6.  Review and create the user.

### Step 4 -- Verify access

Sign in as the test user only if console access was configured. Check
that the user can view S3 resources permitted by the attached policy and
cannot perform write operations.

**Lab safety:** Use a test account or a controlled learning environment.
Do not change production users or permissions for this exercise. The AWS
managed `AmazonS3ReadOnlyAccess` policy is broader than a single-bucket
custom policy; use a narrowly scoped policy for real production
requirements.

------------------------------------------------------------------------

## 11. SOA-C03 exam revision points

-   IAM is a global AWS service; it is not configured separately in each
    Region.
-   An IAM user is an identity in an AWS account.
-   IAM users can belong to multiple groups.
-   IAM groups contain users; roles are not group members.
-   IAM policies are JSON documents.
-   Explicit Deny overrides Allow.
-   Access is implicitly denied unless permissions allow it.
-   MFA strengthens authentication.
-   Avoid sharing credentials and long-term access keys.
-   Prefer IAM roles and temporary credentials for AWS workloads such as
    EC2.
-   The root user should not be used for routine administration.
-   Scope permissions to the required actions and resources.

------------------------------------------------------------------------

## 12. Practice questions

### Question 1

A company has ten developers. Each developer needs read-only access to
S3. What is a good way to manage their common permissions?

A. Share the root account.\
B. Create one IAM user and share its password.\
C. Create an IAM group, attach an S3 read-only policy, and add the
developers.\
D. Give all developers `AdministratorAccess`.

**Answer: C.** An IAM group provides a manageable way to assign common
permissions to multiple IAM users.

### Question 2

An EC2 application needs to read objects from S3. What is the
recommended credential approach?

A. Store the root access keys on the instance.\
B. Create a shared IAM user's access keys and store them in the
application.\
C. Attach an appropriately permissioned IAM role to the EC2 instance.\
D. Disable authentication.

**Answer: C.** An attached IAM role provides temporary credentials to
the workload.

### Question 3

Which policy element specifies whether a statement grants or denies
access?

A. `Resource`\
B. `Effect`\
C. `Version`\
D. `Sid`

**Answer: B.** `Effect` is set to `Allow` or `Deny`.

### Question 4

Which S3 action is used to read an object?

A. `s3:PutObject`\
B. `s3:DeleteObject`\
C. `s3:GetObject`\
D. `s3:CreateBucket`

**Answer: C.** `s3:GetObject` grants permission to retrieve an object,
when all applicable authorization checks allow it.

### Question 5

What happens when an applicable explicit Deny conflicts with an Allow?

A. Allow always wins.\
B. Deny overrides Allow.\
C. The request is always retried.\
D. The root user is automatically used.

**Answer: B.** An applicable explicit Deny takes precedence.

------------------------------------------------------------------------

## 13. Key takeaways

  IAM concept           Remember
  --------------------- --------------------------------------------------------
  IAM User              Identity
  IAM Group             Collection of IAM users
  IAM Role              Assumable identity that provides temporary credentials
  IAM Policy            Permissions document
  MFA                   Additional authentication factor
  Least privilege       Only the permissions required
  Explicit Deny         Overrides Allow
  EC2 workload access   Prefer an attached IAM role

**One-line memory aid:** User = Identity; Group = Collection of users;
Policy = Permissions; Role = Temporary access for an assumable identity.

------------------------------------------------------------------------

## 14. Study progress

-   [x] IAM topic started.
-   [ ] Understand IAM users and authentication.
-   [ ] Understand IAM groups.
-   [ ] Understand IAM roles and EC2 instance roles.
-   [ ] Understand IAM policy JSON and permission evaluation.
-   [ ] Complete the hands-on lab.
-   [ ] Complete practice questions and revision.

**Current status:** In progress. Mark this topic complete only after
studying the material and confirming the practical and revision work are
done.

**Next topic:** IAM security -- MFA, access keys, credential rotation,
and AWS Security Token Service (STS).

-----------------------------------------------------------------------
## AWS IAM User – Study Infographic

![AWS IAM User – SOA-C03 Study Notes](images/Day-02-AWS-IAM-User-SOA-C03-Study-Notes.png)

