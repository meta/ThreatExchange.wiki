The Content Submissions API allows you to send [Content](Glossary#content) from your platform to be ingested into the HMA system. 

Since HMA can't see into your platform, it will use your own platform's content ID schema for deduplication and logging, and the resultant actions from content evaluation will include the content ID (as well as any `additional_fields` you've added at submission time). As long as you upload the same content with the same parameters, the API is idempotent. Re-using the same id with different parameters (especially `content_bytes_url_or_file_type`) results in undefined behavior.

See Also:
The [Submit Content UI page](Submit-Content)) that calls this API.

Parameters
-------
- `submission_type` (string, one of):
    - `POST_URL_UPLOAD`
    - `DIRECT_UPLOAD`
    - `FROM_URL`
- `content_id` (string)
    - your platform's id for this content
- `content_type` (string, one of):
    - `PHOTO`
- `content_bytes_url_or_file_type` expected value depends on `submission_type`
    - file_type  (used to create signed url. Used if `submission_type` is `POST_URL_UPLOAD`)
    - image_bytes (bytes for of an image which. decoded and copied. Used if `submission_type` is `DIRECT_UPLOAD`)
    - url_to_image (URL to send a get request for image. Used if `submission_type` is `FROM_URL`)
- `additional_fields` (list of strings)
    - Added to as metadata on the Content 
    - If submitted via the UI they will be of the form ‘key:value’

Response
-------
`Status: 200 OK` - The content was successfully uploaded and ingested into HMA

