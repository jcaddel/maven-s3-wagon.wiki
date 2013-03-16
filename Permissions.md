Files are uploaded with the permission `PublicRead` by default, but that can be overridden through configuration.

Add `<filePermissions>` to the configuration for a server in `~/.m2/settings.xml` to change the default:

For example:

    <server>
      <id>s3.snapshot</id>
      <configuration>
        <filePermissions>AuthenticatedRead</filePermissions>
      </configuration>
    </server>

The permission `AuthenticatedRead` prevents the general public from accessing files uploaded by the `maven-s3-wagon`.   Only users who have been granted access to your bucket will be able to access your files.

The allowed values for `<filePermissions>` are:

     Private
     PublicRead
     PublicReadWrite 
     AuthenticatedRead 
     LogDeliveryWrite
     BucketOwnerRead
     BucketOwnerFullControl

See [`com.amazonaws.services.s3.model.CannedAccessControlList`](http://docs.amazonwebservices.com/AWSJavaSDK/latest/javadoc/com/amazonaws/services/s3/model/CannedAccessControlList.html) for details on what each value means.

### Maven Wagon Plugin
Until [this patch](http://jira.codehaus.org/browse/MOJO-1831) gets applied, custom permissions do not work when using the [Codehaus version](http://mojo.codehaus.org/wagon-maven-plugin/) of the wagon-maven-plugin.  However, the [Kuali version](http://site.origin.kuali.org/maven/plugins/wagon-maven-plugin/1.0.3/plugin-info.html) contains the patch and supports custom ACL's.

### Backwards Compatibility
Versions prior to 1.1.15 need the S3 bucket to have been created by the same user the `maven-s3-wagon` authenticates with.  This is no longer the case.  Buckets can be created by any user as long as the `maven-s3-wagon` has `read/write/list` permissions.

Versions 1.1.9 and 1.1.10, use the tag `<acl>` instead of `<filePermissions>`, but `<acl>` is now deprecated.  Backwards compatibility is maintained by using the `<acl>` tag if it is present, but always deferring to the `<filePermissions>` tag.

Versions prior to 1.1.9 always upload files with the hard coded permission `PublicRead`.

