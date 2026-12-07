# Lesson 4 — VPC (Week 7)

| Item | File | Done? |
|------|------|-------|
| Bahga section 2.6 | — | TODO |
| `RFC_1918_Explanation.md` | — | TODO |
| Maarek SAA Section 27 | `screenshots/Maarek_Section27_quiz.jpg` | TODO |
| Subnet Mask - Explained video | — | TODO |
| Professor Messer Network+ 1.6 and 1.7 | — | TODO |
| Network architecture | `network_architecture_Shibumi.txt` | Yes |
| Class EC2 lab in my VPC: port 80, one per public subnet | `screenshots/public_subnet_a.jpg`, `public_subnet_b.jpg`, `public_subnet_c.jpg` | Yes |
| EC2 instance table (Section 5.4) | in this README | Yes |
| Notes: how I put each EC2 in a different subnet | `lesson4_notes.md` | Yes |
| Cisco Binary Game | `screenshots/binary_game_high_score.jpg` | TODO |
| Subnetting practice (20 questions) | `subnetting_practice_Shibumi.txt` | TODO |

## EC2 instance table

| Instance | Date (local) | Time zone | AZ | Public subnet (from my design) | Public Host IP | VPC ID | Instance ID | Public IPv4 DNS | Screenshot | Terminated? |
|----------|--------------|-----------|----|--------------------------------|--------------|--------|-------------|-----------------|------------|-------------|
| A | 2026-12-01 | America/New_York | us-east-1a | 10.162.1.0/24 | 10.162.1.24 | vpc-02b9fe7710efc9bd3 | i-0bd98030c05ecba1b | ec2-44-210-142-45.compute-1.amazonaws.com | `screenshots/public_subnet_a.jpg` | Yes |
| B | 2026-12-01 | America/New_York | us-east-1b | 10.162.2.0/24 | 10.162.2.247 | vpc-02b9fe7710efc9bd3 | i-0fe93bd051b6e32d3 | ec2-54-145-21-66.compute-1.amazonaws.com | `screenshots/public_subnet_b.jpg` | Yes |
| C | 2026-12-01 | America/New_York | us-east-1c | 10.162.3.0/24 | 10.162.3.144 | vpc-02b9fe7710efc9bd3 | i-03bde0ac39fab4ae7 | ec2-54-162-165-198.compute-1.amazonaws.com | `screenshots/public_subnet_c.jpg` | Yes |

- **My binary game high score:** TODO
- **Subnetting practice: how many I got right on the first try (out of 20), and the one that took me longest:** TODO
- **My VPC CIDR and region:** `10.162.0.0/16` in `us-east-1`
- **The hardest part of the design, in 2–3 sentences:** TODO
