# APITest — Free Sample JSON & Mock API Data

**Sample JSON files** and mock API responses for Android, iOS, web, and backend projects. Use this repo when you need **free test JSON data** for development, tutorials, demos, or API testing — no server required.

> Fetch ready-made JSON from GitHub raw URLs and plug it into your app as fake API data.

## Why use this?

- **Sample JSON** for products, employees, and single-item API responses
- **Mock API data** without building or hosting a backend
- **JSON API test** fixtures with real image URLs included
- Works with Retrofit, OkHttp, fetch, axios, Postman, and any HTTP client

## Sample JSON endpoints

| Sample JSON file | Use case |
|------------------|----------|
| [`apis/items.json`](apis/items.json) | Product list — array of items with `id`, `name`, `image`, `price` |
| [`apis/item.json`](apis/item.json) | Single product — one JSON object for detail screens |
| [`apis/listdemo.json`](apis/listdemo.json) | Employee list — sample JSON with name, salary, age |

## Raw URLs (copy & use in your app)

```
https://raw.githubusercontent.com/dinkar1708/APITest/master/apis/items.json
https://raw.githubusercontent.com/dinkar1708/APITest/master/apis/item.json
https://raw.githubusercontent.com/dinkar1708/APITest/master/apis/listdemo.json
```

### Example: fetch sample JSON

```bash
curl https://raw.githubusercontent.com/dinkar1708/APITest/master/apis/items.json
```

```javascript
// JavaScript / React
const response = await fetch(
  'https://raw.githubusercontent.com/dinkar1708/APITest/master/apis/items.json'
);
const sampleJson = await response.json();
```

```kotlin
// Android Retrofit — use the raw URL as your base endpoint
@GET("dinkar1708/APITest/master/apis/items.json")
suspend fun getSampleItems(): List<Item>
```

## Sample JSON structure

**Product list** (`items.json`):

```json
[
  {
    "id": "1",
    "name": "Iphone se",
    "image": "https://github.com/dinkar1708/APITest/blob/master/resources/iphone_cover.png",
    "price": 45000.0
  }
]
```

**Employee list** (`listdemo.json`):

```json
[
  {
    "id": "11",
    "employee_name": "John",
    "employee_salary": "10000",
    "employee_age": "40",
    "profile_image": ""
  }
]
```

## Images

Sample product images for JSON responses:

```
https://raw.githubusercontent.com/dinkar1708/APITest/master/resources/iphone_cover.png
https://raw.githubusercontent.com/dinkar1708/APITest/master/resources/nexus-5-back.png
```

## Repository structure

```
APITest/
├── apis/           # Sample JSON & mock API data
└── resources/      # Images used in JSON responses
```

## How to add more APIs for demos

Follow these steps to add a new mock endpoint to this repo.

### 1. Create a JSON file in `apis/`

Pick a clear name that describes the demo, for example `users.json` or `orders.json`.

**List endpoint** — use a JSON array when your app shows a list or grid:

```json
[
  {
    "id": "1",
    "title": "Demo item",
    "image": "https://raw.githubusercontent.com/dinkar1708/APITest/master/resources/iphone_cover.png",
    "price": 99.99
  }
]
```

**Detail endpoint** — use a single JSON object when your app shows one record:

```json
{
  "id": "1",
  "title": "Demo item",
  "image": "https://raw.githubusercontent.com/dinkar1708/APITest/master/resources/iphone_cover.png",
  "price": 99.99
}
```

Tips:

- Use valid JSON (no trailing commas after the last field).
- Keep field names consistent across related files (e.g. `items.json` and `item.json`).
- Use `raw.githubusercontent.com` URLs for images so they load correctly in apps.

### 2. Add images (optional)

If your demo needs images:

1. Place image files in `resources/` (e.g. `resources/my-product.png`).
2. Reference them in JSON using the raw URL pattern:

```
https://raw.githubusercontent.com/dinkar1708/APITest/master/resources/my-product.png
```

### 3. Validate the JSON

Check that the file parses correctly before committing:

```bash
# macOS / Linux
python3 -m json.tool apis/your-file.json

# or with jq
jq . apis/your-file.json
```

### 4. Update this README

Add your new file to the **Sample JSON endpoints** table and **Raw URLs** section so others can find and use it:

| Sample JSON file | Use case |
|------------------|----------|
| [`apis/your-file.json`](apis/your-file.json) | Short description of what it is for |

```
https://raw.githubusercontent.com/dinkar1708/APITest/master/apis/your-file.json
```

### 5. Push to GitHub

```bash
git add apis/your-file.json resources/   # if you added images
git add README.md
git commit -m "Add your-file.json sample API for demos"
git push
```

After pushing, your new demo API is available at:

```
https://raw.githubusercontent.com/dinkar1708/APITest/master/apis/your-file.json
```

Use that URL in your app, Postman, or tutorial — same as the existing endpoints.

## Topics

`sample-json` · `mock-api` · `json-api` · `api-testing` · `test-data` · `fake-api` · `retrofit` · `android` · `rest-api` · `json-fixtures`

## License

See [LICENSE](LICENSE).
