You have many options for integrating with HMA to scan content on your platform. Just because HMA has features for different content types or a rules engine doesn't mean you have to use it. Here are some different configurations or setups that you might use to search for content on your platform.

# Simple End-To-End Integration
![Graphic showing end-to-end integration with your platform and HMA](https://user-images.githubusercontent.com/1654004/127725417-985c8ccf-bd8e-4174-9321-ba2e1d1bb597.png)

This is the simplest integration, and the one that uses all the features of HMA. It allows you to scan new content on your platform and call back into your own admin tools if you need to quarantine or hide any content that is matched. This is often a useful integration for testing HMA features (such as experimenting with a new hash or content type) by only sending it a sample of incoming traffic.

**Usecase**: Realtime content moderation of new content.
**Where to call HMA APIs From**: Where content is created, probably a webserver.
**What is passed into HMA**: An ID that you can track this content later and a URL that can be used to fetch the image from either your CDN or backend storage.

## End-To-End Special Case: S3 Backend

![Graphic showing shortcut when media backend is S3](https://user-images.githubusercontent.com/1654004/127725457-a2735c71-ffbc-4f5c-b20c-301559d0afbe.png)

As a special case, if your media backend is Amazon S3, there's a simpler integration path, described at [[How to Connect your s3 Bucket to HMA | How-to-Connect-your-s3-Bucket-to-HMA?]].

**Usecase**: Realtime content moderation of new content.
**Where to call HMA APIs From**: Nowhere! It will trigger from Amazon's s3 events.
**What is passed into HMA**: The s3 bucket name and filename.

# Highest Throughput End-to-End Integration

![Graphic showing hashing and webserver skipping the hasher component](https://user-images.githubusercontent.com/1654004/127725462-b862e305-1f11-428e-9bba-ab4bd0751f97.png)

If operating at high scale (greater than 1300 images/sec), the cost of transmitting the original media to HMA will start to become a bottleneck. To solve this, if you do the hashing of the image at the point of upload (often a webserver), you can call into HMA at the matcher component instead, which will unlock 4000 images/sec or greater throughput, but also may save you cash. The downside is that this increases the cost of trying out new hashing algorithms, but you can always sample and fall back to the Simple End-to-End integration.

**Usecase**: High volume or cost optimizing integration.
**Where to call HMA APIs From**: Where new content is created, but after running it through an on-server copy of the hashing algorithm.
**What is passed into HMA**: An ID that you can track this content later and the hash of the content.

# Running On Historic Content: Retroaction 
![image](https://user-images.githubusercontent.com/1654004/127725468-b2bb0af5-e6dc-459f-9655-ef1cdf8cf7e9.png)

Often running on only live content is not enough. Content may take some time to be flagged by users, or time to make it through your review queue, and if it's already gone viral on your site, you may need to replay recent uploads back to HMA. You may also want to consider running the entire content of the site through HMA at some frequency (i.e. 30d).

Note: It's possible to instead call at the hasher instead of at the matcher as well, but throughput and cost will start to become a greater issue at the volume of "all the content on your platform". 

**Usecase**: Scanning the entirety of content on your platform, or re-running a circular buffer (3 hours, 24 hours, 72 hours, or more) of recent hashes.
**Where to call HMA APIs From**: A service (or even a script) that iterates through all the items stored in the backend.
**What is passed into HMA**: An ID that you can track this content later and the hash of the content.