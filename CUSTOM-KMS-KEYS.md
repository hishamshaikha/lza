# Using Custom KMS Keys with Landing Zone Accelerator

This document explains how to supply your own AWS KMS key ARNs instead of having the Landing Zone Accelerator create new keys.

## Overview

The Landing Zone Accelerator now supports using your existing KMS keys for encryption instead of automatically creating new ones. This is useful when you have:
- Existing KMS key management practices
- Compliance requirements for specific keys
- Cross-account or cross-region key sharing requirements
- Pre-configured key policies

## Configuration Options

### 1. Core Infrastructure Keys (global-config.yaml)

#### Central Keys Configuration

You can provide your own KMS keys for the core accelerator infrastructure:

```yaml
centralKeys:
  # Management account key (created in Management account, home region)
  managementKey: arn:aws:kms:us-east-1:111111111111:key/abcd1234-5678-90ab-cdef-EXAMPLE11111
  
  # Accelerator key (created in Audit account, home region)  
  acceleratorKey: arn:aws:kms:us-east-1:222222222222:key/abcd1234-5678-90ab-cdef-EXAMPLE22222
```

**Key Policy Requirements:**
- **Management Key**: Must allow CloudWatch Logs, SNS, and Accelerator roles
- **Accelerator Key**: Must allow CloudWatch Logs, SNS, Lambda, SQS, and other AWS services

#### S3 Encryption

```yaml
s3:
  encryption:
    createCMK: true
    customCmkArn: arn:aws:kms:us-east-1:333333333333:key/abcd1234-5678-90ab-cdef-EXAMPLE33333
    deploymentTargets:
      organizationalUnits:
        - Root
```

**Key Policy Requirements:**
- Must allow S3 service principal via `kms:ViaService` condition
- Must allow delivery.logs.amazonaws.com for log delivery

#### Lambda Encryption

```yaml
lambda:
  encryption:
    useCMK: true
    customCmkArn: arn:aws:kms:us-east-1:444444444444:key/abcd1234-5678-90ab-cdef-EXAMPLE44444
    deploymentTargets:
      organizationalUnits:
        - Root
```

**Key Policy Requirements:**
- Must allow Lambda service to use the key for environment variable encryption

#### SQS Encryption

```yaml
sqs:
  encryption:
    useCMK: true
    customCmkArn: arn:aws:kms:us-east-1:555555555555:key/abcd1234-5678-90ab-cdef-EXAMPLE55555
    deploymentTargets:
      organizationalUnits:
        - Root
```

**Key Policy Requirements:**
- Must allow SQS service principal

#### CloudWatch Logs Encryption

```yaml
logging:
  cloudwatchLogs:
    encryption:
      useCMK: true
      customCmkArn: arn:aws:kms:us-east-1:666666666666:key/abcd1234-5678-90ab-cdef-EXAMPLE66666
      deploymentTargets:
        organizationalUnits:
          - Root
```

**Note**: CloudWatch logs encryption requires the `encryption` property under `cloudwatchLogs`, with a `customCmkArn` field added to it.

**Key Policy Requirements:**
- Must allow logs.amazonaws.com service principal
- Must include encryption context condition for log groups

### 2. EBS Default Encryption (security-config.yaml)

You can provide a KMS key ARN directly for EBS default encryption:

```yaml
centralSecurityServices:
  ebsDefaultVolumeEncryption:
    enable: true
    # Option 1: Use a key ARN directly
    kmsKeyArn: arn:aws:kms:us-east-1:777777777777:key/abcd1234-5678-90ab-cdef-EXAMPLE77777
    
    # Option 2: Reference a key defined in keyManagementService.keySets
    # kmsKey: MyEbsKey
    
    deploymentTargets:
      organizationalUnits:
        - Workloads
```

**Important**: You can only specify ONE of `kmsKeyArn` or `kmsKey`, not both.

**Key Policy Requirements:**
- Must allow AutoScaling service-linked role
- Must allow EC2 service for volume operations
- Must allow `kms:CreateGrant` for AWS resources

## Complete Example Configuration

### global-config.yaml

