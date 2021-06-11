This Submit API (and it associated [UI page](Submit-Content)) is the way [Content](Glossary#hasher) enters HMA. 

API Fields
-------
- `submission_type` (string, one of):
    - `POST_URL_UPLOAD`
    - `DIRECT_UPLOAD`
    - `FROM_URL`
- `content_id` (string)
    - unique identifier used to track Content through HMA
- `content_type` (string, one of):
    - `PHOTO`
- `content_bytes_url_or_file_type` expected value depends on `submission_type`
    - file_type  (used to create signed url. Used if `submission_type` is `POST_URL_UPLOAD`)
    - image_bytes (bytes for of an image which. decoded and copied. Used if `submission_type` is `DIRECT_UPLOAD`)
    - url_to_image (URL to send a get request for image. Used if `submission_type` is `FROM_URL`)
- `additional_fields` (list of strings)
    - Added to as metadata on the Content 
    - If submitted via the UI they will be of the form ‘key:value’

Upon submission to `/submit/`
-------
A Content object will be created or updated:
- Based on `content_id`, local records like `additional_fields` and `submission_times` will be written. 
- Once the Content is copied to our local store, it will be passed along to the rest of the system for [Hashing](Glossary#hasher), [Matching](Glossary#matcher), and possibly [Actioning](Glossary#actioner).
- Warning:  The current behavior of the page is to attempt an overwrite, meaning submitting different content under the same `content_id` will replace the existing content data and hash.
        - If matches and actions are already being propagated based on the original submission system behavior, is no longer well defined. 
        - This functionality is not restricted to allow for easy resubmission of the same content and id pair. It is important to be mindful of this. 
        - Best practice is submitting the same unique identifier used in the system submitting content to your deployed HMA. 

