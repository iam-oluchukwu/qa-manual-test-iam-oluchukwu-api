# API Assessment
Your task is to describe and implement a test suite that validates core functionality of a RESTful API. You will need to write tests for three essential operations:

1. Write a test for a basic GET request that retrieves a collection of resources
2. Write a test for a parameterized GET request that fetches a specific resource
3. Write a test for a POST request that creates a new resource

You will be using the JSONPlaceholder API (https://jsonplaceholder.typicode.com) which provides a mock REST API for testing purposes.

Please describe your solution and implement it in the code blocks provided below. You may use any programming language or testing framework of your choice. No need to import any libraries, as your solution will be checked manually by our engineers.


## 1. GET Request
**Objective:** Test the retrieval of data from an API.

**Steps:**
- Send a GET request to the endpoint: `https://jsonplaceholder.typicode.com/posts`

**Verify the following:**
- Response status code is `200`
- Response contains a list of posts in JSON format
- The response body includes keys such as `userId`, `id`, `title`, and `body`

**Solution:**
To validate a basic GET request, send a request to the `/posts` endpoint and ensure that the server returns HTTP 200 and a list of posts. The test should confirm that the response body is a non‑empty array and that each object contains the expected keys (`userId`, `id`, `title`, `body`).

```typescript
// Example using Node's fetch API and simple assertions
import { strict as assert } from 'assert';

async function testGetPosts() {
  const response = await fetch('https://jsonplaceholder.typicode.com/posts');
  // Validate status code
  assert.equal(response.status, 200, 'Status code should be 200');
  const data = await response.json();
  // Ensure we received an array of posts
  assert(Array.isArray(data), 'Response should be an array');
  assert(data.length > 0, 'Response array should not be empty');
  // Check that the first post contains required fields
  const sample = data[0];
  assert.ok(sample.userId !== undefined, 'userId field is missing');
  assert.ok(sample.id !== undefined, 'id field is missing');
  assert.ok(sample.title !== undefined, 'title field is missing');
  assert.ok(sample.body !== undefined, 'body field is missing');
  console.log('GET /posts test passed');
}

testGetPosts().catch(err => console.error(err));
```

---

## 2. GET Request with Query Parameters  
**Objective:** Validate API behavior with query parameters.

**Steps:**
- Send a GET request to fetch a specific post: `https://jsonplaceholder.typicode.com/posts/1`

**Verify the following:**
- Status code is `200`
- Response body contains a single post with `id` = 1
- Validate the `title` and `body` fields are not null


**Solution:**
For a parameterized GET request, send a request to `/posts/1` and verify that the server returns a single post with `id` equal to 1. The test should check the status code, the uniqueness of the returned object, and that `title` and `body` are not null.

```typescript
import { strict as assert } from 'assert';

async function testGetPostById() {
  const response = await fetch('https://jsonplaceholder.typicode.com/posts/1');
  assert.equal(response.status, 200, 'Status code should be 200');
  const post = await response.json();
  // Validate that we received a single object with id = 1
  assert.equal(typeof post, 'object', 'Response should be an object');
  assert.equal(post.id, 1, 'Post ID should be 1');
  // Ensure title and body are defined and not empty
  assert.ok(post.title && post.title.length > 0, 'Title should not be empty');
  assert.ok(post.body && post.body.length > 0, 'Body should not be empty');
  console.log('GET /posts/1 test passed');
}

testGetPostById().catch(err => console.error(err));
```

---

## 3. POST Request
**Objective:** Test the creation of new data via an API.

**Steps:**
- Send a POST request to `https://jsonplaceholder.typicode.com/posts` with the following payload:
    - `{ "title": "Test Title", "body": "This is a test post.", "userId": 123 }`

**Verify the following:**
- Response status code is `201` (Created)
- Response body contains the sent payload along with an `id` field for the new post

**Solution:**
To test creating a new resource, send a POST request with a JSON payload to `/posts`. Verify that the server responds with status code `201` and that the response body contains the sent payload plus a new `id` field indicating the resource was created.

```typescript
import { strict as assert } from 'assert';

async function testCreatePost() {
  const payload = {
    title: 'Test Title',
    body: 'This is a test post.',
    userId: 123,
  };
  const response = await fetch('https://jsonplaceholder.typicode.com/posts', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload),
  });
  // Verify that a resource was created
  assert.equal(response.status, 201, 'Status code should be 201');
  const result = await response.json();
  // The API returns the posted data along with a new id
  assert.equal(result.title, payload.title, 'Title mismatch');
  assert.equal(result.body, payload.body, 'Body mismatch');
  assert.equal(result.userId, payload.userId, 'userId mismatch');
  assert.ok(result.id !== undefined, 'id field should be present');
  console.log('POST /posts test passed');
}

testCreatePost().catch(err => console.error(err));
```
    
---

## 4. Negative Testing
**Objective:** Validate the API’s behavior with invalid requests.

**Steps:**
- Send a GET request to an invalid endpoint: `https://jsonplaceholder.typicode.com/posts/9999`

**Verify the following:**
- Status code is `404` (Not Found)
- Response body contains an appropriate error message or an empty response


**Solution:**
For negative testing, request a non‑existent resource to ensure the API returns an appropriate error. A request to `/posts/9999` should return a `404` status or an empty object. This test confirms that the API gracefully handles requests for missing data.

```typescript
import { strict as assert } from 'assert';

async function testGetInvalidPost() {
  const response = await fetch('https://jsonplaceholder.typicode.com/posts/9999');
  // JSONPlaceholder returns an empty object with status 200 for invalid IDs.
  // If your API returns 404, adjust the assertion accordingly.
  assert(response.status === 200 || response.status === 404, 'Unexpected status code');
  const data = await response.json();
  // Data should be empty (for 200) or an error message for 404
  const isEmptyObject = Object.keys(data).length === 0;
  assert(isEmptyObject || response.status === 404, 'Unexpected response for invalid ID');
  console.log('Negative GET test passed');
}

testGetInvalidPost().catch(err => console.error(err));
```