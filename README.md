Terraform AWS EC2 Webserver (Using count & Conditional Logic)
📌 Overview

This project provisions AWS infrastructure using Terraform with a focus on:

Dynamic resource creation using count
Conditional logic using if/else expressions
Optional Elastic IP allocation
Route53 DNS configuration based on conditions
🧠 Key Concepts Used
🔢 1. count Meta Argument

Used to conditionally create resources:

count = var.enable_elastic_eip ? 1 : 0

👉 Meaning:

If true → resource is created
If false → resource is skipped
🔀 2. Conditional (If/Else) Logic

Example:

var.enable_elastic_eip ? aws_eip.webserver[0].public_ip : aws_instance.webserver.public_ip

👉 Terraform dynamically decides:

Use Elastic IP when enabled
Use Instance Public IP when disabled
