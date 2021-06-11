Content Submission API

This Submit API (and it associated [UI page](Submit-Content) ) is the way content enters the system. 

API Fields
-------
- `submission_type` (one of):
    - `POST_URL_UPLOAD`
    - `DIRECT_UPLOAD`
    - `FROM_URL`
- `content_id` (string)
    - unique identifier used to track content through the system
- `content_type` (one of):
    - `PHOTO` (currently only supported value)
- `content_bytes_url_or_file_type` expected value depends on `submission_type`
    - file_type  (used to create signed url in `POST_URL_UPLOAD`)
    - image_bytes (decoded and copied in `DIRECT_UPLOAD`)
    - url_to_image (where to send a get request for image in `FROM_URL`)
- `additional_fields` (list of strings)
    - Added to record for `content_id` 
    - If submitted via the UI they will be of the form ‘key:value’
	

Upon submission to `/submit/`
-------
A content object will be created or updated:
- Based on `content_id` local records like `additional_fields` and `submission_times` will be written. 
- Once the content is copied to our local store it will be passed along to the rest of the system for hashing, matching, and possibly actioning.
- Warning:  The current behavior of the page is to attempt an overwrite, meaning submitting different content under the same `content_id` will replace the existing content data and hash.
        - If matches and actions are already being propagated based on the original submission system behavior, is no longer well defined. 
        - This functionality is not restricted to allow for easy resubmission of the same content and id pair. It is important to be mindful of this. 
        - Best practice is submitting the same unique identifier used in the system submitting content to your deployed HMA. 

