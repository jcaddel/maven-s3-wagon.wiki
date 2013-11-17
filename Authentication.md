Version's 1.2.0+ of the wagon support 4 methods for authenticating with Amazon S3.

1. System Properties: `aws.accessKeyId` + `aws.secretKey`
2. Environment Variables: `AWS_ACCESS_KEY_ID` + `AWS_SECRET_KEY`
3. `~/.m2/settings.xml`
4. [IAM Role](http://docs.aws.amazon.com/AWSSdkDocsJava/latest/DeveloperGuide/java-dg-roles.html) - This is quite convenient when the wagon is running on an EC2 instance.
