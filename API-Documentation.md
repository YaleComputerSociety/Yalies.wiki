# API Documentation

The Yalies API can be used to programmatically query information about the student body in your own programs and software projects. Data is served in a developer-friendly JSON format.

This article will detail the V2 API. If you are migrating from the V1 API, see [the migration guide](V1-‐--V2-Migration-Guide).

## Authentication

In order to verify your identity, you must generate an API key. An API key is like a password that your server uses to act on your behalf. As such, keep it secret—do not commit it to version control!

You should never expose your API keys to the client. For example, if you are making a website that uses the Yalies API, do not have your client-side Javascript call the Yalies API directly, because then any user could look through your source code and extract your API key. You should have a server act as a middleman—the client sends a request to your server, which sends a request to the Yalies API, which gets forwarded back to your client.

To generate your API key, visit [this page](https://next.yalies.io/api) and sign in. Enter a description of your project and generate your API key. Copy down the random string that's shown to you—you will only be able to view it once!

Now, with every request, you can supply your API key.

## The basic request
The Yalies API is a RESTful JSON API. The base URL for all requests is:
```
https://api.yalies.io/v2/
```

> You _must_ use the `https` protocol. If a request is made over unencrypted HTTP, your API key will be immediately revoked for security purposes.

You can send your first request right from your Unix terminal:
```bash
curl \
	-XPOST \
	-H 'Authorization: Bearer YOUR_API_KEY' \
	-H "Content-type: application/json" \
	-d '{"query": "Eric"}' \
	'https://api.yalies.io/v2/people'
```
Of course, replace `YOUR_API_KEY` with the one you generated.

Read ahead to learn what each route does.

### Javascript (NodeJS)
There are a variety of packages that allow you to make a request, but the most basic one is [`node-fetch`](https://www.npmjs.com/package/node-fetch), which mimics the browser's `fetch` API.

You can make a basic request using fetch:
```js
response = await fetch("https://api.yalies.io/v2/people", {
	method: "POST",
	headers: {
		"Content-Type": "application/json",
		"Authorization": "Bearer YOUR_API_KEY",
	},
	body: JSON.stringify({
		query: "Eric",
	}),
});
```

### Python
You can use the Python `requests` package to make a request:
```py
headers = {
	"Authorization": "Bearer YOUR_API_KEY"
}
body = {
	"query": "Eric"
}
request = requests.post("https://api.yalies.io/v2/people", headers=headers, json=body)
```

## POST `/people`
Gets a list of people in the directory.

### Request body
| Field | Type | Default | Description |
|--|--|--|--|
| `query` | `string` | `""` | A search term to match to a person's name. |
| `filters` | `Record<string, string \| string[]>` | `{}` | A list of filters to apply. A map from field to value (or list of acceptable values). The intersection of the filters will be taken. |
| `page` | `int` | `0` | The start index of the current page to request |
| `page_size` | `int` | `100` | The number of people to fetch per page |

#### Example request body
```js
{
	query: "Eric",
	filters: {
		college: "Trumbull",
		year: ["2027", "2028"],
	},
	page: 0,
	page_size: 50,
}
```

### Response body
A JSON object representing a person. Fields include:
- `netid`
- `upi`
- `email`
- `mailbox`
- `phone`
- `fax`
- `title`
- `first_name`
- `preferred_name`
- `middle_name`
- `last_name`
- `suffix`
- `pronouns`
- `phonetic_name`
- `name_recording`
- `address`
- `school`
- `school_code`
- `year`
- `curriculum`
- `college`
- `college_code`
- `leave`
- `visitor`
- `image`
- `birth_month`
- `birth_day`
- `major`
- `access_code`
- `organization`
- `organization_code`
- `unit_class`
- `unit_code`
- `unit`
- `postal_address`
- `office_building`
- `office_room`
- `cv`
- `profile`
- `website`
- `education`
- `publications`
