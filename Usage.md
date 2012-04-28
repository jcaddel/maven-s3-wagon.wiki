Configuring Maven to make use of the wagon is very simple.

You will need 3 things from Amazon: 

* S3 bucket name
* AWS Access Key ID
* AWS Secret Access Key

Once you have that information follow these 3 steps to configure Maven to use the wagon.

1. Add this to the build section of a pom:

    <build>
     <extensions>
      <extension>
        <groupId>org.kuali.maven.wagons</groupId>
        <artifactId>maven-s3-wagon</artifactId>
        <version>[S3 Wagon Version]</version>
      </extension>
     </extensions>
    </build>

2. Add this to the distribution management section:

    <distributionManagement>
     <site>
      <id>s3.site</id>
      <url>s3://[AWS Bucket Name]/site</url>
     </site>
     <repository>
      <id>s3.release</id>
      <url>s3://[AWS Bucket Name]/release</url>
     </repository>
     <snapshotRepository>
      <id>s3.snapshot</id>
      <url>s3://[AWS Bucket Name]/snapshot</url>
     </snapshotRepository>
    </distributionManagement>
  

3. Add this to settings.xml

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
    </server>