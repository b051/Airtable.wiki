#Define your model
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