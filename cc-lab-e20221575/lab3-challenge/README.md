# Cloud Lab 3 Challenge Submission — Secure S3 Bucket

- **Student name:** MA Sovitchea
- **Student ID:** e20221575
- **Learner Lab user name:** voclabs/user5623129=MA_SOVITCHEA
- **Bucket name:** clab-datastore-e20221575
- **Date completed:** 20/Nov/2026

---

## 1. Bucket

![Bucket list](images/01-bucket.png)

## 2. Object ownership

![Object Ownership](images/02-object-ownership.png)

## 3. Public access policy

![Bucket policy](images/03a-bucket-policy.png)

![Public object details and object URL](images/03b-public-object-details.png)

![Public object loaded in the browser](images/03b-public-object.png)

![Private object denied](images/03c-private-object.png)

My policy is in [bucket-policy.json](bucket-policy.json). Explain which line limits public access to the `public/` folder:

The `Resource` line is `"arn:aws:s3:::clab-datastore-e20221575/public/*"`. It limits the public read permission to objects whose keys start with `public/`.

## 4. Versioning

![Versioning enabled](images/04-versioning.png)

![Original and updated versions of index.html](images/04b-object-versions.png)

I uploaded an updated `public/index.html` with the text “Updated traveler offers”. The Versions tab shows the new current version and the original `null` version, which was uploaded before versioning was enabled.

## 5. Lifecycle rule

![Lifecycle rule](images/05-lifecycle.png)

The enabled rule `noncurrent-to-standard-ia` applies to the entire bucket and is configured to move noncurrent versions to S3 Standard-IA after 30 days.

---

## Questions

1. You turned off parts of **Block Public Access** for this bucket. Why was that needed, and why is it still safe for the objects outside `public/`?

   This was needed to allow the public bucket policy. The policy only grants read access to `public/*`, so objects outside that prefix have no public permission. I checked this by opening `private.txt` at the bucket root and getting AccessDenied.

2. What is a **noncurrent version**? Give an example from your own test.

   A noncurrent version is an older copy kept after an object is overwritten. When I uploaded the updated `public/index.html`, the original page became noncurrent and the updated page became the current version.

3. Why move noncurrent versions to S3 Standard-IA instead of deleting them?

   Old versions may still be needed to recover an earlier page or undo a mistake. Standard-IA keeps them available at a lower storage cost for content that is rarely accessed.

## AI note (optional)

An AI tool suggested limiting the policy resource to `public/*`. I checked it by loading the public page successfully and confirming that the root-level private file returned AccessDenied.

## Clean up

- [x] All object versions deleted and the bucket deleted.