```yaml
homeRegion: &HOME_REGION us-east-1
enabledRegions:
  - *HOME_REGION
  - us-west-2

managementAccountAccessRole: AWSControlTowerExecution

# Use custom central infrastructure keys
centralKeys:
  managementKey: arn:aws:kms:us-east-1:111111111111:key/management-key-id
  acceleratorKey: arn:aws:kms:us-east-1:222222222222:key/accelerator-key-id

# S3 encryption with custom key
s3:
  encryption:
    createCMK: true
    customCmkArn: arn:aws:kms:us-east-1:333333333333:key/s3-key-id
    deploymentTargets:
      organizationalUnits:
        - Root

# Lambda encryption with custom key
lambda:
  encryption:
    useCMK: true
    customCmkArn: arn:aws:kms:us-east-1:444444444444:key/lambda-key-id
    deploymentTargets:
      organizationalUnits:
        - Root

# SQS encryption with custom key
sqs:
  encryption:
    useCMK: true
    customCmkArn: arn:aws:kms:us-east-1:555555555555:key/sqs-key-id
    deploymentTargets:
      organizationalUnits:
        - Root

logging:
  account: LogArchive
  cloudwatchLogs:
    enable: true
    encryption:
      useCMK: true
      customCmkArn: arn:aws:kms:us-east-1:666666666666:key/cloudwatch-key-id
      deploymentTargets:
        organizationalUnits:
          - Root
```

### security-config.yaml

```yaml
centralSecurityServices:
  ebsDefaultVolumeEncryption:
    enable: true
    kmsKeyArn: arn:aws:kms:us-east-1:777777777777:key/ebs-key-id
    deploymentTargets:
      organizationalUnits:
        - Root
```

## Key Policy Templates

### S3 Encryption Key Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Enable IAM User Permissions",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT-ID:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "Allow S3 to use the key",
      "Effect": "Allow",
      "Principal": {
        "Service": "s3.amazonaws.com"
      },
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:ReEncrypt*",
        "kms:GenerateDataKey*",
        "kms:DescribeKey"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "kms:ViaService": "s3.REGION.amazonaws.com"
        }
      }
    },
    {
      "Sid": "Allow CloudWatch Logs",
      "Effect": "Allow",
      "Principal": {
        "Service": "logs.REGION.amazonaws.com"
      },
      "Action": [
        "kms:Encrypt*",
        "kms:Decrypt*",
        "kms:ReEncrypt*",
        "kms:GenerateDataKey*",
        "kms:Describe*"
      ],
      "Resource": "*"
    }
  ]
}
```

### EBS Encryption Key Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Enable IAM User Permissions",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT-ID:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "Allow service-linked role use",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT-ID:role/aws-service-role/autoscaling.amazonaws.com/AWSServiceRoleForAutoScaling"
      },
      "Action": [
        "kms:Decrypt",
        "kms:DescribeKey",
        "kms:Encrypt",
        "kms:GenerateDataKey*",
        "kms:ReEncrypt*"
      ],
      "Resource": "*"
    },
    {
      "Sid": "Allow Autoscaling to create grant",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT-ID:role/aws-service-role/autoscaling.amazonaws.com/AWSServiceRoleForAutoScaling"
      },
      "Action": "kms:CreateGrant",
      "Resource": "*",
      "Condition": {
        "Bool": {
          "kms:GrantIsForAWSResource": "true"
        }
      }
    }
  ]
}
```

## Backward Compatibility

All custom KMS key ARN options are **optional**. If you don't provide custom ARNs:
- The solution will create new KMS keys as before
- Existing deployments will continue to work without changes
- You can migrate to custom keys incrementally

## Migration Guide

To migrate from LZA-managed keys to custom keys:

1. **Create your custom KMS keys** in the appropriate accounts/regions
2. **Configure key policies** with the required permissions (see templates above)
3. **Update your configuration files** with the custom ARNs
4. **Run the accelerator pipeline**
5. **Verify** that resources are using the new keys via SSM parameters

## Important Notes

1. **Region Matching**: Custom keys must exist in the same region where they'll be used
2. **Key Policies**: Ensure custom keys have appropriate policies before deployment
3. **Cross-Account**: For organization-wide keys, configure cross-account access in key policies
4. **Encryption Context**: CloudWatch Logs keys require specific encryption context conditions
5. **Service Principals**: Each service requires specific principal access in key policies
6. **Existing Resources**: Resources created with old keys will need to be migrated manually

## Troubleshooting

### Common Issues

1. **Access Denied Errors**
   - Verify key policy allows the service principal
   - Check that the key is in the correct region
   - Ensure cross-account access is configured (if needed)

2. **Key Not Found**
   - Verify the ARN is correct and the key exists
   - Check that you have permissions to view the key
   - Ensure the key is not disabled or pending deletion

3. **Invalid Configuration**
   - Only specify one of `kmsKey` or `kmsKeyArn` for EBS encryption
   - Ensure ARNs are properly formatted
   - Check YAML syntax in configuration files

## Support

For issues or questions:
1. Review the key policy requirements above
2. Check AWS CloudWatch Logs for deployment errors
3. Verify SSM parameters are created with correct ARN values
4. Consult AWS KMS documentation for service-specific requirements

## References

- [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/)
- [S3 Encryption with KMS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)
- [CloudWatch Logs Encryption](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/encrypt-log-data-kms.html)
- [EBS Encryption](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSEncryption.html)

