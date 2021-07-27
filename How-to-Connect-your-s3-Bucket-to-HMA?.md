Let's say you have an s3 bucket that contains images stored on your AWS account. Whenever an image is uploaded to the bucket, you want to send it directly to HMA for Hashing, Matching, and Actioning. Rather than writing custom code, triggers, and lambdas to set this up, you can configure automatic uploads with a simple terraform command. 

Let's say you have a bucket in s3 with name `my-separate-aws-bucket` and ARN `arn:aws:s3:::my-separate-aws-bucket`. Add the following to your `terraform.tfvars` file: 

```
partner_image_buckets = [{
    "name": "my-separate-aws-bucket", 
    "arn" : "arn:aws:s3:::my-separate-aws-bucket",
    "params" : {}
}]
```

Then run `cd hasher-matcher-actioner/terraform &&  terraform apply`

Additionally, you can filter uploads to be only those files in a specific "folder" of the bucket, or with a specific extension, using the 
"prefix" and "suffix" parameters respectively. For example. if you have an `images` folder in your bucket and you only want to upload jpg images to HMA you could set params as follows:

```
partner_image_buckets = [{
    ...
    "params" : {
        "prefix" : "images/"
        "suffix" : ".jpg"
    }
}]
```

NOTE: To enable automatic Bucket Uploads, you will have to give HMA permission to read objects (`s3:GetObject`) from the bucket. Terraform will attempt to grant HMA the necessary permissions when you run `terraform apply`. Current behavior is to grant `GetObject` permissions to the entire bucket, even if a prefix is being used. This could eventually be restricted further. Feel free to reach out to the HMA team for help with your specific use-case.