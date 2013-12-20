Beginning with version 1.2.1, the wagon supports 4 methods for authenticating with Amazon S3.

1 - System Properties: `aws.accessKeyId` + `aws.secretKey`

2 - Environment Variables: `AWS_ACCESS_KEY_ID` + `AWS_SECRET_KEY`

3 - Entries in `~/.m2/settings.xml`

````
    <servers>
     <server>
      <id>[repository id]</id>
      <username>[AWS Access Key ID]</username>
      <password>[AWS Secret Access Key]</password>
     </server>
    </servers>
````

4 - [IAM Role](http://docs.aws.amazon.com/AWSSdkDocsJava/latest/DeveloperGuide/java-dg-roles.html) - This is very convenient when the wagon is running on an Amazon EC2 instance.  Amazon has set things up so that java code running on an EC2 instance can automatically authenticate with S3 on its own.  There are no credentials to keep track of or manage!

The priority used when searching for credentials is the same as the order listed on this page.  For example, if a set of credentials is found in the system properties, the next three areas are never checked.  If no credentials can be found, an exception is thrown.
