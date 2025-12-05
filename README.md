# CloudFront-Web-Delivery
Will also set up CloudFront to distribute a website globally


# Website Delivery with CloudFront



**Author:** Darryl Brown  
**Email:** darrylbrown1991@gmail.com

---

## Website Delivery with CloudFront

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-networks-cloudfront_1dddddwe)

---

## Introducing Today's Project!

In this project, I will do the first stage of a Three-Tier architecture which is the presentation tier. Presentation tier which is all about how an application interacts with the user it's the face of a website. I will create a storage space in S3 for a website's files. Will also set up CloudFront to distribute a website globally. And manage permissions for both S3 and CloudFront. 

### Tools and concepts

Services I used were S3 and CloudFront. Key concepts include content delivery network (CDN), distribution, Origin Access control (OAC), performance load times, S3 static website hosting vs CloudFront as well.

### Project reflection

The most challenging part was understanding origin access control. It was most rewarding to see and compare hosting with S3 vs CloudFront and to see which hosting would be better and more cost efficient for what's needed at the time. 

I chose to do this project today to see and demonstrate the differences between hosting with S3 vs CloudFront. And to also build the base for my three-tier web app. 

---

## Set Up S3 and Website Files

I started the project by creating an S3 bucket to store content. I can't use CloudFront for this task because CloudFront is a content delivery network that simply hosts content that is stored somewhere else, like Amazon S3.

The three files that make up my website are index.html, which is the main file for a website. It's where I organize the text, pictures, and everything that makes up a webpage. A style.css, is where I write down the visual appearance of a website's HTML elements. It controls everything from font sizes and colors to layout designs, helping me keep a consistent style across my website. And script.js, which is a JavaScript file that adds interaction to a website. It's where I would write the instructions for making things on a website move or change when you click a button or submit a form.

I validated that my website files work by opening it from within my folder to a web browser. 

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-networks-cloudfront_qgo7wcd3)

---

## Exploring Amazon CloudFront

Amazon CloudFront is a content delivery network, which means it speeds up the distribution of a static and dynamic web content. Businesses and developers use CloudFront because it caches a website content in multiple servers around the world. When a user requests content that is serving with CloudFront, the request is routed to the edge location that provides the lowest latency, so content is delivered with the best possible performance.

To use Amazon CloudFront, you set up distributions, which are set of instructions that tells CloudFront how to deliver the content. It specifies where my website's files are stored, how they should be cached, and other delivery settings like security standards. I set up a distribution for my a single website or app. The origin is my S3 Bucket.

My CloudFront distribution's default root object is in my S3 which should be my index.html that AWS Cloud Front will fetch.

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-networks-cloudfront_qgo7wcdt)

---

## Handling Access Issues

When I tried visiting my distributed website, I ran into an access denied error because I did not set up the proper permissions. By default, S3 buckets are private. CloudFront needs explicit permission to access the files in my bucket.

My distribution's origin access settings were private by default. This caused the access denied error because CloudFront needs permission and I also need to give permissions in my S3 to make it's contents access granted to others.

To resolve the error, I set up origin access control (OAC). OAC is Origin access control settings (recommended). Meaning my S3 Bucket can restrict access to only CloudFront. 

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-networks-cloudfront_egrhntyu)

---

## Updating S3 Permissions

Once I set up my OAC, I still needed to update my bucket policy because the OAC's role is that it makes sure only CloudFront can access the files stored in the S3 bucket. For this restricted access to be effective, the S3 bucket's policy still needs to explicitly grant the OAC permission to the bucket's contents.

Creating an OAC automatically gives me a policy I could copy, which grants CloudFront access.

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-networks-cloudfront_eg98ntyu)

---

## S3 vs CloudFront for Hosting

In S3 enabled static website hosting I initially had an error because static website hosting requires public access, NOT CloudFront style private access.

I tried resolving this by unchecking Block all public access doesn't grant permission to access the objects. It simply stops blocking all public access attempts. I still ran into an error because I still need a bucket policy to explicitly grant permissions. When I set up a bucket policy that allows public read access, I'm telling AWS to let anyone on the internet to read the files in the bucket.

I could finally see my S3 hosted website when update my bucket JSON policy giving permission for objects to be publicly read. 

Compared to the permission settings for my CloudFront distribution, using S3 meant I had to enable public access to my bucket. I preferred using CloudFront because it meant bucket access is restrict to CloudFront only which is great for security.

---

## S3 vs CloudFront Load Times

Load time means how quickly content on the website loads. The load times for the CloudFront site were faster than the S3 site because CloudFront's CDN caches content closer to users globally, while S3 static website hosting serves files directly from a single region.

A business would prefer CloudFront when they need fast global performance, secure delivery, and private access to S3 content. It also enables HTTPS for custom domains, advanced caching, and enterprise level protection like WAF and DDoS mitigation. S3 static website hosting might be sufficient for small, simple, or low-traffic sites where security and global performance are not critical. It’s the cheapest, quickest way to host a public site, but it requires making the bucket public and doesn’t support HTTPS on custom domains without CloudFront.

![Image](http://learn.nextwork.org/sincere_vermilion_playful_beaver/uploads/aws-networks-cloudfront_12verpuh)

---

---
