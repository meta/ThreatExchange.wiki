Content Enters HMA in two ways: the [Content Submissions API](Content-Submissions-API) and the Content Submission UI page. Currently, Content submitted will be copied to the HMA datastore and passed along to the rest of the system for [Hashing](Glossary#hasher), [Matching](Glossary#matcher), and possibly [Actioning](Glossary#actioner).

Form Details
--------
Each submission from the UI is composed of the following fields:
- Submission Type
    - Currently three methods of submitting content data are supported. 
        - Upload
            - Basic upload of an image to the system (Implementation detail: 2 step request using signed s3 urls).
        - Direct Upload (~faster but only works for images < 3.5MB)
            - Often faster but more limited version of upload (Implementation detail: 1 step by directly encoding the image data in first request).
        - From URL
            - Provide the system a URL from which it will send a get request for the content data.

- Unique ID for Content
    - This unique identifier is used to track content through the system and is used to create a record upon submission.
    - Warning:  The current behavior of this page is to attempt an overwrite, meaning submitting different content under the same content ID will replace the existing content data and hash.
        - If matches and actions are already being propagated based on the original submission system, behavior is no longer well defined. 
        - This functionality is not restricted to allow for easy resubmission of the same content and id pair. It is important to be mindful of this. 
        - Best practice is submitting the same unique identifier used in the system submitting content to your deployed HMA. 

- [Optional] Additional Fields
    - Along with a Unique ID you can also submit additional fields that will be recorded along with the content data. 
    - On submission:
        - The form takes each entry from the `key` and `value`
        - Concatenates them with a `:` delimiter
        - Appends them to a record for that content id

On Submit
---------
You will be prompted with a link to a new page with the submitted content details. Once processed this details page and the match page will be populated with any matches found and resulting actions the system triggers. 