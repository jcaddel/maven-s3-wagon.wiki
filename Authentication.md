Version's 1.2.0+ of the wagon support 4 methods for authenticating with Amazon S3.

1. System Properties: `aws.accessKeyId` and `aws.secretKey`
2. Environment Variables: `AWS_ACCESS_KEY_ID` and `AWS_SECRET_KEY`
3. `~/.m2/settings.xml`
Add this to `~/.m2/settings.xml`

    <servers>
     <server>
      <id>s3.site</id>
      <username>[AWS Access Key ID]</username>
      <password>[AWS Secret Access Key]</password>
     </server>
     <server>
      <id>s3.release</id>
      <username>[AWS Access Key ID]</username>
      <password>[AWS Secret Access Key]</password>
     </server>
     <server>
      <id>s3.snapshot</id>
      <username>[AWS Access Key ID]</username>
      <password>[AWS Secret Access Key]</password>
     </server>
    </servers>
4. IAM Role as described here - http://docs.aws.amazon.com/AWSSdkDocsJava/latest/DeveloperGuide/java-dg-roles.html
