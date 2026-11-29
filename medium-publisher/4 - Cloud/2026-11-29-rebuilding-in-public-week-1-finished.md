# Rebuilding in Public: Week 1 Finished. Security, Terraform, and a Failover Test

Published on Medium, November 29, 2026: https://medium.com/@dowusubekoe/rebuilding-in-public-week-1-finished-security-terraform-and-a-failover-test-ad24522392b0

Copied from the live Medium post on November 29, 2026 (read at 8:54 AM EST). The post was scheduled by Derek and auto-published at 7:56 AM EST. The original draft is kept in 00-blog-repository/02-drafts/.

---

Week 1 of the 30-day cloud lab is complete: Days 5 to 7, all verified. Day 5 turned on the security stack and caught a problem in my own build. Day 6 rebuilt the entire hand-built stack as Terraform code. Day 7 simulated an availability zone failure and timed the recovery. The cost numbers are in this post too, including the part where I went over budget.

## Day 5: Security day, and the standard that never finished turning on

Day 5 switched on the detection and audit layer: GuardDuty, AWS Config with five managed rules, Amazon Inspector, and Security Hub.

The honest find came from Security Hub. The AWS Foundational Security Best Practices standard had sat at INCOMPLETE since the build. It had never finished enabling. I found it, re-enabled it, and it reached READY the same day. A control you believe is on, but is not, is worse than a control you know is off, because you plan around protection you do not have.

The starting score, recorded when the standard first enabled, was 8 percent. That number needs its caveat printed next to it: the snapshot was taken minutes after enablement, when only a fraction of the controls had been evaluated. By the end of Week 1, the Foundational score read from the CLI was 80 percent: 292 controls passed, 71 failed, of 363 evaluated. Across all standards, the overall score was 76 percent, with 390 controls evaluated. The gap between 8 and 80 is mostly wider evaluation plus real remediation, not a miracle jump, and the 71 failures are still there in the notes, named, not hidden.

[IMAGE: Security Hub with the Foundational Security Best Practices standard enabled and scoring. Captured on November 26, 2026, during the one-session rebuild; account ID masked.]

## Day 6: The hand-built stack became code

Everything from Days 1 to 4 was built by hand in the console and CLI. Day 6 rewrote it in Terraform: the VPC, NAT gateway, load balancer, Auto Scaling group, and RDS restored from the manual snapshot taken on Day 4, app-db-manual-1.

The plan said 39 resources to add, 0 to change, and 0 to destroy. I read the plan before applying, which is the whole point. The apply completed with all 39 created. Then, the same day, I destroyed the stack cleanly: 39 destroyed, state verified at 0 resources. The state bucket and the snapshot stay; they cost pennies, and they are the proof and the recovery point.

The discipline matters more than the tooling. Code that can build the whole environment can also remove it, and a lab that only ever grows is a bill that only ever grows.

[IMAGE: The Auto Scaling group running under Terraform management was rebuilt on November 26, 2026, for the recapture session.]

## Day 7: The checkpoint, and an availability zone failure on purpose

Day 7 re-applied the Terraform stack and then tested the claim the architecture makes: that losing one availability zone does not take the application down.

I removed us-east-1a from the Auto Scaling group and watched the log. The replacement instance was running in us-east-1b in 37 seconds. Full healthy capacity was restored in 3 minutes 31 seconds. The load balancer answered throughout. Zero downtime, and every second of it is in a timestamped log, week1/checkpoint/ha-test.log in the repository, not in my memory of the day.

[IMAGE: The Auto Scaling group healing after us-east-1a was removed, re-run test on November 26, 2026.]

[IMAGE: The target group after the re-run failover: two healthy targets across both zones, November 26, 2026.]

Then the stack was destroyed again and verified: state back to 0, the snapshot app-db-manual-1 kept, the lab fully off.

## The cost paragraph, unhidden

November to date: $16.37 against a $10 monthly budget. The forecast is $19.73. I am over, and the post says so.

The top three line items: Elastic Load Balancing $4.61, EC2-Other (EBS, elastic IPs, transfer) $3.38, and AWS Config $3.26. The load balancer bills whenever it exists, which is why the lab gets destroyed and rebuilt rather than left running. GuardDuty, Security Hub, and Inspector are still at $0 inside their free trials, and a check is already set for December 14, before those trials end and the billing starts.

[IMAGE: Cost Explorer, November 2026 spend by service, captured November 26, 2026.]

A budget is a control only if you publish the number when you miss it. Otherwise, it is a decoration.

## Code and full lab notes

Every command, script, note, and log for Days 1 to 7 is in the public repository, organized by day: https://github.com/dowusubekoe-dev/cloud-engineer-30-day-program

Next week: Week 2 moves to Azure. SmartLead, my lead capture project, goes onto Azure Container Apps, built with Terraform.

#AWS #Terraform #Cloud Security #Cloud Engineering #DevOps
