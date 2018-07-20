## REST API
### Realm methods
### Collection methods

#### `{realm}/{coll}`
Provides a descriptor for the collection.
Method has no parameters.

#### `{realm}/{coll}/search`
Lists items in collection.
Accepts query and paging parameters.

#### `{realm}/{coll}/upload`
Directly uploads a file and registers it in the image database.
Accepts multi-part file.

#### `{realm}/{coll}/pull`
Pulls a local file into image database.
Accepts a form containing local path to the file being pulled.

#### `{realm}/{coll}/conceal`
Marks one or more items in collection as concealed which means those items are not visible in any collection query results.
Uploaded and pulled images are concealed untiled opposite operation, publish is executed on them.

#### `{realm}/{coll}/publish`
Publishes one or more concealed item(s).

#### `{realm}/{coll}/admin`
TODO Collection-level administrative commands.

### Item methods

#### `{realm}/{coll}/i/{id}`
Provides a descriptor for the item identified by {id}.
Method has no parameters.

