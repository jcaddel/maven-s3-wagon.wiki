Files are uploaded with the permission `PublicRead` by default, but that can be overridden through configuration.

Add `<filePermissions>` to the configuration for a server in `~/.m2/settings.xml` to change the default:

For example:

    <server>
      <id>s3.snapshot</id>
      <configuration>
        <filePermissions>AuthenticatedRead</filePermissions>
      </configuration>
    </server>

`AuthenticatedRead` will prevent the general public from accessing files uploaded by Maven.   Only users who have been granted access to your bucket will be able to view them.

The value for the `<filePermissions>` parameter must be one of the enum values for 

    [com.amazonaws.services.s3.model.CannedAccessControlList](http://docs.amazonwebservices.com/AWSJavaSDK/latest/javadoc/com/amazonaws/services/s3/model/CannedAccessControlList.html)

The allowed values for that enum are:

     Private
     PublicRead
     PublicReadWrite 
     AuthenticatedRead 
     LogDeliveryWrite
     BucketOwnerRead
     BucketOwnerFullControl

### Maven Wagon Plugin
Until [this patch](http://jira.codehaus.org/browse/MOJO-1831) gets applied, custom permissions do not work when using the [Codehaus version](http://mojo.codehaus.org/wagon-maven-plugin/) of the wagon-maven-plugin.  However, the [Kuali version](http://site.origin.kuali.org/maven/plugins/wagon-maven-plugin/1.0.3/plugin-info.html) contains the patch and supports custom ACL's.

### Backwards Compatibility
Versions prior to 1.1.15 need the S3 bucket to have been created by the same user the `maven-s3-wagon` authenticates with.  This is no longer the case.  Buckets can be created by any user as long as `read/write/list` permissions are granted to the `maven-s3-wagon`.

Versions 1.1.9 and 1.1.10, use the tag `<acl>` instead of `<filePermissions>`, but `<acl>` is now deprecated.  Version 1.1.11+ maintains backwards compatibility and will use the `<acl>` tag if found, but always defers to the `<filePermissions>` tag.

Versions prior to 1.1.9 always upload files with the hard coded permission `PublicRead`.

