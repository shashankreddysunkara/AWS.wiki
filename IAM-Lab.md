1. Do you know where to choose the region from AWS console?
2. Did you have a glance on where each service sits in which domain? Ex: VPC sits in which domain? (ANS: Networking and Content delivery)
3. Do you know where IAM sits in? (Security, identity & compliance)
4. IAM is not the region specific. Its just global (True)
5. Do you know how a new user will sign in? (using IAM users sign-in link. The admin who creates an AWS account will send this link to required personnel to sign-in)?
6. Do you know that Account alias name (DNS name) should be unique? Ex: when you customize ur IAM users sign-in link by creating an account alias name which must be unique)?
7. Do you know that these are the 5 security essentials (delete ur root access keys, activate MFA, create individual IAM users, use groups to assign permissions, Apply IAM password policy)?
8. Do you know that the root account is nothing but the email address u used to sign up?
9. Do you know there are 2 access types? programmatic and aws console
10. Do u know you can only use access key id and secret access key to login via programmatic way? Once u lose them, the admin has to regenerate those and give it to you
11. Do you know that u will use username and password to connect to aws via console? And if you forget the password you can create one.
12. Do you know y u create roles? To provide a role (To allow a resource to access other resources on your behalf) to a user so he can use resource even though he doesn't have any permissions to it.  