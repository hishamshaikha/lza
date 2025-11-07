# Custom KMS Keys Implementation Summary

## Overview
This document summarizes the code modifications made to enable users to supply their own AWS KMS key ARNs in the Landing Zone Accelerator solution.

## Changes Made

### 1. Configuration Interface Updates

#### A. Global Config Models (`source/packages/@aws-accelerator/config/lib/models/global-config.ts`)

**Added:**
- `customCmkArn` field to `IServiceEncryptionConfig` interface
- `customCmkArn` field to `IS3EncryptionConfig` interface  
- New `ICentralKeysConfig` interface for core infrastructure keys
- `centralKeys` property to `IGlobalConfig` interface

**Purpose:**
- Allow users to specify custom KMS key ARNs for S3, Lambda, SQS, and CloudWatch encryption
- Provide central management for Management and Accelerator keys

#### B. Global Config Implementation (`source/packages/@aws-accelerator/config/lib/global-config.ts`)

**Added:**
- `customCmkArn` property to `ServiceEncryptionConfig` class
- `customCmkArn` property to `S3EncryptionConfig` class
- New `CentralKeysConfig` class implementation
- `centralKeys` property to `GlobalConfig` class

**Purpose:**
- Implement the TypeScript classes for the new configuration options

#### C. Security Config Models (`source/packages/@aws-accelerator/config/lib/models/security-config.ts`)

**Added:**
- `kmsKeyArn` field to `IEbsDefaultVolumeEncryptionConfig` interface

**Purpose:**
- Allow users to provide KMS key ARN directly for EBS encryption

#### D. Security Config Implementation (`source/packages/@aws-accelerator/config/lib/security-config.ts`)

**Added:**
- `kmsKeyArn` property to `EbsDefaultVolumeEncryptionConfig` class

**Purpose:**
- Implement the TypeScript class for EBS custom key ARN

### 2. Stack Implementations

#### A. Key Stack (`source/packages/@aws-accelerator/accelerator/lib/stacks/key-stack.ts`)

**Modified:** `createAcceleratorKey()` method

**Changes:**
- Added check for `props.globalConfig.centralKeys?.acceleratorKey`
- If custom ARN provided, use `Key.fromKeyArn()` instead of creating new key
- Store custom ARN in SSM parameter
- Early return with custom key

**Impact:**
- Audit account Accelerator key can now use customer-provided KMS key

#### B. Prepare Stack (`source/packages/@aws-accelerator/accelerator/lib/stacks/prepare-stack.ts`)

**Modified:** `createManagementKey()` method

**Changes:**
- Added check for `props.globalConfig.centralKeys?.managementKey`
- If custom ARN provided, use `Key.fromKeyArn()` instead of creating new key
- Store custom ARN in SSM parameter
- Early return with custom key

**Impact:**
- Management account key can now use customer-provided KMS key

#### C. Logging Stack (`source/packages/@aws-accelerator/accelerator/lib/stacks/logging-stack.ts`)

**Modified Methods:**
1. `createNonAuditS3Key()`
2. `createLambdaKey()`
3. `createSqsKey()`
4. `createCloudWatchKey()`

**Changes for each method:**
- Added check for custom CMK ARN in respective config section
- If custom ARN provided, use `Key.fromKeyArn()` instead of creating new key
- Store custom ARN in SSM parameter
- Skip key policy configuration for custom keys
- Fall back to creating new key if no custom ARN provided

**Impact:**
- S3, Lambda, SQS, and CloudWatch encryption can use customer-provided KMS keys

#### D. Security Stack (`source/packages/@aws-accelerator/accelerator/lib/stacks/security-stack.ts`)

**Modified:** `getOrCreateEbsEncryptionKey()` method

**Changes:**
- Added priority check for `kmsKeyArn` (direct ARN)
- If `kmsKeyArn` provided, use it directly via `Key.fromKeyArn()`
- Fallback to `kmsKey` (name reference) if no ARN
- Fallback to creating new key if neither provided

**Impact:**
- EBS default encryption can use customer-provided KMS key via direct ARN

### 3. Configuration Examples

The solution now supports configuration like:

