# IAM (Identity And Access Management: Manage access of AWS Resources.

Who             is         accessing                what?
(User Identity)            (Type of Permission)     (Aws Resource)

** Authenticity: Validating an Identity 
** Authorization: Validating an access (Permission)

* Principal: Who makes call on aws services. https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html

* Types of users in AWS:
  * IAM User:
   * Previlage of accessing Aws Resources based On allowed access by root user/IAM user.
   * Log in with Access Key and ID/Password
 * ROOT User:
   * Previlage of accessing all Aws Resources.
   * Log in with email id and password.
 * Fedrate User:
   * Previlage of accessing Aws Resources.
   * Log in with Access Key and ID.

* Default Policy: No Access To created IAM User.

* Access Key and ID: Programatically connect to Aws Resources.

* CLI-Commands:
** S3: https://docs.aws.amazon.com/cli/latest/reference/s3/#available-commands

* IAM Policy Simulator: Helps to dry run the applied policy on IAM user.
** https://policysim.aws.amazon.com/home/index.jsp?#

* IAM User Vs Role:
 ** IAM User: long term user credential Access
 ** IAM Role: Short Term Credential Access, Max 12 hrs session time, default 1hrs.

* Identity Federation: use One identity catlogue to get sign in into another account; eg. many website gives Continue with Google, Facebook option to continue. 