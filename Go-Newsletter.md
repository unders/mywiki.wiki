# Go Newsletter


### Page Titles
The Go Newsletter<br>
Issue Archive<br>
Issue Archive 2024<br>
Issue 2024.1: The wizard<br>

### Routes
```
GET "/"
GET "/issue;latest" => GET "/issue/2024.1"
GET "/issue/2024.1"
GET "/issue;archive?year=2024"
GET "/issue;archive"

GET "/subscription;new"
POST "/subscription;create"
GET "/subscription;confirm/:id"
```

