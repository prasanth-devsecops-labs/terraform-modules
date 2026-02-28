# Terraform AWS instance

This module creates AWS EC2 instance

## Inputs
* project - (Required) string type, user must provide project name.
* environment - (Required) string type, user must provide environment name.
* ami_id - (Required) string type, user must provide ami_id of the instance.
* instance_type - (Optional) string type, default is t3.micro, users can override.
* sg_ids - (Required) list of string type, user must provide list of security group ids instance should have
* tags - (Optional) map type, user can provide tags that they want to attach to instance.

## Outputs
* instance_id - ID of the instance created
* public_ip - Public IP of the instance created
* private_ip - Private IP of the instance created
