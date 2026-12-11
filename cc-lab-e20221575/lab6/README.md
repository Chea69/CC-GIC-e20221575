# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** MA SOVITCHEA
- **Student ID:** e20221575
- **Learner Lab user name:** voclabs/user5623129=MA_SOVITCHEA
- **Bucket name:** my-bucket-053131272308
- **Date completed:** 11/Dec/2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

I uploaded PNG, JPG, PDF and TXT files. The Lambda function automatically created the `png/`, `jpg/`, `pdf/` and `txt/` folders and moved each file into the folder matching its extension.

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

The CloudWatch logs show that the function ran and counted the uploaded files. The output includes:

- `We have 1 jpg file(s).`
- `We have 1 pdf file(s).`
- `We have 1 png file(s).`
- `We have 1 txt file(s).`

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. **Describe, step by step, what happens from the moment you click Upload until the log line appears in CloudWatch. Name each AWS service involved.**

   The file is uploaded to the Amazon S3 bucket. S3 sends a PUT event to the configured trigger, which invokes the AWS Lambda function. Lambda uses its `LabRole` permissions to copy the file into a folder named after its extension and delete the original object. The function then counts the files and prints the results. The `print()` output is sent to Amazon CloudWatch Logs.

2. **Why was the trigger limited to PUT events? What would happen with All object create events?**

   PUT is used to trigger the function for uploaded files. The function's copy operation creates a copy event, not a PUT event, so it does not trigger itself again. With All object create events, the copy could invoke the function again; it would then try to copy the file onto the same key, causing an error and retries.

3. **The function uses LabRole. Which two permissions does this role need for the function to work?**

   It needs permission to access and modify objects in the S3 bucket, and permission to write execution logs to CloudWatch Logs.

4. **You never started or stopped a server in this lab. Who runs your code, and what do you pay for?**

   AWS Lambda runs the code on AWS-managed infrastructure. I pay for the number of function requests and the execution time/compute used, rather than keeping a server running all the time.

---

## Problems and how I solved them

No major problems.

## AI note (optional)

An AI tool suggested checking the S3 folder and CloudWatch Logs after each upload. I checked that the files were moved into the correct folders and that the expected file counts appeared in CloudWatch Logs.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
