# Cloud Lab 3 Submission — AWS Storage Options

- **Student name:** MA Sovitchea
- **Student ID:** e20221575
- **Learner Lab user name:** voclabs/user5623129=MA_SOVITCHEA
- **Date completed:** 18/Nov/2026

---

## Part 2.1 — Amazon S3

### Bucket list

![S3 bucket list](images/01-s3-bucket-list.png)

### Uploaded files

![Objects in the bucket](images/02-s3-objects.png)

### Static website

![Static website in the browser](images/03-s3-website.png)

---

## Part 2.2 — Amazon EBS

### Volumes page

![Backup Volume in use](images/04-ebs-volumes.png)

### Attached volume (`lsblk`)

![lsblk output](images/05-ebs-lsblk.png)

The attached volume appeared as `/dev/nvme1n1` on both instances.

### File read on instance-2

![testfile.txt on instance-2](images/06-ebs-second-instance.png)

---

## Part 2.3 — Amazon EFS

### File system and mount targets

![clab-efs and its mount targets](images/07-efs-file-system.png)

### File created on instance-1

![Writing the file on instance-1](images/08-efs-write.png)

### File listed on instance-3

![Reading the file on instance-3](images/09-efs-read.png)

---

## Questions

1. After you turned on static website hosting, the endpoint first answered **403 Forbidden**. Why, and what changed after you added the bucket policy?

   The endpoint returned 403 because the objects did not yet have public read permission. The bucket policy allowed everyone to read the objects with `s3:GetObject`, so the page became accessible.
2. `testfile.txt` was still there after you moved **Backup Volume** to `instance-2`. What would have happened to a file saved on `instance-1`'s **root** volume after terminating `instance-1`?

   A file on the root volume would be lost when the instance was terminated because this lab uses the default Delete on termination setting. Backup Volume kept its file because it is a separate EBS volume.
3. Why did you run `mkfs` on `instance-1` but not on `instance-2`?

   I ran `mkfs` once to create the ext4 filesystem on the new volume. On instance-2, I mounted the existing filesystem. Formatting it again would erase the saved file.
4. Why could `instance-1` and `instance-3` use the EFS file system at the same time, when an EBS volume had to be detached first? Why did they have to be in the subnets of the mount targets?

   EFS supports shared file access from multiple instances through NFS. Our gp3 EBS volume was attached to one instance at a time, so I moved it by unmounting and detaching it first. The lab placed the instances in the mount-target subnets so each instance could reach a mount target in its own Availability Zone. EFS also supports access from other reachable subnets when network and security settings allow it.
5. For each need, choose S3, EBS or EFS and give one reason: (a) a website's images, (b) the disk of a database server, (c) a folder shared by several web servers.

   (a) S3 stores website images as objects. (b) EBS provides block storage for a database server disk. (c) EFS provides a folder that several web servers can access at the same time.

## Problems and how I solved them

- I accidentally created a 100 GiB volume. I replaced it with the required 8 GiB gp3 Backup Volume.
- I initially ran `lsblk` in CloudShell. I opened EC2 Instance Connect on the correct instance and repeated the command.
- A duplicated paste caused a `mkfs` command error. Running the command once with `/dev/nvme1n1` created the filesystem successfully.
- Building the EFS client on instance-1 succeeded in compilation but failed during packaging with `No space left on device`. I expanded its root EBS volume from 8 GiB to 16 GiB, extended the partition with `growpart`, extended ext4 with `resize2fs`, and reran the build successfully. I also expanded instance-3 to 16 GiB before building. These root-volume expansions were troubleshooting adjustments to the handout’s 8 GiB settings. Backup Volume stayed at 8 GiB.
- I installed efs-utils v3.4.0 using the updated handout’s rustup commands and mounted EFS with `-o tls` on both instances.

## AI note

An AI tool suggested expanding the root disk after the build ran out of space. I checked the new capacity using `lsblk` and `df -h /`, then verified that the package installed successfully. I checked the shared EFS mount by creating `file_from_1.txt` on instance-1 and reading the same contents on instance-3.

## Clean up

All listed lab resources were deleted. Cleanup confirmed on 18/Nov/2026.

- [x] Instances `instance-1`, `instance-2`, `instance-3` terminated.
- [x] `clab-efs` and **Backup Volume** deleted.
- [x] Security groups `efs-sg` and `ec2instances-sg` deleted.
- [x] S3 bucket emptied and deleted.
