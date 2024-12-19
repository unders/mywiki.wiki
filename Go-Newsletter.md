# Go Newsletter


### Page Titles
Welcome to the Go Newsletter<br>
Issue Archive<br>
Issue Archive 2024<br>
Issue 2024.1: The Go Wizard<br>

### Routes
```
GET  "/"
GET  "/issue;archive?limit=3"
GET  "/issue;archive?year=2024&limit=30&next_page_token=ff8f8f8f8ff8eee1134"
GET  "/issue;archive?limit=3&next_page_token=ff8f8f8f8ff8eee1134"
GET  "/issue;latest"                                               #  REDIRECTS TO => GET "/issue/2024.1"
GET  "/issue/{id}"                                                 # "/issue/2024.1"

GET  "/subscription;new"
POST "/subscription;create"
GET  "/subscription;confirm/{id}"
```

