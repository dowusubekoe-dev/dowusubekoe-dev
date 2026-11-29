# Rebuilding in Public: Week 1 Finished. Security, Terraform, and a Failover Test (LinkedIn post)

Published on LinkedIn, November 29, 2026: https://www.linkedin.com/posts/derekowusubekoe_aws-terraform-cloudsecurity-share-7532805435570102272-RTVI
Medium article: https://medium.com/@dowusubekoe/rebuilding-in-public-week-1-finished-security-terraform-and-a-failover-test-ad24522392b0

Copied from the live LinkedIn post on November 29, 2026 (verified read-only in Derek's Chrome at about 9:10 AM EST; LinkedIn showed the post as published about 9:00 AM EST). Links appear below as LinkedIn displays them (lnkd.in wrapped). The original draft is kept in 00-blog-repository/02-drafts/. The day7-04 ASG healing screenshot was uploaded natively to the post.

---

Week 1 of my 30-day cloud lab is finished.

Days 5 to 7: turned on the security stack (and caught a Security Hub standard that had never finished enabling), rebuilt the whole hand-built stack as Terraform (39 resources, applied and destroyed clean), then simulated an availability zone failure.

The replacement instance was up in 37 seconds, full capacity in 3m31s, zero downtime. November cost so far: $16.37 against a $10 budget. I am publishing the numbers either way.

Full write-up on Medium: https://lnkd.in/gDa-3rVk

Code and lab notes on GitHub: https://lnkd.in/gJ8mthTA

Next: Week 2 on Azure, SmartLead on Container Apps with Terraform.

#AWS #Terraform #CloudSecurity #CloudEngineering #DevOps
