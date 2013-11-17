Version's 1.2.0+ of the wagon support 4 methods for authenticating with Amazon S3.

1. System Properties: `aws.accessKeyId` and `aws.secretKey`
2. Environment Variables: `AWS_ACCESS_KEY_ID` and `AWS_SECRET_KEY`
3. `~/.m2/settings.xml`
4. IAM Role as described here - http://docs.aws.amazon.com/AWSSdkDocsJava/latest/DeveloperGuide/java-dg-roles.html
