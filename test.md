# Video Upload Test Cases

## TC_UPLOAD_001

**Title:** Verify upload of minimum length video

**Requirement:** Minimum video length must be 3 seconds

**Test Type:** Boundary / Positive

**Preconditions:**
- User logged in
- Upload screen open

**Test Steps:**
1. Upload a 3-second video
2. Tap "Post"

**Test Data:**
- Length: 3 seconds
- Format: MP4

**Expected Result:**
- Upload succeeds without error

**Priority:** High

---

## TC_UPLOAD_002

**Title:** Verify upload of Maximum length video

**Requirement:** Videos are not longer than 10 minutes

**Test Type:** Boundary / Positive

**Preconditions:**
- User logged in
- Upload screen open

**Test Steps:**
1. Upload a 3-second video
2. Tap "Post"

**Test Data:**
- Length: 600 seconds
- Format: MP4

**Expected Result:**
- Upload succeeds

**Priority:** High

---

## TC_UPLOAD_003

**Title:** Verifying sure unsupported file types fail (MP4, MOV, MPEG, AVI, WebM)

**Requirement:** Only supported video formats are allowed

**Test Type:** Negative

**Preconditions:**
- User logged in

**Test Steps:**
1. Attempt to upload image.jpg
2. Tap "Post"

**Test Data:**
- Format: JPG

**Expected Result:**
- Error message: unsupported format

**Priority:** High

---

## TC_UPLOAD_004

**Title:** Verify maximum hashtag limit

**Requirement:** Maximum 30 hashtags allowed

**Test Type:** Edge Case / Positive

**Preconditions:**
- User logged in

**Test Steps:**
1. Upload video
2. Add exactly 30 hashtags
3. Post video

**Test Data:**
- Hashtags: 30

**Expected Result:**
- Upload succeeds

**Priority:** Low

---

## TC_UPLOAD_005

**Title:** Verify upload fails with more than 30 hashtags

**Requirement:** Hashtag count must not exceed 30

**Test Type:** Negative

**Preconditions:**
- User logged in

**Test Steps:**
1. Upload video
2. Add 31 hashtags
3. Tap "post"

**Test Data:**
- Hashtags: 31

**Expected Result:**
- Error message
- No upload

**Priority:** Medium

---

## TC_UPLOAD_006

**Title:** Upload a file bigger than 287MB

**Requirement:** Maximum file size is 287MB

**Test Type:** Negative

**Preconditions:**
- User is logged in

**Test Steps:**
1. Upload a 288MB video

**Test Data:**
- Size: 288MB

**Expected Result:**
- Error message about file size
- Upload fails

**Priority:** High

---

## TC_UPLOAD_007

**Title:** Upload a video with the maximum caption length

**Requirement:** Caption limit is 2,200 characters

**Test Type:** Boundary / Positive

**Preconditions:**
- User is logged in

**Test Steps:**
1. Upload a video
2. Enter a 2,200-character caption
3. Tap "Post"

**Test Data:**
- Caption length: 2,200

**Expected Result:**
- Upload succeeds

**Priority:** Medium

---

## TC_UPLOAD_008

**Title:** Upload a video with too long caption

**Requirement:** Captions longer than 2,200 characters are not allowed

**Test Type:** Negative

**Preconditions:**
- User is logged in

**Test Steps:**
1. Upload a video
2. Enter a very long caption
3. Try to post

**Test Data:**
- Caption length: 2,201

**Expected Result:**
- Error message shows
- Video does not post

**Priority:** Medium

---

## TC_UPLOAD_009

**Title:** Upload video with violent content

**Requirement:** System must block videos that violate content policy

**Test Type:** Negative / Black Box

**Preconditions:**
- User is logged in
- User is on the upload screen

**Test Steps:**
1. Tap "Upload"
2. Select a video that contains violent content
3. Tap "Post"

**Test Data:**
- Content: Violence

**Expected Result:**
- Upload is blocked
- Error or warning message is shown
- Video is not posted to the feed

**Priority:** High

---

## TC_UPLOAD_010

**Title:** Upload a low-quality video

**Requirement:** Minimum resolution is required

**Test Type:** Negative

**Preconditions:**
- User is logged in

**Test Steps:**
1. Upload a video with low resolution

**Test Data:**
- Resolution: 640x480

**Expected Result:**
- Error message shows
- Upload fails

**Priority:** Medium
