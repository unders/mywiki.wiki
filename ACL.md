### Access Control List
* **Datalakes:** unclassified, classified, topsecret
* **Grants:** write, read
* **Access Groups:** default, bronze, silver, gold, system, admin
* **Users:** foo@domain.com, bar@domain.com, baz@domain.com, system@system.domain.com

### Services
* **catalog:** "GET /catalog"
* **acl:** "GET /admin/acl", "POST /admin/acl"
* **uploader:** "POST /uploader"

```
type CreateUploaderRequest {
    Datalake string
    Data []byte
    Bucket string
    Source string
}
```