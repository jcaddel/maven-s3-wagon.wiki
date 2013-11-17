Version's 1.2.0+ of the wagon support 4 methods for authenticating with Amazon S3.

1. System Properties: `aws.accessKeyId` and `aws.secretKey`
2. Environment Variables: `AWS_ACCESS_KEY_ID` and `AWS_SECRET_KEY`
3. Adding authentication information to the \<servers\> section of `~/.m2/settings.xml`


    <servers>
     <server>
      <id>[repository id]</id>
      <username>[AWS Access Key ID]</username>
      <password>[AWS Secret Access Key]</password>
     </server>
    </servers>


4. [IAM Role](http://docs.aws.amazon.com/AWSSdkDocsJava/latest/DeveloperGuide/java-dg-roles.html) - This is convenient when running the wagon on an EC2 instance.
