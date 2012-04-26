Configuring Maven to make use of this wagon is very simple.

Add this to the build section of a pom:

    <build>
     <extensions>
      <extension>
        <groupId>org.kuali.maven.wagons</groupId>
        <artifactId>maven-s3-wagon</artifactId>
        <version>[S3 Wagon Version]</version>
      </extension>
     </extensions>
    </build>


Add this to the distribution management section:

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
  

Add this to settings.xml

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
    
Documentation
-------

[Maven generated site](http://site.origin.kuali.org/maven/wagons/maven-s3-wagon/1.1.11/)

[Permissions](maven-s3-wagon/wiki/Permissions)
