# terraform-aws-s3-zip-uploader

Terraform module to extract a local ZIP file into an S3 bucket, for sets of
files that aren't known until apply, such as a build's output.

## Features

- Upload files that don't exist at plan time, as one ZIP
- Extract into any S3 bucket, under any key prefix
- Content type set from each file's extension, so static websites work
- Keep the ZIP in the destination bucket or in a bucket of its own
- The uploader can only read the ZIP and write to the destination bucket

## Usage

```hcl
module "s3_zip_uploader" {
  source = "github.com/cruxstack/terraform-aws-s3-zip-uploader?ref=v1.x.x"

  artifact_src_local_path = "${path.module}/dist/website.zip"
  artifact_dst_bucket_arn = "arn:aws:s3:::example-website"
}
```

See [`examples/s3-website`](examples/s3-website) for a static website built
with Docker and uploaded to a bucket.

## Inputs

This module also accepts the [`cloudposse/label/null`](https://registry.terraform.io/modules/cloudposse/label/null/latest) context inputs, such as `name`, `tags` and `context`.

| Name | Description | Type | Default | Required |
| --- | --- | --- | --- | --- |
| `artifact_src_local_path` | Local path of the artifact zip file where Terraform is executed. | `string` | n/a | yes |
| `artifact_dst_bucket_arn` | ARN of the destination S3 bucket to upload the contents of the zip file. | `string` | n/a | yes |
| `artifact_dst_bucket_path` | Path in the destination S3 bucket to upload the contents of the zip file. | `string` | `"/"` | no |
| `artifact_src_bucket_arn` | ARN of the S3 bucket to store the source artifact zip file. Defaults to the destination bucket if not provided. | `string` | `""` | no |
| `artifact_src_bucket_path` | Path in the S3 bucket where the source artifact zip file is located. | `string` | `"__upload__/artifact.zip"` | no |

See the [registry](https://registry.terraform.io/modules/cruxstack/s3-zip-uploader/aws/latest?tab=inputs)
for every input.

## Outputs

This module has no outputs.

## How it works

The module uploads the ZIP to `artifact_src_bucket_path` in the source bucket,
then invokes a Lambda function that writes each file in it to the destination
bucket under `artifact_dst_bucket_path`. Keep in mind:

- By default the ZIP stays in the destination bucket at
  `__upload__/artifact.zip`. Set `artifact_src_bucket_arn` to keep it
  elsewhere, such as out of a website bucket.
- `artifact_dst_bucket_path` is a key prefix, so end it with a slash, such as
  `site/`.
- Objects that aren't in the ZIP are left in place, not deleted.
- The function is invoked through a data source, so it also runs during
  `terraform plan`.
- The function holds the whole ZIP in memory, with Lambda's default 128 MB and
  a 90-second timeout, so it suits small ZIPs such as websites.

## License

Apache-2.0. See [LICENSE](LICENSE).
