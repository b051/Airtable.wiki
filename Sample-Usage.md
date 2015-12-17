###Define your model
```swift
struct Expert: AirtableData, Cache {
	static var expireAfter: NSTimeInterval { return 3600 }
	static var table: String { return "Experts" }
	var json: JSON!
	init() {}

	let name = Field<String>("Name")
	let avatar = Attachment("Avatar")
	let documents = Relationship<Document>("Documents")
}

struct Document: AirtableData {
	static var table: String { return "Documents" }
	var json: JSON!
	init() {}

	let pdf = Attachment("PDF")
}
```
* model `Document` and `Expert` will automatically have `id` and `createdTime` value
* model with `Cache` protocol will automatically be cached to the `.CachesDirectory`, expires after `expireAfter` seconds of writing

###Query, List and Get
```swift
//find expert by name
var expertPlaceholder: Expert?
Expert.List { (experts, error) in
	for expert in experts where expert.name.get() == "-" {
		expertPlaceholder = expert
		break
	}
}
//cache all documents
Document.List { _ in }
//get document by id
Document.Get("<# document id #>") { (document, error) in
	...
}
//get documents of an expert
let expert = ...
expert.documents.get { (documents, error) in
	...
}
```