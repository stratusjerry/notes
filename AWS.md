AWS notes
===

Cloudshell get Bedrock data retention mode
```bash
# Verify auth
aws sts get-caller-identity
# Check Bedrock review status
aws bedrock get-account-data-retention --region us-east-1
```
