[yahoo](http://www.yahoo.com)

Versions 1.1.11+ support configurable ACL's.  S3 objects are created with `PublicRead` by default, but that can be overridden through configuration.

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

#### Backwards Compatibility
Versions 1.1.9 and 1.1.10, use the tag "acl" instead of "filePermissions", but "acl" is now deprecated.  Versions 1.1.11+ maintain backwards compatibility and will use the "acl" tag if found, but always defer to the "filePermissions" tag.
#### Maven Wagon Plugin
Until [this patch](http://jira.codehaus.org/browse/MOJO-1831) gets applied, custom permissions do not work when using the [Codehaus version](http://mojo.codehaus.org/wagon-maven-plugin/) of the wagon-maven-plugin.  However, the [Kuali version](http://site.origin.kuali.org/maven/plugins/wagon-maven-plugin/1.0.0/plugin-info.html) of the wagon-maven-plugin contains the patch and supports custom ACL's.