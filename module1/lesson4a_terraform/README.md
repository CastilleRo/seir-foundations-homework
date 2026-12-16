# Lesson 4A - Terraform (Weeks 8 and 9)

Week 7 work (VPC by hand): see [../lesson4_vpc](../lesson4_vpc)

| Item | File / evidence | Done? |
|------|-----------------|-------|
| Terraform prerequisite check | `screenshots/tf_prereq_check.jpg` | Yes |
| Rebuild class lab files 0-1 (apply) | `screenshots/tf_apply.jpg` | Yes |
| Console view of that VPC | `screenshots/tf_vpc_console.jpg` | Yes |
| Remote state: S3 bucket | `screenshots/tf_bootstrap.jpg` | TODO (bucket made in the console, not by Terraform) |
| Migrate state to S3 | `screenshots/tf_migrate.jpg` | TODO |
| Network apply: subnets, IGW, NAT, routes (18 resources) | `screenshots/tf_network_apply.jpg`, `screenshots/tf_network_apply_state.jpg` | Yes |
| Console resource map | `screenshots/tf_network_console.jpg` | Yes |
| Reviewed destroy (18 destroyed), bucket kept | `screenshots/tf_destroy.jpg` | Yes |
| BAM_8.1 own VPC | `screenshots/BAM_8.1.jpg` | Yes |
| Maarek Sections 12 and 13 quizzes | `screenshots/Maarek_Section12_quiz.jpg`, `Maarek_Section13_quiz.jpg` | TODO |
| Udemy screenshots | `screenshots/Udemy_TFCert_Sections3-4.jpg`, `Udemy_AWSTF_Sections2-3.jpg` | TODO |
| 21 runs | `runs/run01` ... `runs/run21` | TODO |
| Terraform interview quiz | `terraform_interview_Shibumi.txt` | TODO |
| Notes | `lesson4a_notes.md` | Yes (draft) |

## Files 0-1 rebuild and BAM_8.1 (evidence table)

| Item | Date (local) | Region | VPC ID | CIDR | Plan | Apply | Destroy | Screenshots |
|------|--------------|--------|--------|------|------|-------|---------|-------------|
| Class lab files 0-1 (`aws_vpc.app1`) | 2026-12-15 | us-east-1 | vpc-06dbf404d720b9b19 | 10.162.0.0/16 | 1 to add | 1 added, state list shows only `aws_vpc.app1` | 1 destroyed afterwards | `tf_apply.jpg`, `tf_vpc_console.jpg` |
| BAM_8.1 own VPC (`aws_vpc.mine`, folder `bam8_mine`) | 2026-12-16 | us-east-1 | vpc-0d8338fe83e8a764b | 10.162.0.0/16 | 1 to add | 1 added, `state show` checked | 1 destroyed, state list empty | `BAM_8.1.jpg` |

## Class 5 network build (evidence table)

| Date (local) | Time zone | Region | VPC ID | CIDR | Terraform | AWS provider | Plan | Apply result | Destroy result | Screenshots |
|--------------|-----------|--------|--------|------|-----------|--------------|------|--------------|----------------|-------------|
| 2026-12-15 | America/New_York | us-east-1 | vpc-09a7c666d642000b7 | 10.162.0.0/16 | v1.12.2 | v3.76.1 | 10 to add (saved as `network.tfplan`, text in `network-plan.txt`) | 10 added, 18 in state list | 18 destroyed, state list empty | `tf_network_apply.jpg`, `tf_network_apply_state.jpg`, `tf_network_console.jpg`, `tf_destroy.jpg` |

- **S3 state bucket:** `shibumi-tfstate-1843f`, kept after the destroy. State key `terraform_dec8/terraform.tfstate`.
- **Clean-up check:** NAT gateway showed Deleted, no Elastic IPs, `terraform state list` empty.
- **Not committed:** `terraform.tfstate`, `.terraform/`, `*.tfplan`.
