
This is ideal for golden image pipelines where a central team builds and watermarks AMIs, then shares them to application teams. By default, the watermark is inherited by derivative images, letting consumers verify that an AMI originated from your account.

## Configuration Reference

### Required

- `watermark_names` ([]string) - A list of 1 to 5 watermark names to attach to each AMI. Each name must be 3–128 characters and contain only alphanumeric characters, parentheses, square brackets, spaces, periods, slashes, dashes, single quotes, at-signs, or underscores.

### Optional

In addition to the above, the following standard AWS authentication fields are supported:

- `access_key` (string) - AWS access key
- `secret_key` (string) - AWS secret key
- `region` (string) - AWS region
- `profile` (string) - AWS shared credentials profile
- `assume_role` (block) - IAM role to assume

See the [shared AWS authentication documentation](/docs/builder/amazon#authentication) for full details.

## IAM Permissions

The credentials used must have the `ec2:AttachImageWatermark` permission on the target AMIs.

Minimal IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:AttachImageWatermark",
      "Resource": "arn:aws:ec2:*::image/*"
    }
  ]
}
```

## Example Usage

### Single Watermark

```hcl
post-processor "aws-ami-watermark" {
  watermark_names = ["my-org/golden-image"]
}
```

### Multiple Watermarks

```hcl
post-processor "aws-ami-watermark" {
  watermark_names = [
    "my-org/golden-image",
    "compliance/cis-hardened"
  ]
}
```

### Chaining with ami-copy

Watermarks propagate through CopyImage automatically. Place `ami-watermark` before `ami-copy` to ensure all downstream copies inherit provenance.

```hcl
build {
  sources = ["source.amazon-ebs.base"]

  post-processor "aws-ami-watermark" {
    watermark_names = ["central-team/approved"]
  }

  post-processor "aws-ami-copy" {
    ami_users = ["111111111111", "222222222222"]
  }
}
```

### Golden Image Pipeline

```hcl
build {
  sources = ["source.amazon-ebs.golden"]

  post-processor "aws-ami-watermark" {
    watermark_names = [
      "platform-team/golden-base",
      "security/cis-level1"
    ]
  }

  post-processor "aws-ami-copy" {
    ami_users       = ["333333333333"]
    ensure_available = true
  }
}
```

## How It Works

1. Validates builder compatibility (ebs, ebssurrogate, ebsvolume, chroot, instance)
2. Parses AMI IDs from the upstream artifact
3. For each region/AMI pair, creates a regional EC2 client
4. Calls `AttachImageWatermark` for each configured watermark name
5. Logs the returned watermark key (`accountId:watermarkName`)
6. Passes the original artifact through unchanged to downstream post-processors

## Watermark Propagation

Watermarks automatically propagate through:
- `CreateImage`
- `CopyImage`
- `CreateRestoreImageTask`

Only the owner of an AMI can attach or detach watermarks on that AMI. Accounts that receive a shared AMI via launch permissions cannot detach watermarks from your source AMI. However, a derivative AMI (for example, one created with `CopyImage` or `CreateImage`) is owned by the account that created it, and that owner can detach inherited watermarks from it. Detaching a watermark from an AMI does not remove it from derivatives that already carry it.

Watermarks are therefore inherited by default but not enforced. They cannot be forged: the watermark key is always prefixed with the account ID of the account that attached it, so a present watermark reliably indicates provenance, but the absence of a watermark proves nothing. To require provenance, combine watermarks with:

- [Allowed AMIs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-allowed-amis.html) criteria that only permit images carrying your watermark key (for example, `111122223333:*`), enforced across your organization with a declarative policy
- A service control policy that denies `ec2:DetachImageWatermark` to all but trusted administrators

See [Use AMI watermarks to track and identify AMIs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ami-watermark.html) for details.

## Notes

- Watermarks cannot be attached to public AMIs, and watermarked AMIs cannot be made public
- Only the AMI owner can attach or detach watermarks
- Owners of derivative AMIs, including accounts that copied a shared AMI, can detach inherited watermarks
- Watermark key format is `accountId:watermarkName`
- Maximum 5 watermarks per AMI
- If any watermark attachment fails, processing halts immediately (fail-fast)
