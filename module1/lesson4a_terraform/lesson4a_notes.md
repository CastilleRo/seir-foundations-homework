# Lesson 4A notes

## Remote state and the network (class 5 lab)

I built the class 5 network in a project folder called `terraform_dec8`, one file at a time, running init, validate, plan and apply after each change. The VPC is `aws_vpc.app1` with CIDR `10.162.0.0/16` in us-east-1, which comes from my Week 7 design. For remote state I made an S3 bucket in the console, added an `A-backend.tf` file with the bucket, key and region, and ran `terraform init`. Terraform asked whether to copy the existing state to the new backend, and I answered yes. That is what moved my state out of the local file, and afterwards my local `terraform.tfstate` was empty while `terraform state list` still showed the VPC. I did not use `-reconfigure`, because it would start an empty state and Terraform would forget the infrastructure it had already built. Then I added the 6 subnets (3 public, 3 private), the Internet Gateway, an Elastic IP, a NAT gateway and two route tables with 6 associations, which gave 18 resources in the state list. The NAT gateway has `depends_on = [aws_internet_gateway.igw]` because Terraform cannot see that dependency from references alone; the NAT sends traffic out through the IGW, but nothing in the NAT block names the IGW. I saved the plan with `-out`, read it (10 to add, 0 to destroy), and applied exactly that saved plan. Then I made a reviewed destroy plan (18 to destroy), applied it, and checked that the NAT gateway showed Deleted, no Elastic IPs were left, and the state list was empty. The S3 bucket was kept.

Note for Theo: I created the S3 bucket in the console instead of with a Terraform bootstrap step, so I have no "5 added" bootstrap screenshot.

## What went wrong (mistakes I made)

- I ran a bash command in a PowerShell terminal and got "The token '&&' is not a valid statement separator".
- Pasting into Git Bash added `^[[200~` to the front of a command. Shift+Insert fixed it.
- In PowerShell, `terraform plan -out=network.tfplan` failed with "Too many command line arguments". The dot splits the argument, so the fix is quotes: `terraform plan "-out=network.tfplan"`.
- Theo's `4-NAT.tf` points at an Internet Gateway named `balerica-vpc-igw`. Mine is named `igw`, so copying it as-is would have failed with an undeclared resource. Names have to match across files.
- I first moved my `lesson4a_terraform` folder into the Week 7 folder by accident and moved it back.

## Commands I now know by heart

- `terraform init`, `validate`, `plan`, `apply`, `state list`
- `terraform plan "-out=network.tfplan"` then `terraform show -no-color network.tfplan`
- `terraform apply "network.tfplan"` (applies exactly the reviewed plan)
- `terraform plan -destroy "-out=destroy.tfplan"`, then apply it
- `terraform init -migrate-state` (and never `-reconfigure`)
- `pwd` before any destroy


## 21 runs

I deployed the class lab 21 times from a separate `class5_21runs` folder that held only files 0 to 5, with local state. Each run built the same 18 resources: the VPC, 6 subnets, the Internet Gateway, an Elastic IP, a NAT gateway, 2 route tables and 6 route table associations. Between runs I changed only the VPC resource name and Name tag (`run01` to `run21`) and added 1 to the second octet of the CIDR, so run 1 was `10.162.0.0/16` and run 21 was `10.182.0.0/16`. I did the find and replace with a PowerShell command limited to the `.tf` files, because the editor's search also matched `terraform.tfstate.backup`, and state files should never be edited. After each plan I saved the plan to a file, wrote a readable copy with `terraform show`, applied that exact plan, and took the Resource map screenshot only after "Apply complete", since the private route table is created last and the map shows two route tables until then. I destroyed after every run and checked that `terraform state list` printed nothing, so no NAT gateway was left billing. The repetition made the cycle automatic, and the main lesson was that reading each plan before applying it catches name and CIDR mistakes before they reach AWS.
