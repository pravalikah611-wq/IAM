EXPERIMENT 6: Implement Identity Management Using Amazon IAM


Aim

To create and configure IAM users and groups in AWS, assign permissions using IAM policies, enable console access, and verify role-based access to Amazon S3.

Requirements


AWS Account

Internet Connection

Web Browser

Amazon S3 Bucket


PART A — ACCESS AWS IAM
Step 1: Login to AWS Management Console
Open a web browser.
Go to the AWS Management Console.
Sign in using the AWS account credentials.
Search for IAM using the AWS search bar.
Open IAM (Identity and Access Management).
Screenshot 1: AWS IAM Dashboard

<img width="1506" height="796" alt="image" src="https://github.com/user-attachments/assets/f94bf9b3-005e-4e9a-bde4-d10050e201ad" />

PART B — CREATE AN IAM GROUP
Step 2: Create an IAM Group
In the IAM dashboard, select User groups from the left-side menu.

Click Create group.

Enter the group name:

cloudSecurity_2026

Do not add users at this stage if the user will be created separately.

Click Create user group.

The IAM group cloudSecurity_2026 is now created.

Screenshot 2: IAM Group Creation

<img width="1507" height="802" alt="image" src="https://github.com/user-attachments/assets/e1c0fb8f-3338-453f-ab75-efb44cdf0433" />

PART C — ATTACH AN IAM POLICY TO THE GROUP
Step 3: Attach an IAM Policy
Open the cloudSecurity_2026 group.

Select the Permissions tab.

Click Add permissions.

Select Attach policies directly.

Search for:

AmazonS3ReadOnlyAccess

Select the checkbox for AmazonS3ReadOnlyAccess.

Click Next and then Add permissions.

The group now has read-only access to Amazon S3.

Screenshot 3: Attached IAM Policy

<img width="1522" height="802" alt="image" src="https://github.com/user-attachments/assets/24ae1246-f8fb-438a-b97e-c70756983160" />

PART D — CREATE AN IAM USER
Step 4: Create an IAM User
From the IAM navigation menu, select Users.

Click Create user.

Enter the username:

student01

Click Next.

Step 5: Add the User to the IAM Group
On the Permissions page, select Add user to group.

Select:

cloudSecurity_2026

Click Next.

Review the configuration.

Click Create user.

The user student01 is now a member of the cloudSecurity_2026 group.

Screenshot 4: IAM User Creation

<img width="1513" height="804" alt="image" src="https://github.com/user-attachments/assets/6a3bb9ce-5381-4626-af4b-81b36c935701" />



PART E — VERIFY USER PERMISSIONS
Step 6: Verify IAM User Permissions
Open IAM → Users.

Click student01.

Open the Permissions tab.

Verify that the following policy is displayed:

AmazonS3ReadOnlyAccess

Check the Attached via column.

It should indicate that the policy is attached through:

Group: cloudSecurity_2026

Permission Hierarchy
The following hierarchy demonstrates how permissions are inherited:

student01
    |
    v
cloudSecurity_2026
    |
    v
AmazonS3ReadOnlyAccess
    |
    v
Amazon S3 Read-only Access
Screenshot 5: User Permissions Verification

<img width="1497" height="795" alt="image" src="https://github.com/user-attachments/assets/dc29f5af-3981-4d16-8d4d-c590efda307a" />

PART F — ENABLE AWS CONSOLE ACCESS
Step 7: Enable Console Access
Initially, console access for student01 may be disabled.

Open IAM → Users → student01.
Select Security credentials.
Locate Console access / AWS Management Console access.
Enable console access.
Create a console password for student01.
Complete the configuration.
Note: Do not share the password with other users.

PART G — LOGIN AS THE IAM USER
Step 8: Obtain the AWS Account ID
The IAM user login requires the AWS account ID.

The AWS account ID is a 12-digit number.
It can be found in the AWS account information.
Students should use their own AWS account ID when performing this experiment.
Note: Use your own AWS account ID. Never publish account credentials or passwords in the repository.

Step 9: Login as the IAM User
Sign out from the current administrator/root session.

Open a new browser window or Incognito/Private window.

Open the AWS sign-in page.

Select IAM user login.

Enter the AWS account ID.

Enter the IAM username:

student01

Enter the password created in Step 7.

Click Sign in.

The AWS Management Console should now open under the IAM user student01.

Screenshot 6: IAM User Login / AWS Console

<img width="1503" height="799" alt="image" src="https://github.com/user-attachments/assets/fcb2c913-048c-4bf4-9af6-e75eb3a72a6a" />

PART H — VERIFY AMAZON S3 ACCESS
Step 10: Verify Amazon S3 Access
After logging in as student01, search for S3.
Open Amazon S3.
Select General purpose buckets.
Verify that the previously created S3 bucket is visible.
Open the bucket.
Verify that the user can view the bucket and its objects.
This confirms that the IAM policy is providing S3 read access, provided the bucket and its resources are accessible under the assigned permissions.

Screenshot 7: Amazon S3 Access Verification

<img width="1491" height="748" alt="image" src="https://github.com/user-attachments/assets/81376c3a-b083-476e-a8e0-62919e12ac6d" />

PART I — VERIFY LEAST-PRIVILEGE ACCESS
Step 11: Verify Read-only Permissions
The user student01 has been assigned the following policy:

AmazonS3ReadOnlyAccess

Therefore, the user should have read access but should not have permission to perform unauthorized S3 write/delete operations.

For testing:

Open the S3 bucket as student01.
Observe the available operations.
Do not delete any existing object.
If you test an upload operation, do not use an important file.
The actual permission check occurs when AWS attempts the S3 operation.
A read-only user should receive an Access Denied response for unauthorized write/delete operations.
Important: The S3 console may display an Upload button even when the user does not have permission to complete the upload. The presence of the button alone does not prove that upload permission exists.

Screenshot 8: Read-only Permission Verification

<img width="1500" height="787" alt="image" src="https://github.com/user-attachments/assets/b8944ed9-99a9-4f4a-af56-901d305a486b" />

EXPECTED RESULT
The IAM group cloudSecurity_2026 is successfully created and assigned the AmazonS3ReadOnlyAccess policy.

The IAM user student01 is successfully created, added to the group, and provided with AWS Management Console access.

The user can log in to AWS and access the assigned S3 resources according to the permissions inherited from the group.

RESULT
Thus, Identity and Access Management (IAM) was successfully implemented in AWS by creating an IAM group, assigning an S3 read-only policy, creating an IAM user, enabling console access, and verifying permission-based access to Amazon S3.

