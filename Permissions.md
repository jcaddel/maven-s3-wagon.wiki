Version 1.1.11+ supports configurable ACL's.  S3 objects are created with `PublicRead` by default, but that can be overridden through configuration.

Add `<filePermissions>` to the configuration for a server in settings.xml to change the default:

For example:

    <server>
      <id>s3.snapshot</id>
      <configuration>
        <filePermissions>AuthenticatedRead</filePermissions>
      </configuration>
    </server>

The value for the `<filePermissions>` parameter must be one of the enum values for 

    com.amazonaws.services.s3.model.CannedAccessControlList

In the version of the AWS SDK used by the wagon (1.3.6) the allowed values for that enum are:

     Private
     PublicRead
     PublicReadWrite 
     AuthenticatedRead 
     LogDeliveryWrite
     BucketOwnerRead
     BucketOwnerFullControl

<dl>
  <dt>Backwards Compatibility</dt>
  <dd>Versions 1.1.9 and 1.1.10, used the tag "acl" instead of "filePermissions", but "acl" is now deprecated.  Versions 1.1.11+ maintain backwards compatibility and will use the "acl" tag if found, but defer to the "filePermissions" tag if both are discovered.</dd>
</dl>