```yaml
# global-config.yaml
centralKeys:
  managementKey: arn:aws:kms:us-east-1:111111111111:key/...
  acceleratorKey: arn:aws:kms:us-east-1:222222222222:key/...

s3:
  encryption:
    createCMK: true
    customCmkArn: arn:aws:kms:us-east-1:333333333333:key/...

lambda:
  encryption:
    useCMK: true
    customCmkArn: arn:aws:kms:us-east-1:444444444444:key/...

sqs:
  encryption:
    useCMK: true
    customCmkArn: arn:aws:kms:us-east-1:555555555555:key/...

logging:
  cloudwatchLogs:
    encryption:
      useCMK: true
      customCmkArn: arn:aws:kms:us-east-1:666666666666:key/...

# security-config.yaml
centralSecurityServices:
  ebsDefaultVolumeEncryption:
    enable: true
    kmsKeyArn: arn:aws:kms:us-east-1:777777777777:key/...
```

## Key Design Decisions

### 1. Backward Compatibility
- All custom ARN fields are **optional**
- If no custom ARN is provided, the solution creates keys as before
- Existing deployments continue to work without changes

### 2. Early Return Pattern
- Check for custom ARN first
- Return early to avoid executing key creation logic
- Maintains clean code structure

### 3. SSM Parameter Storage
- Custom key ARNs are stored in SSM parameters
- Same parameter names as auto-created keys
- Ensures downstream resources can reference keys consistently

### 4. No Key Policy Management for Custom Keys
- When using custom keys, the solution does NOT modify key policies
- User is responsible for configuring appropriate key policies
- Prevents unintended policy changes to customer-managed keys

### 5. Logging
- Added info-level logging when using custom keys
- Helps with debugging and audit trails
- Makes it clear in logs which keys are custom vs. created

## Testing Considerations

### Before Deployment
1. **Verify Key Existence**: Ensure custom keys exist in target regions
2. **Check Key Policies**: Verify policies allow required service principals
3. **Test IAM Permissions**: Confirm deployment role can access custom keys
4. **Region Alignment**: Ensure keys are in correct regions for their use

### After Deployment
1. **SSM Parameters**: Verify parameters contain correct custom ARNs
2. **Resource Encryption**: Confirm resources use custom keys
3. **CloudWatch Logs**: Check for any access denied errors
4. **Key Usage**: Monitor KMS key usage metrics

## Migration Path

### From Auto-Created to Custom Keys
1. Note ARNs of currently used keys from SSM parameters
2. Create new custom keys with same/better policies
3. Update configuration with custom ARNs
4. Deploy accelerator
5. Verify new keys are used
6. Optionally disable/delete old keys after verification

### From Custom Keys Back to Auto-Created
1. Remove custom ARN configurations
2. Deploy accelerator (will create new keys)
3. Resources will use newly created keys
4. Update any hardcoded ARN references

## Files Modified

### Configuration Files
1. `source/packages/@aws-accelerator/config/lib/models/global-config.ts`
2. `source/packages/@aws-accelerator/config/lib/global-config.ts`
3. `source/packages/@aws-accelerator/config/lib/models/security-config.ts`
4. `source/packages/@aws-accelerator/config/lib/security-config.ts`

### Stack Files
1. `source/packages/@aws-accelerator/accelerator/lib/stacks/key-stack.ts`
2. `source/packages/@aws-accelerator/accelerator/lib/stacks/prepare-stack.ts`
3. `source/packages/@aws-accelerator/accelerator/lib/stacks/logging-stack.ts`
4. `source/packages/@aws-accelerator/accelerator/lib/stacks/security-stack.ts`

### Documentation
1. `CUSTOM-KMS-KEYS.md` (new) - User guide
2. `CUSTOM-KMS-IMPLEMENTATION-SUMMARY.md` (new) - This file

## Benefits

1. **Compliance**: Meet regulatory requirements for key management
2. **Flexibility**: Use existing organizational keys
3. **Control**: Maintain key policies outside of LZA
4. **Integration**: Easier integration with existing AWS infrastructure
5. **Cost**: Potentially reduce KMS key costs by reusing keys

## Limitations

1. **Key Policy Management**: Users must manage policies for custom keys
2. **Regional**: Keys must exist in each region where used
3. **No Validation**: Solution doesn't validate key policies are correct
4. **Manual Migration**: Existing resources require manual key migration

## Future Enhancements

Potential improvements for future versions:

1. **Key Policy Validation**: Pre-deployment checks for required permissions
2. **Multi-Region Keys**: Support for AWS multi-region keys
3. **Automatic Migration**: Tools to migrate from old keys to new keys
4. **Policy Templates**: Generate recommended policies for custom keys
5. **Key Aliases**: Support referencing keys by alias instead of ARN

## Conclusion

This implementation provides comprehensive support for using custom KMS keys throughout the Landing Zone Accelerator while maintaining full backward compatibility. Users can now bring their own keys for all major encryption points in the solution.

