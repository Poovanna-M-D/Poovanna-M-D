### Hi, I'm Poovanna M D

I have around 3.6 years of experience, starting as a Junior Support Engineer and currently working as a Platform Operations Specialist. I'm now moving into cloud security, building my AWS skills hands-on, one project at a time, and documenting each one here.

Every project below runs in my own AWS account: I break something on purpose, or find a way in, then fix it and write up what I learned.

### Projects

- [aws-account-security-starter](https://github.com/Poovanna-M-D/aws-account-security-starter) — AWS account with MFA-protected sign-in and permanent CloudTrail logging, tested end to end.
- [aws-s3-security-starter](https://github.com/Poovanna-M-D/aws-s3-security-starter) — An S3 bucket secured with Block Public Access, encryption and versioning, then tested by trying to expose it and tracing the blocked attempt in CloudTrail.
- [aws-s3-alerting](https://github.com/Poovanna-M-D/aws-s3-alerting) — Automatic email alerts for S3 bucket policy changes, built with CloudTrail, EventBridge, Lambda (Python) and SNS, with a least-privilege role.
- [aws-s3-auto-remediation](https://github.com/Poovanna-M-D/aws-s3-auto-remediation) — Auto-fixes S3 Block Public Access changes with EventBridge and Lambda, and emails what happened.
- [aws-s3-auto-remediation-terraform](https://github.com/Poovanna-M-D/aws-s3-auto-remediation-terraform) — The same auto-fix, rebuilt in Terraform: when Block Public Access is weakened, Lambda turns it back on and emails me.
- [aws-cloudgoat-iam-privesc-rollback](https://github.com/Poovanna-M-D/aws-cloudgoat-iam-privesc-rollback) — My first project from the attacker's side: using CloudGoat to practise an IAM privilege escalation, going from a low-privilege user to full admin through a policy version rollback, then reverting and cleaning up.

### Skills and tools

- **AWS:** IAM, S3, CloudTrail, EventBridge, Lambda, SNS, CloudShell
- **Infrastructure as code:** Terraform
- **Scripting:** Python
- **Security tooling:** CloudGoat (Rhino Security Labs)

### Contact

- Email: prajwal18poovanna@gmail.com
- LinkedIn: [linkedin.com/in/poovanna-m-d](https://www.linkedin.com/in/poovanna-m-d/)
