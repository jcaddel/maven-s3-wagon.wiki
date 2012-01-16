Version 1.0.9+ supports configurable ACL's.  S3 objects are created with `PublicRead` by default, but that can now be overridden through configuration.

Add `<acl></acl>` to the configuration for a server in settings.xml to change the default:

For example:

    <server>
      <id>s3.snapshot</id>
      <configuration>
        <acl>AuthenticatedRead</acl>
      </configuration>
    </server>

The value for the `<acl>` parameter must be one of the enum values for 

    com.amazonaws.services.s3.model.CannedAccessControlList

In the version of the AWS SDK used by the wagon (1.2.15) the allowed values for that enum are:

     Private
     PublicRead
     PublicReadWrite 
     AuthenticatedRead 
     LogDeliveryWrite
     BucketOwnerRead
     BucketOwnerFullControl
