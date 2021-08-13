The Content Submissions API allows you to send [Content](Glossary#content) from your platform to be ingested into the HMA system. 

Since HMA can't see into your platform, it will use your own platform's content ID schema for deduplication and logging, and the resultant actions from content evaluation will include the content ID (as well as any `additional_fields` you've added at submission time). As long as you upload the same content with the same parameters, the API is idempotent. Re-using the same id for different submission endpoints or parameters results in undefined behavior.

See Also:
The [Submit Content UI page](Submit-Content) that calls this API.

The Submission API has 3(soon 4) endpoints
-----
## 1) Submitting a URL to content
- Endpoint: 
  - `/submit/url/`
- Parameters:
  - `content_id` (string)
    - your platform's id for this content
  - `content_type` (string, one of):
    - `PHOTO` 
  - `content_url`
    URL to send a get request for content media
- `additional_fields` (list of strings)
    - Added to as metadata on the Content 
- Response
    - `Status: 200 OK` - The content was successfully ingested into HMA
    - `Status: 400 Bad Request` - One of the parameters had an issue - see the returned message 
- Notes:
    - Does not store a copy of the content. The hashing function requests the bytes and only records hash and metadata.

## 2) Submitting a bytes of content directly 
- Endpoint: 
  - `/submit/bytes/`
- Parameters:
  - `content_id` (string)
    - your platform's id for this content
  - `content_type` (string, one of):
    - `PHOTO` 
  - `content_bytes`
    - bytes (64bit encode) for of an image which is decoded and copied to s3
  - `additional_fields` (list of strings)
    - Added to as metadata on the Content 
- Response
    - `Status: 200 OK` - The content was successfully ingested into HMA
    - `Status: 400 Bad Request` - One of the parameters had an issue - see the returned message 
- Notes:
   - Request size limitation result in images greater than 3.5MB being likely to fail. 

## 3) Submitting a via secondary  of content directly 
- Endpoint: 
  - `/submit/post_url/`
- Parameters:
  - `content_id` (string)
    - your platform's id for this content
  - `content_type` (string, one of):
    - `PHOTO` 
  - `file_type`
    - type of file the client wishes to upload directly to s3. Used to create and return signed url
  - `additional_fields` (list of strings)
    - Added to as metadata on the Content 
- Response
    - `Status: 200 OK` - The content was successfully ingested into HMA
        - response contains presigned_url allowing client to upload corresponding file to HMA's s3 storage 
    - `Status: 400 Bad Request` - One of the parameters had an issue - see the returned message 
- Notes:
   - This submission endpoint is a two step process for the client. The initial request creates the content record and post_url given in response. 
    - The second request uses the given URL to upload the content media.  

Examples
-----------

In cases where the status is not 200, a payload with more context is returned.
```
{
  "message": "the reason for the error"
}
```

The payload of the response depends endpoint:

`/submit/bytes/` & `/submit/url`
```
{
  "content_id": "12345",
  "submit_successful": True
}
```

`/submit/post_url/`
```
{
  "content_id": "12345",
  "file_type": "image/jpeg",
  "presigned_url": "www.example.com"
}
```
