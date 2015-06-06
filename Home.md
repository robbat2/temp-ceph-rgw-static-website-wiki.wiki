This wiki is temporarily to hold notes on development of the Ceph RadosGW S3 static website code.

# TODO
- CivetWeb only binds to IPv4, docs actually have an example of `port=[::]:80` that doesn't work

# Codebases

- Ceph
  - [Initial static-website code from Yehuda](https://github.com/ceph/ceph/tree/wip-static-website)
  - [Base static-website code, rebased to master](https://github.com/robbat2/ceph/tree/wip-static-website-robbat2-master)
  - [Base static-website code, active dev](https://github.com/robbat2/ceph/tree/wip-static-website-robbat2-master)
- [Ceph S3-tests](https://github.com/ceph/s3-tests/)
- [Yehuda's Obo tool](https://github.com/yehudasa/obo)

# References

- http://tracker.ceph.com/issues/4097
- http://aws.amazon.com/about-aws/whats-new/2012/12/27/root-domain-support-on-amazon-s3-hosted-websites/
- http://docs.aws.amazon.com/AmazonS3/latest/dev/HowDoIWebsiteConfiguration.html
- https://github.com/s3tools/s3cmd/blob/master/S3/S3.py#L385

# Documentation notes

- `mod_autoindex`: S3 explicitly does NOT support any functionality to automatically create an index for a bucket in website mode. http://docs.aws.amazon.com/AmazonS3/latest/dev/IndexDocumentSupport.html#IndexDocumentsandFolders