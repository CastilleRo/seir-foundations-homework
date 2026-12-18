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
| Maarek Sections 12 and 13 quizzes | `screenshots/Maarek_Section12_quiz.jpg`, `Maarek_Section13_quiz.jpg` | Yes |
| Udemy screenshots | `screenshots/Udemy_TFCert_Sections3-4.jpg`, `Udemy_AWSTF_Sections2-3.jpg` | Yes |
| 21 runs | `runs/run01` ... `runs/run21` | Yes |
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

## 21 runs evidence table

| Run | Date (local) | Plan time (ET) | VPC name | CIDR | Plan | Destroy | Plan file | Screenshot |
|-----|--------------|----------------|----------|------|------|---------|-----------|------------|
| 1 | 2026-12-16 | 08:07 PM | run01 | 10.162.0.0/16 | 18 to add | 18 destroyed | `runs/run01/tfplan-1797469642.txt` | `runs/run01/run01_resource_map.jpg` |
| 2 | 2026-12-16 | 08:45 PM | run02 | 10.163.0.0/16 | 18 to add | 18 destroyed | `runs/run02/tfplan-1797471949.txt` | `runs/run02/run02_resource_map.jpg` |
| 3 | 2026-12-17 | 10:05 AM | run03 | 10.164.0.0/16 | 18 to add | 18 destroyed | `runs/run03/tfplan-1797519909.txt` | `runs/run03/run03_resource_map.jpg` |
| 4 | 2026-12-17 | 10:28 AM | run04 | 10.165.0.0/16 | 18 to add | 18 destroyed | `runs/run04/tfplan-1797521286.txt` | `runs/run04/run04_resource_map.jpg` |
| 5 | 2026-12-17 | 10:41 AM | run05 | 10.166.0.0/16 | 18 to add | 18 destroyed | `runs/run05/tfplan-1797522064.txt` | `runs/run05/run05_resource_map.jpg` |
| 6 | 2026-12-17 | 10:55 AM | run06 | 10.167.0.0/16 | 18 to add | 18 destroyed | `runs/run06/tfplan-1797522929.txt` | `runs/run06/run06_resource_map.jpg` |
| 7 | 2026-12-17 | 11:39 AM | run07 | 10.168.0.0/16 | 18 to add | 18 destroyed | `runs/run07/tfplan-1797525578.txt` | `runs/run07/run07_resource_map.jpg` |
| 8 | 2026-12-17 | 11:54 AM | run08 | 10.169.0.0/16 | 18 to add | 18 destroyed | `runs/run08/tfplan-1797526484.txt` | `runs/run08/run08_resource_map.jpg` |
| 9 | 2026-12-17 | 12:04 PM | run09 | 10.170.0.0/16 | 18 to add | 18 destroyed | `runs/run09/tfplan-1797527060.txt` | `runs/run09/run09_resource_map.jpg` |
| 10 | 2026-12-17 | 01:02 PM | run10 | 10.171.0.0/16 | 18 to add | 18 destroyed | `runs/run10/tfplan-1797530538.txt` | `runs/run10/run10_resource_map.jpg` |
| 11 | 2026-12-17 | 01:14 PM | run11 | 10.172.0.0/16 | 18 to add | 18 destroyed | `runs/run11/tfplan-1797531291.txt` | `runs/run11/run11_resource_map.jpg` |
| 12 | 2026-12-17 | 01:39 PM | run12 | 10.173.0.0/16 | 18 to add | 18 destroyed | `runs/run12/tfplan-1797532742.txt` | `runs/run12/run12_resource_map.jpg` |
| 13 | 2026-12-17 | 02:28 PM | run13 | 10.174.0.0/16 | 18 to add | 18 destroyed | `runs/run13/tfplan-1797535707.txt` | `runs/run13/run13_resource_map.jpg` |
| 14 | 2026-12-17 | 05:05 PM | run14 | 10.175.0.0/16 | 18 to add | 18 destroyed | `runs/run14/tfplan-1797545109.txt` | `runs/run14/run14_resource_map.jpg` |
| 15 | 2026-12-17 | 05:14 PM | run15 | 10.176.0.0/16 | 18 to add | 18 destroyed | `runs/run15/tfplan-1797545673.txt` | `runs/run15/run15_resource_map.jpg` |
| 16 | 2026-12-17 | 06:21 PM | run16 | 10.177.0.0/16 | 18 to add | 18 destroyed | `runs/run16/tfplan-1797549689.txt` | `runs/run16/run16_resource_map.jpg` |
| 17 | 2026-12-17 | 06:32 PM | run17 | 10.178.0.0/16 | 18 to add | 18 destroyed | `runs/run17/tfplan-1797550320.txt` | `runs/run17/run17_resource_map.jpg` |
| 18 | 2026-12-17 | 06:48 PM | run18 | 10.179.0.0/16 | 18 to add | 18 destroyed | `runs/run18/tfplan-1797551338.txt` | `runs/run18/run18_resource_map.jpg` |
| 19 | 2026-12-17 | 06:59 PM | run19 | 10.180.0.0/16 | 18 to add | 18 destroyed | `runs/run19/tfplan-1797551967.txt` | `runs/run19/run19_resource_map.jpg` |
| 20 | 2026-12-17 | 07:14 PM | run20 | 10.181.0.0/16 | 18 to add | 18 destroyed | `runs/run20/tfplan-1797552860.txt` | `runs/run20/run20_resource_map.jpg` |
| 21 | 2026-12-17 | 07:27 PM | run21 | 10.182.0.0/16 | 18 to add | 18 destroyed | `runs/run21/tfplan-1797553636.txt` | `runs/run21/run21_resource_map.jpg` |

Every plan said 18 to add, 0 to change, 0 to destroy. Every destroy said 18 destroyed, and `terraform state list` was empty after each one.
