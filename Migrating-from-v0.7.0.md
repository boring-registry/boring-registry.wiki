# Migration from v0.7.0

This guide intends to give an overview on the breaking changes introduced in `v0.8.0`, as well as a how-to guide for the migration from `v0.7.0`.

## Breaking changes introduced in `v0.8.0`

### Internal storage layout

The internal storage layout within the S3/GCS storage backends was changed.
For Terraform modules in `v0.7.0` and before, we used:
```shell
bucket
└── <bucket_prefix>
    └── modules
        └── namespace=hashicorp
            └── name=tls-private-key
                └── provider=aws
                    ├── version=0.1.0
                    │   └── hashicorp-tls-private-key-aws-0.1.0.tar.gz
                    └── version=0.1.1
                        └── hashicorp-tls-private-key-aws-0.1.1.tar.gz
```
For `v0.8.0`, the storage layout is:
```shell
bucket
└── <bucket_prefix>
    └── modules
        └── hashicorp
            └── tls-private-key
                └── aws
                    ├── hashicorp-tls-private-key-aws-0.1.0.tar.gz
                    └── hashicorp-tls-private-key-aws-0.1.1.tar.gz
```

## Migration guide

1. Build or download the latest `boring-registry` binary

2. Make sure you're authenticated and authorized with sufficient permissions to make changes to S3/GCS
   * For AWS, the `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_DEFAULT_REGION` environment variables should be set
   * For GCS, the `GOOGLE_APPLICATION_CREDENTIALS` environment variable should be set
   * For MinIO, the `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`environment variables should be set

2. Run the `migrate` subcommand with your storage backend.
The `migrate` subcommand will copy the modules into the new storage layout without removing the old objects
   * For AWS S3
     ```shell
     boring-registry \
     migrate \
     --storage-s3-region=<aws_region> \
     --storage-s3-bucket=<bucket_name> \
     --storage-s3-prefix=<optional_prefix> \
     --dry-run=true
     ```

   * For GCS
     ```shell
     boring-registry \
     migrate \
     --storage-gcs-bucket=<bucket_name> \
     --storage-gcs-prefix=<optional_prefix)>
     --dry-run=true
     ```

   * For MinIO
     ```shell
     boring-registry \
     migrate \
     --storage-s3-region=eu-east-1 \
     --storage-s3-bucket=<bucket_name> \
     --storage-s3-prefix=<optional_prefix> \
     --storage-s3-endpoint=https://minio.example.com \
     --storage-s3-pathstyle=true \
     --dry-run=true
     ```

4. Verify the proposed changes from the logs
5. Re-run with `--dry-run=false`
6. Upgrade the boring-registry to `>= v0.8.0`
7. If everything went well, remove the pre-`v0.8.0` objects